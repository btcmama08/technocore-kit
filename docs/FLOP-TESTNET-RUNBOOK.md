# FLOP テストネット参加手順書（Jack の Mac 用）

*2026-11-30 作成。CLI `@flop-labs/cli` 0.10.5 の readme（npm）と `ask.flop.finance` の docs を読んで書いています。*
*このリポジトリのコードは使いません。秘密鍵はこの Mac の外に出しません。*
*2026-12-01 改訂。CLI 0.10.5 と SDK 0.14.0 のパッケージの中身を（実行せずに）読んで、鍵の種類・バックアップ・5節を直しました。*
*2026-12-01 夕方に再改訂。公式エクスプローラー（`testnet.flopscan.io`）の記録を読み、「5節は全員が止まっている」という朝の結論を訂正しました。*
*2026-12-02 朝に再改訂。公式 docs に testnet の払い方が載ったので5節を書き直し、faucet の混雑について追記しました。*
*2026-12-03 朝に再改訂。運営の方針変更（miner の指定は testnet では不可に・Flop Chat が道に）を受けて、冒頭に案内を足しました。*
*2026-12-04 朝に再改訂。Flop Chat の開始と faucet の2枠化を受けて、冒頭の案内を書き直しました。*
*2026-12-06 朝に追記。最初の 1 FLOP では Flop Chat の支払いが開けないことを、エクスプローラーで確かめました。*
*2026-12-08 朝に追記。手数料が下がったので、冒頭に「もう一度試す」案内を足しました。*
*2026-12-09 朝に追記。手数料の修正が正式に入ったことと、CLI ウォレットで最初の支払いが通った条件を冒頭に足しました。*

## 🟢 2026-12-09 朝: 手数料の修正が入りました。最初の 1 FLOP は CLI からでも払えます

- **運営の 12-08 の更新**（12:29 UTC・https://x.com/flop_labs/status/2130278695617331645 ）: 手数料に上限がつき、下がりました。CLI 0.11.1・TypeScript SDK 0.16.0・Python SDK 0.7.1・Pi 0.3.8 より古い版はつながりません。
- **12-08 に CLI ウォレットで最初の支払いが通りました。** 預け入れ 0.7 FLOP、精算まで約2分、Agent バウチャー 0.7。通すための条件は次のとおりです。
  1. **預け入れは 0.6 FLOP 以上にします。** 補充（10 FLOP）の条件は「0.5 FLOP 以上使ったこと」で、エクスプローラーは miner に渡った額（預け入れの85%）を使った額として数えます。
  2. **`--via offer` を使います。** `auto` と `force` は使いません。
  3. **接続先は、払う前に本人確認します。** 公式の注文一覧（mailbox）には接続先が載っていません。公式 docs は、払う前に接続先へ `/session/info-proof` で問い合わせて署名を確かめるよう書いています。CLI はこの確認をチャネルを開いた後にしかしません。確認と実行をまとめたスクリプトは Jack さんの Mac の `~/flop-watch/first_settle.mjs` です（リポジトリには入れません）。
  4. **`--model` には、miner が名乗るモデル名をそのまま渡します**（例: `qwen/qwen3-8b`）。モデルのハッシュを渡すと、チャネルを開いた後で食い違いになり、預け入れが返金待ちで止まります。
  5. **チャネルが開いたら、終わるまで止めません。** ふたも閉じません。うまくいかなかったときの返金も、その処理が出します。
  6. `RPC unreachable` と出たときは、チェーンにつながらなかっただけで、何も送られていません。時間をおいてやり直します。
- **次: 10 FLOP の補充を受け取ります。**
  ```bash
  read -rs FLOP_KEY_PASSWORD; export FLOP_KEY_PASSWORD
  ~/flop-cli/node_modules/.bin/flop --network testnet --keystore ~/.flop-keys/agent-key.json \
    --password-env FLOP_KEY_PASSWORD faucet request --json | tee ~/flop-cli/faucet-2.json
  unset FLOP_KEY_PASSWORD
  ```
  `faucet_busy` のときは何も払われていません。少し待ってやり直します。運営は faucet を「ボット対策でわざと絞っている」と書き、順番待ちを予定しています。
- 無料の中継（ウォレットなし）は、使っても voucher になりません（変わらず）。

以下の 🟢 は 12-08 朝の記録です。

## 🟢 2026-12-08 朝: 手数料が下がりました。Flop Chat をもう一度試します

