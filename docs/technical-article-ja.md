# タスクバーの操作から終了対象を探すRust実装とPID再利用の落とし穴

## はじめに

タスクバーのアイコンを右クリックしてアプリを終了する機能では、押されたボタンと実際のプロセスを対応付ける必要があります。表示名が似たウィンドウや、同じアプリの複数プロセスがあると、単純な文字列照合だけでは対象を一意に決められません。

この記事では、[RustEndTask](https://github.com/yebisu0529-ship-it/RustEndTask)の実装を読み、タスクバーの操作検出、終了対象の照合、プロセスツリーの組み立てを整理します。強制終了によって未保存データが失われる可能性があるため、保護処理が何を確認しており、何を保証しないかも説明します。

RustEndTaskは私が最初から作ったアプリではなく、上流プロジェクトを[フォーク](https://github.com/tonbiattack/RustEndTask)しています。この記事はフォークのコミット[`13eaeabb3ce391df27da4be8520b241a8dc5ed6d`](https://github.com/tonbiattack/RustEndTask/tree/13eaeabb3ce391df27da4be8520b241a8dc5ed6d)、v0.1.3の実装を読むもので、以下の機能を私自身が新規実装したという意味ではありません。

## 入力検知と対象照合を分ける

リポジトリはRust 2021のワークスペースです。`ret-core`に照合や画面状態のロジックを置き、`ret-app`にWindows APIを使う常駐ホストとCLIを置いています。Windows APIには[windows crate](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/Cargo.toml#L1-L16)を使用しています。技術を選んだ理由は、今回確認した資料からは特定できません。

```mermaid
flowchart LR
  Mouse[マウス操作] --> Hook[低レベルマウスフック]
  Hook -->|座標を通知| Host[常駐ホスト]
  Host --> Worker[UI Automationのワーカー]
  Worker --> Matcher[ボタンと実行中ウィンドウの照合]
  Matcher --> Overlay[終了ボタンの表示]
  Overlay -->|クリック| Killer[終了計画と実行]
```

[フック](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-app/src/hook.rs#L36-L80)は`WH_MOUSE_LL`のコールバックで右ボタンの押下・解放位置を`PostMessageW`でホストへ送ります。オーバーレイ表示中には左・中ボタン押下も通知し、最後に`CallNextHookEx`へ処理を渡します。マウスの通知を受けるたびに、その場でUI Automationやプロセス終了を実行する構成ではありません。

UI Automationは[別のワーカー](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-app/src/win_probe.rs#L931-L999)で実行します。押下時に取得した候補は、解放位置との差が各軸80ピクセル以内、取得後2500ミリ秒以内なら再利用します。ワーカーは処理中の要求を中断せず、次に要求を受け取った時点で、保留キューにある最新のものを選んで処理します。表示可能な対象を特定できなければ、終了ボタンを表示しない経路になります。

## 同じ名前の候補を一つに決めたとは限らない

[照合処理](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-core/src/matcher.rs#L207-L335)は、実行中ウィンドウを優先度の高い条件から探します。AUMIDの完全一致、実行ファイルのパス一致、実行ファイル名などの一致、タイトルや説明の完全一致、部分一致の順です。

最も優先度の高い条件に一致したウィンドウが複数あれば、そのPIDを重複を除いてすべて返します。部分一致では意図しないウィンドウが一致する可能性もあり、候補が存在することはユーザーの意図した対象である保証にはなりません。[テスト](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-core/src/matcher.rs#L457-L586)は5段階の条件とPIDの重複除去を、人工的なウィンドウ情報で確認しています。

結果は要求IDとともに[画面状態](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-core/src/overlay_state.rs#L35-L89)へ渡されます。新しい右クリックに切り替わった後に古い照合結果が届いた場合は、要求IDが一致しないため表示に使いません。この仕組みは遅れて到着した結果を拒否しますが、照合元のウィンドウやPIDがその後も同じ対象であり続ける保証ではありません。

## 子プロセスを先に並べる

終了ボタンを押すと、ホストは保持していた対象PIDを使い、[別スレッドで終了処理](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-app/src/host.rs#L635-L656)を起動します。処理はTool HelpのスナップショットでPID・親PID・実行ファイル名を列挙し、作成時刻は各PIDを別途開いて取得します。この間にもPID再利用が起き得るため、列挙時と作成時刻を取得した時点が同一プロセスとは限りません。集めた情報から[終了計画](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-core/src/process_tree.rs#L21-L85)を組み立てます。

計画は幅優先探索で子孫を列挙した後、その順序を反転し、探索で見つけた子を親より先に並べようとします。ただし、複数のルートを先に訪問済みとして登録するため、ルート同士が親子である場合は、入力順によって親が子より先になることがあります。PIDが同じ子を重複して追加せず、既知のシステムプロセス名や自分自身も除外します。

```rust
let time_ok = parent_ctime == 0
    || kid.create_time_100ns == 0
    || kid.create_time_100ns >= parent_ctime;
if time_ok && visited.insert(kid.pid) {
    queue.push_back(kid.pid);
}
```

この作成時刻の比較は、子が現在の親より古ければ、再利用された親PIDによる誤った親子関係の可能性を除外するための条件です。ただし、時刻を取得できない場合は`0`となり、比較を通します。さらに、終了時に対象を`OpenProcess`する前に、スナップショットで取得した作成時刻と再照合していません。

そのため、READMEの「PID再利用防止の生成時刻チェック」は、あらゆるPID再利用を防ぐ保証としては読めません。ボタンの照合からクリック、スナップショット、実際の`OpenProcess`までの間に対象が終了し、PIDが再利用される競合は、コード上は完全には排除されません。名前による保護対象判定もスナップショットに基づき、未知の重要プロセスすべてを識別するものではありません。

## 終了の成功と昇格の結果を分ける

[終了処理](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-app/src/killer.rs#L161-L200)は各PIDを`PROCESS_TERMINATE`で開き、`TerminateProcess`を呼びます。アクセス拒否になったPIDがあり昇格が許可されている場合は、`runas`で別のCLIを起動します。

`terminated`に入るのは`TerminateProcess`の呼び出しが成功したPIDで、プロセスの終了を待って確認した結果ではありません。`escalated_via_uac`は[ShellExecuteWが起動要求を受け付けたか](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-app/src/killer.rs#L106-L132)を示すもので、昇格後のプロセス終了成功まで確認した結果ではありません。また、アクセス拒否以外の失敗は`access_denied`には追加されず、終了できたPIDにも入りません。ホスト側は終了結果を表示せずに破棄します。

強制終了はアプリの通常の保存処理を通らないため、未保存のデータが失われる可能性があります。まずアプリの通常終了やタスクマネージャーを使い、対象と影響を確認する方法もあります。保護名リスト、親子関係、アクセス権は有用な制限ですが、誤認や競合を完全に防ぐ仕組みではありません。

## テストと未確認範囲

[ret-coreのテスト](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-core/src/process_tree.rs#L88-L129)は、人工的なプロセス一覧を使い、子を先に並べること、作成時刻による除外、保護対象の扱いを確認します。記事作成時に`cargo test -p ret-core`を実行し、16件が成功しました。最初は一時ディレクトリの作成がアクセス拒否になったため、作業ツリー内に一時ディレクトリを指定して再実行しています。[統合テスト](https://github.com/tonbiattack/RustEndTask/blob/13eaeabb3ce391df27da4be8520b241a8dc5ed6d/crates/ret-app/tests/integration.rs#L50-L121)にはテスト用プロセスを実際に起動して終了するものもありますが、今回の調査では実行していません。

実際のタスクバー、UI Automation、アクセス拒否、UAC、およびPIDが再利用される競合は、この静的なコード読解だけでは検証できません。Windowsのバージョンや実行権限による違いも含め、アプリを試す場合は失って困る作業を閉じたテスト環境で確認する必要があります。速度の比較測定は行っていません。

## まとめ

RustEndTaskは入力フック、対象の照合、終了計画、実際の強制終了を分けています。対象の候補を段階的に探し、子プロセスを先に並べようとする計画で複数プロセスの終了を扱います。ただし、複数ルート間では子優先を保証しません。

一方、候補の部分一致、時刻を取得できなかった場合の扱い、スナップショット後のPID再利用には限界があります。強制終了の安全性は、保護リストや単体テストだけで保証できません。
