# FLOP テストネット参加手順書（Jack の Mac 用）

*2026-11-30 作成。CLI `@flop-labs/cli` 0.10.5 の readme（npm）と `ask.flop.finance` の docs を読んで書いています。*
*このリポジトリのコードは使いません。秘密鍵はこの Mac の外に出しません。*

> ⚠️ **参加するかどうかは Jack さんの判断です。** この手順書は、やると決めた場合に安全に進めるためのものです。
> クラウドのセッション（Claude）は鍵を持たないので、ここに書いた操作は代わりに実行できません。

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
flop keys generate --name flop-agent --out ~/.flop-keys/agent-key.json \
  --password-env FLOP_KEY_PASSWORD
flop keys inspect ~/.flop-keys/agent-key.json             # アドレス（SS58）を確認
```

- 復元用の語句（mnemonic）が表示されたら、紙に書いてオフラインで保管します。**どこにも貼り付けず、誰にも、どのサイトにも、Claude にも見せないでください。**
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
- **断られるのは仕様です**（`daily_cap_reached` など）。表示される `retry_after_seconds` / `next_free_at` まで待ってから再請求してください。**スクリプトで繰り返し打たないでください。**
- 応答が返ってこなかった場合は、**同じ `--nonce` を付けて打ち直すと照合**できます（二重には支払われません）。新しいウォレットは作らないでください。
- 残高の確認:

```bash
flop --network testnet balance <あなたのアドレス>
```

## 5. 推論を買う（ここで初めて voucher の対象になる）

**⚠️ ここは公式の手順書がまだ追いついていない部分です。** docs と readme の例はどれも devnet 向けで、testnet の miner の一覧や接続先は文書に出ていません（2026-11-30 時点）。まずヘルプを読んでください。

```bash
flop launch --help
flop session run --help
```

**11-30 夜の追記:** 公式の新ページ `https://flop.finance/coding-agents/` に、ウォレットから払う手順が出ました（例はすべて devnet 向け）。testnet で使うなら、次の形が最も公式に近いです（`--network` だけを `testnet` にしたもの）。

```bash
flop --network testnet --keystore ~/.flop-keys/agent-key.json --password-env FLOP_KEY_PASSWORD \
  launch claude --pay wallet --miner MINER_ACCOUNT --endpoint MINER_URL --model MODEL_ID \
  --budget-flop 0.5 --max-channel-flop 0.05 --top-up-flop 0.01
```

- `--budget-flop` はこの経路で使う総額の上限、`--max-channel-flop` は1チャネルの上限（チャネルを正常に閉じると全額が miner に払われます）、`--top-up-flop` は作業中に1回で足す額です。手数料は別にかかります。初回の faucet は 1 FLOP なので、上の例は小さい値にしてあります（公式の例は 20 / 5 / 1）。
- miner の情報（MINER_ACCOUNT・MINER_URL・MODEL_ID）は、公式ページから `send-to-specific-miner` を見るよう案内されています。ただし、そこに testnet の miner は載っていません。
- 途中で切れたチャネルのお金は、チャネルの期限が切れた後に `launch claude --pay wallet --recover` で取り戻せます（miner や上限の指定は付けません）。
- ⚠️ **プロンプトと、エージェントが読むコードは、独立した GPU 運営者に送られます。** 見られて困るコードやデータのあるフォルダでは使わないでください。空のフォルダで試すのが安全です。

以下は 11-30 朝の時点で書いた候補です。

- **A. ネットワークのカタログを使う方法**（readme:「Direct wallet sessions use the network catalog.」）
  ```bash
  flop --network testnet --keystore ~/.flop-keys/agent-key.json --password-env FLOP_KEY_PASSWORD \
    launch claude --pay wallet
  ```
  readme の例は `--network devnet` です。testnet でも同じように動くかは、ヘルプと実際の表示で確かめてください。
- **B. miner を指名する方法**（`session run`）。miner の SS58 アドレスと、公開されている HTTPS の接続先が必要です。
  ```bash
  flop --network testnet --keystore ~/.flop-keys/agent-key.json --password-env FLOP_KEY_PASSWORD \
    session run --miner '<miner-ss58>' --model '<model>' --endpoint '<https://…>' \
    --via auto --prompt 'Reply OK.' --max-flop 0.01 --max-tokens 8 --json | tee ~/flop-cli/session-1.json
  ```

**どちらの方法でも守ること**
- **`--max-flop` は、預けた額の全部がそのまま支払いになります**（使わなかった分は返ってきません）。手数料は別にかかります。小さく、たとえば `0.01` から始めてください。docs の例では最低額は約 0.0072 FLOP です。
- 失敗したら JSON を保存して、**自動で打ち直さないでください**。`unknown` は「失敗した」という意味ではありません。チャネル ID を控えて、状態を確認してから次に進みます。
- miner の情報を、X の返信や Discord・Telegram、第三者のサイトから拾わないでください。公式（`/official/`、`/docs/`、`@flop_labs`）だけを使います。

## 6. 2回目の faucet（10 FLOP）

5 節で独立した miner への支払いが済んだら、4 節と同じコマンドでもう一度請求します。

## やらないこと（全部）

- 鍵や mnemonic をクラウド、チャット、Web フォーム、Claude に渡すこと。
- 「voucher を確認」「voucher を受け取る」「voucher を売買」とうたうサイトを使うこと。voucher の売買は「数週間後」と予告されているだけで、今あるものは全部偽物です。
- 第三者のボット、インストーラ、「登録代行」、`/services/` に載っている業者を公式として扱うこと。
- test FLOP を売り買いすること。
- 迷ったら `https://flop.finance/official/` に載っているかどうかで判断します。