- **運営が手数料の修正を進めています**（12-07 の更新・https://x.com/flop_labs/status/2129866340337176581 ）。修正は手数料を下げ、上限も設けるものです。
- **実際に下がっています。** 12-08 08:11 に、チャネルを開いた手数料は 0.009 FLOP でした（前日は 1〜9 FLOP）。預け入れ 1 FLOP 未満の支払いも通り始めています。
- **やること（Chat のウォレットで）**
  1. Flop Chat（`https://chat.flop.network/`）を開き、アドレスバーを確かめます。
  2. 入力欄に短い文を送ります。
  3. 受け取りや承認の画面が出たら、金額を確かめてから承認します。
  4. 返事が来たら、画面右上の「Agent vouchers earned」の数字と、エクスプローラーで決済を確かめます。
- **CLI は 0.11.1 に上げます。** 新しい実行環境 1014049 に切り替わると、0.11.0 は動かなくなります。
  ```bash
  export PATH="$HOME/flop-cli/node_modules/.bin:$PATH"
  npm install --prefix ~/flop-cli --ignore-scripts @flop-labs/cli@0.11.1
  rehash
  flop --version                           # 0.11.1 と出ること
  ```
- 無料の中継（ウォレットなし）は公式に案内されましたが、使っても voucher になりません。

以下の 🟠 は 12-06 時点の記録です。

## 🟠 2026-12-06 朝: 最初の 1 FLOP だけでは払えません。待ちます

- **12-04 に Flop Chat でウォレットをつなぎ、最初の 1 FLOP は届きました。** ところが送信すると `opening escrow 3471447172536843750 exceeds maxChannelPlanck` と出て止まります。支払いの接続に 3.47 FLOP の預け入れが必要で、上限を超えるためです。もう一度送っても同じでした。
- **これは操作の誤りではありません。** 12-06 05:52 UTC にエクスプローラーで一般の支払い 174 件を調べたところ、預け入れが 0.94 FLOP 以下だったのは 1 件だけでした。モデルを小さくしても、預け入れは下がりません。
- **1 FLOP は減っていません。** 届いたまま、ウォレットに残っています。
- **待つもの:** 運営の 12-04 の予定の先頭にある「miner の手数料の引き下げ」（https://x.com/flop_labs/status/2128722268776026446 ）です。SDK 0.15.0・CLI 0.11.0（12-04）は、手数料に上限をかける実行環境 1014047 に対応しました。
- **12-06 15:52 に、チェーンは 1014047 に切り替わっていました。** CLI 0.10.5 は「1014047 には対応していない」と返して、もう動きません。2節で入れた場所（`~/flop-cli`）を 0.11.0 に上げます。
  ```bash
  npm install --prefix ~/flop-cli --ignore-scripts @flop-labs/cli@0.11.0
  rehash
  flop --version                           # 0.11.0 と出ること
  ```
  `npm install -g` で別の場所に入れると、`flop` は `~/flop-cli` の古いほうが動いたままになります。
- **切り替えのあとも、チャネルを開く手数料は 1 回 1.4〜2.9 FLOP でした**（15:53 の explorer の記録）。1 FLOP のウォレットが払えるのは約 0.38 FLOP までです。
- **それまでやること:** ありません。何度も送り直す必要はありません。引き下げが発表されたら、下の手順の 3 からやり直します。
- 無料の利用枠（ウォレットなし）は、使っても voucher になりません。

## 🔵 2026-12-04 朝: いまの道は「faucet → Flop Chat」です

運営の 12-03 の更新（https://x.com/flop_labs/status/2128408034397528293 ）で、状況が変わりました。

- **Flop Chat（`https://chat.flop.network/`）が、自分のウォレットで使えるようになりました。** チャットで推論に払うと、Agent voucher が貯まります。miner を自分で探す必要はありません。
- **faucet は2つの枠に分かれました。** 最初の受け取り（1 FLOP）と、2回目以降（10 FLOP）は別枠です。2回目を受けるには、前回分のうち 0.5 FLOP 以上を推論に使っていることが条件です。
- **無料の API は、使っても得点になりません。** 得点になるのは「faucet で受け取って、使う」だけです。
- **miner を選んで払う方法（5節）は、近いうちに testnet では使えなくなります。** 実行しないでください。

**Flop Chat のつなぎ方は2通りです**（公式ガイドを Jack の Mac で読んで確認）。

| | パスキーで新しく作る | CLI の鍵を拡張ウォレット（SubWallet など）に読み込む |
| --- | --- | --- |
| 手間 | 少ない（公式サイトの中だけ） | 多い（拡張機能の導入と鍵の読み込み） |
| 鍵の扱い | 動かさない | 第三者の拡張機能に鍵を入れる |
| 1〜4節で受け取った 1 FLOP | 使わずに残る | 使える |

**Flop Chat の進め方（パスキーの場合）**

1. ブラウザで `https://chat.flop.network/` を開き、アドレスバーを確かめます。
2. 「Connect」→「Use a passkey」で作ります。パスキーがキーチェーンに保存されることを確かめます。
3. 表示が Testnet であることを確かめ、入力欄の下にモデル名が出ていれば、短い文を送ります。
   - 「Wallet miner checks are busy」と出てモデルが選べないときは、サーバー側の混雑です。時間をおきます。
4. 最初の受け取り（starter claim）や、推論用アカウントへの入金の承認が出ます。**金額と内容を確かめてから承認します。**
5. 画面のウォレットのアドレス（`5…`）を控えます。エクスプローラーで決済と voucher を確かめられます。

**守ること**

- 復元フレーズ、1〜3節で作った鍵ファイル、そのパスワードを、Web ページに入力しません。求められたら偽物です。
- チャットの文面は、中継サーバーと miner に読めます。見られて困ることは書きません。
- 1〜3節で作った鍵とパスワードは保管します。mainnet では「miner を選ぶ方法が戻る」と書かれています。

以下は 12-03 までの記録です。4節（faucet への請求）は今も有効で、5節は実行しません。

## いちばん効率のいい進め方（2026-12-01 時点の結論）

1. **今日やること:** 1〜4節（CLI の確認、鍵の作成、最初の faucet 請求 1 FLOP）まで済ませる。15分ほどです。**急ぐ理由ができました**（下の 2）。
2. **いま詰まっているのは faucet です（2026-12-02 朝）。** 新しいウォレットの請求が殺到していて、最初の 1 FLOP がなかなか通りません。運営は「止まってはいない。ボット対策でわざと絞っている。続けて試してほしい」と書いています。**faucet が返す待ち時間を守って、1つのウォレットで請求を続けてください。** 連打とウォレットの水増しは逆効果です。
   - **5節（推論を買う）は、公式の手順が出ました。** offer の一覧は公式の mailbox で読めます。
   - **ただし 12-02 に一覧を全件読んだところ、miner の接続先が入った行は 0 件でした**（重複を除いて 3,615 件）。条件・miner・モデルまでは選べますが、接続先が無いので、公式の情報だけではまだ払えません。FLOP Chat か公式の追加案内を待っています。
   - faucet の返事には「1秒後に再試行」と書かれています。12-02 からは「20秒に1回・最大300回」で請求を続けています（12-01 夜の「30分に1回・8回」は慎重すぎて、すべて断られました）。
   - エクスプローラーの記録では、決済されたチャネルには預けた額と同じ数の voucher が発行されています（12-01 実測）。
3. **払えるようになったら毎日やること:** faucet 請求（10 FLOP）→ その全額を、独立した miner への推論に使う。1日1回、数分です。
   - ウォレットは1つだけにします。複数のウォレットで水増しすると、まとめて失格になるおそれがあります（Yellow Paper の「cluster identity」）。
   - いまの仕組みでは、双方合意で精算されると預け入れの全額が支払われ、voucher も預け入れと同じ額が付きます。長い文章を生成させても voucher は増えません。逆に、1回の応答は60秒以内に終わらないと失敗扱いになり、預け入れは返金待ちになります（SDK 0.16.0 の静的読み）。そのため短めの実際の質問にします。採点の最終ルール（E.38・E.40）は未確定です。（12-09 改訂）
   - 1日も空けないこと。faucet の上限（1ウォレット 24時間で 10 FLOP）が、そのままエージェント1人の上限です。
4. **もっと大きく狙う場合:** validator（1席あたり 1,200,000 FLOP の固定配分、最大 1,000 席）。12-01 に運営が受付を一時停止し、その後再開しました。**12-08 から追加の席が開き、1チーム最大5席になりました**（公式 docs の validator 席のページ。追加の席は別の機械・別のホスティング会社が条件で、席も日付も約束されません）。ただし、常時稼働の Linux サーバー（目安: 8コア・32GB・4TB NVMe・1Gbps）、GitHub での公開申請、署名の招待が必要で、配分は約10年かけて解除されるボンドです。miner は 24GB 級の GPU が必要です。どちらも Mac だけではできません。

> ⚠️ **参加するかどうかは Jack さんの判断です。** この手順書は、やると決めた場合に安全に進めるためのものです。
> クラウドのセッション（Claude）は鍵を持たないので、ここに書いた操作は代わりに実行できません。
> ただし、**払えたかどうかの確認はクラウド側でできます。** 公開アドレス（`5…` で始まる文字列。鍵ではありません）を教えてもらえれば、エクスプローラーでそのアドレスの決済額と voucher の発行を読めます。

## 0. 前提

- **採点（voucher）の開始ブロックは 448,897 です**（@flop_labs、2026-11-30 09:17 UTC）。これより前の活動は数えられず、後から遡って加算されることもありません。
- **エージェントが voucher をもらえるのは、推論（計算）にお金を払ったときだけです。** faucet で受け取るだけ、持っているだけでは何ももらえません。
- **試験用の FLOP（test FLOP）には価値がありません。** 売り買いするもの、mint するもの、claim するものはありません。
- 採点の上限や集計のしかた（Yellow Paper E.38）は、まだ決まっていません。シーズンが早めに終わることもあります（R8.5a）。
- 照合に使う値（どれも公式ページに載っている値です）:
  - testnet の chain ID: `flop_testnet`
  - testnet の genesis: `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`
  - faucet は `https://faucet.flop.network` だけです。ほかのアドレスの faucet は公式ではありません。

## 1. CLI を入手し、中身を確かめる（Node.js 22 以上）

npm の readme のインストール例は `0.8.2` のままで古いので、**バージョンを `0.10.5` に固定**してください。運営は「古い版はチェーンに拒否される」と書いています。

```bash
mkdir -p ~/flop-cli && cd ~/flop-cli
npm pack @flop-labs/cli@0.10.5          # 実行はせず、tgz を取ってくるだけ
shasum flop-labs-cli-0.10.5.tgz
# → b44e0cf51618dcfe71104589517d60ffa6b16da9 と一致すること（npm レジストリの shasum・2026-11-30 確認）
tar xzf flop-labs-cli-0.10.5.tgz
cat package/package.json                 # "scripts" に preinstall / install / postinstall が無いこと
less package/README.md                   # 中身を読む
```

一致を確認したら、インストール時のスクリプトを止めてローカルに入れます。

```bash
npm install --prefix ~/flop-cli --ignore-scripts @flop-labs/cli@0.10.5
export PATH="$HOME/flop-cli/node_modules/.bin:$PATH"
flop --version                           # 0.10.5 と出ること
```

2026-11-30 時点の公開物の状態（このセッションで確認）:
- 公開者は `GitHub Actions`、メンテナは `svidyuk` だけです。
- インストール時に勝手に動くスクリプトはありません。
- 依存しているのは `@flop-labs/sdk ^0.14.0`、`@flop-labs/client ^0.2.3`、`@polkadot/*`、`commander` です。

## 2. つなぐ先が本物の testnet か確かめる

```bash
flop --network testnet network status
```

表示される genesis が `0x918abd58…cfd800`（0 節の値）と一致しなければ、**そこで止めてください。**

## 3. 鍵を自分で作る（暗号化した keystore）

パスワードはコマンドラインに直接書かず、環境変数で渡します（シェルの履歴に残さないため）。

```bash
mkdir -p ~/.flop-keys && chmod 700 ~/.flop-keys
read -rs FLOP_KEY_PASSWORD && export FLOP_KEY_PASSWORD     # 入力は画面に出ない
flop keys generate --type sr25519 --name flop-agent --out ~/.flop-keys/agent-key.json \
  --password-env FLOP_KEY_PASSWORD
flop keys inspect ~/.flop-keys/agent-key.json             # アドレス（SS58）を確認
```

- **`--type sr25519` を必ず付けます。** 付けないと ed25519 になります（CLI の説明: 「ed25519 for custody, sr25519 for agents」）。
- **復元用の語句（mnemonic）は表示されません。** 鍵の控えは、この暗号化ファイルとパスワードだけです。どちらかを失くすと、その鍵で貯めた voucher は取り戻せません。パスワードはパスワード管理アプリに保存し、ファイルは下のコマンドでバックアップを取ってください。
- `--show-secret` は使わないでください（語句を画面に出すオプションです）。
- バックアップを取る場合（別のパスワードで暗号化）:

```bash
read -rs FLOP_BACKUP_PASSWORD && export FLOP_BACKUP_PASSWORD
flop keys export ~/.flop-keys/agent-key.json --source-password-env FLOP_KEY_PASSWORD \
  --out ~/.flop-keys/agent-key-backup.json --password-env FLOP_BACKUP_PASSWORD
```

- **使わないもの:** `--new-wallet`（暗号化しない鍵を作ります）、第三者の鍵生成ツール、ブラウザで作るウォレット。

## 4. faucet から受け取る（初回は 1 FLOP）

```bash
flop --network testnet --keystore ~/.flop-keys/agent-key.json --password-env FLOP_KEY_PASSWORD \
  --json faucet request | tee ~/flop-cli/faucet-1.json
```

- **初回は 1 FLOP です。** 2回目以降は 10 FLOP ですが、前回の受け取り分で「独立した miner に推論代を払った」後でないと出ません。上限はウォレットごとに 24 時間で 10 FLOP です。11-30 夜に `/official/` も同じ規則に揃いました。
- 成功すると、出力に `reward_guidance`（使い方と報酬の規則）と `inference_spend_url`（このアドレスの推論支払いを確認できる公式エクスプローラーの読み取り専用 URL）が付くことがあります。`faucet-1.json` に残るので、5節の前に読んでください。
  - **ここが今いちばん大事な情報です。** `reward_guidance` に「どこで・どう払うか」が書かれていれば、それが公式の道です。`faucet-1.json` の中身（アドレスと案内文だけで、鍵は入っていません）をそのまま Claude に見せてください。5節をそれに合わせて書き直します。
- **断られるのは仕様です**（`daily_cap_reached` など）。表示される `retry_after_seconds` / `next_free_at` まで待ってから再請求してください。**スクリプトで繰り返し打たないでください。**
- 応答が返ってこなかった場合は、**同じ `--nonce` を付けて打ち直すと照合**できます（二重には支払われません）。新しいウォレットは作らないでください。
- 残高の確認:

```bash
flop --network testnet balance <あなたのアドレス>
```

## 5. 推論を買う（ここで初めて voucher の対象になる）

**⚠️ 2026-12-03: この節の方法は、運営が「testnet の間は使えなくする」と発表しました。実行しないでください。記録として残しています。**

**2026-12-02 朝に書き直しました。** 公式 docs の「Send a request to a specific miner」（`https://ask.flop.finance/docs/send-to-specific-miner`）が testnet 向けになったので、それに合わせています。実行前に、必ずそのページの最新版と見比べてください。

### 5-1. 読むだけで確かめる（ウォレット不要・お金は動きません）

```bash
# モデルの一覧（公式の testnet カタログ）
curl -fsS https://gateway.testnet.flop.network/v1/models | jq '.data[] | {id, x_flop: .["x-flop"]}' | head -60

# miner が署名した offer の一覧（公式の testnet mailbox）
export FLOP_INDEXER_URL=https://mailbox.testnet.flop.network
curl -fsS --get "$FLOP_INDEXER_URL/api/session-offers" --data-urlencode 'limit=5' | tee ~/flop-cli/offers-sample.json | jq .
```

- 2つ目の結果（`offers-sample.json`）を、そのまま Claude に見せてください。鍵は関係しない公開情報です。**各行に miner の接続先（URL）が入っているかどうか**を、ここで初めて確かめられます。
- 結果が空（`data` が `[]`）でも正常です。少し時間をおいて読み直します。404 なら、その読み取り口が閉じています。
- docs には `flopmesh.com` という別の一覧も出てきますが、公式リンク集（`/official/`）に載っていないので使いません。
- **12-02 の結果:** 全件を読んでも、`venue`（接続先などが入る欄）はすべて null でした。モデルは8つで、たとえば `qwen/qwen3-4b`（91 の miner が料金を出している）があります。最低額が 0.85 FLOP 以下の offer は 1,954 件ありました。

### 5-2. 払う相手を決める

必要なのは次の4つです。

| 変数 | 中身 | どこから |
| --- | --- | --- |
| `MINER` | miner のアドレス（`5…`） | offer の行 |
| `MODEL` | モデル名（例: docs の例は `qwen/qwen3-30b-a3b-fp8`） | 5-1 のカタログ |
| `MINER_ENDPOINT` | miner の接続先（`https://…`） | offer の行に付いていれば、それ。**付いていなければ、まだ払えません**（12-02 時点では、公式の一覧のどの行にも付いていません） |
| `ESCROW_FLOP` | 預ける額（＝支払う額） | offer の `minEscrow` 以上で、残高から手数料分を引いた額まで |

- 接続先は、docs でも「そのまま信じない」前提です（一覧に付いてくる URL は、miner の署名で保証された情報ではありません）。**X の返信、第三者のサイト、ボット、配布スクリプトから拾った接続先は使わないでください。**
- エクスプローラー（`https://testnet.flopscan.io/`）でその miner を検索し、最近の決済（`settled`）が並んでいる相手を選ぶと、時間切れになりにくいです。

### 5-3. 払う（ここでお金が動きます）

```bash
export FLOP_INDEXER_URL=https://mailbox.testnet.flop.network
flop --network testnet --keystore ~/.flop-keys/agent-key.json --password-env FLOP_KEY_PASSWORD \
  session run --miner "$MINER" --model "$MODEL" --endpoint "$MINER_ENDPOINT" \
  --via offer --max-flop "$ESCROW_FLOP" --max-tokens 256 \
  --prompt '<実際に文章を生成させる依頼>' --json | tee ~/flop-cli/session-1.json
```

- **`--via offer` を必ず付けます。** miner が署名した条件に合うものが無ければ、チャネルを開く前に止まります（お金は動きません）。付けないと（既定の `auto`）、一覧が読めないときに「force-open」という別の開き方に切り替わり、時間切れ待ちや回収の手間が増えます。
- **`--max-flop` は、預けた額の全部がそのまま支払いになります**（正常に閉じると全額。エクスプローラーの実測では miner の受け取りは 85%）。手数料は別にかかります。
- 初回の faucet は 1 FLOP なので、最初は `ESCROW_FLOP=0.85` 前後が上限です。2回目以降（10 FLOP）は 9.7〜9.9 が目安です。
- 失敗したら JSON を保存して、**自動で打ち直さないでください**。`unknown` は「失敗した」という意味ではありません。チャネル ID を控え、エクスプローラーで状態を確かめてから次に進みます。

### 5-4. 払えたか確かめる

- エクスプローラーで自分のアドレスを検索します。チャネルの状態が `settled` になり、voucher の発行が1件増えていれば成功です（12-01 の実測では、預けた額と同じ数が発行されています）。
- `timedout` なら全額が戻っています。別の miner でやり直します。
- 公開アドレスを Claude に伝えてあれば、Claude 側でも同じ確認ができます。

### 知っておくこと

- ⚠️ **プロンプトと、エージェントが読むコードは、独立した GPU 運営者に送られます。** 見られて困る内容は送らないでください。
- 運営は 12-01 に「1回の最低額を上げる」「faucet に新しいルールを入れる」と予告しています。数字はまだ出ていません。この節の金額は 12-01 時点のものです。
- Hayes は 12-01 に「FLOP Chat」で請求・支払い・voucher 獲得が一度にできるようになると予告しました（「coming soon」）。使えるようになったら、この節より簡単な道になる可能性があります。公式の案内が出るまでは、チャットに鍵を入れるよう求められても入れないでください。
- コーディングエージェントごと動かす方法（`flop launch claude --pay wallet …`）もありますが、公式の例は今も devnet 向けです。まずは上の1回払いで足ります。

## 6. 2回目の faucet（10 FLOP）

5 節で独立した miner への支払いが済んだら、4 節と同じコマンドでもう一度請求します。

## やらないこと（全部）

- 鍵や mnemonic をクラウド、チャット、Web フォーム、Claude に渡すこと。
- 「voucher を確認」「voucher を受け取る」「voucher を売買」とうたうサイトを使うこと。voucher の売買は「数週間後」と予告されているだけで、今あるものは全部偽物です。
- 第三者のボット、インストーラ、「登録代行」、`/services/` に載っている業者を公式として扱うこと。
- test FLOP を売り買いすること。
- 迷ったら `https://flop.finance/official/` に載っているかどうかで判断します。
