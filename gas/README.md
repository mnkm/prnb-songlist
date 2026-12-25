# GAS(Google Apps Script)プロジェクト

楽曲データを Google スプレッドシートから取得し、JSON として返す Web アプリ(`js/script.js` が呼び出す URL)のソースを、[clasp](https://github.com/google/clasp) を使ってこのディレクトリで管理します。

- スクリプト ID: `1WbtgJ2MVyU_T_I0_yAHClMSnx0Nl9l49x0Q035p4ASWnDXSz4WBlDK2l`

## 初回セットアップ

リポジトリのルートで次のコマンドを実行します。`package.json` の npm scripts は、すべて `gas/` の中のファイルを対象にします。

```bash
# 1. 依存パッケージ(clasp)をインストールする(リポジトリのルートで一度だけ)
npm install

# 2. Google アカウントでログインする(ブラウザが開くので認証する)
npm run gas:login

# 3. 既存のスクリプトを gas/ に取得する
npm run gas:clone
```

`gas:login` は `~/.clasprc.json` に認証情報を保存します(Git には含まれません)。PC ごとに一度実行します。

## 日常の開発フロー

```bash
# スクリプトエディタの最新の内容を取得する
npm run gas:pull

# ローカルの変更をスクリプトエディタへ反映する
npm run gas:push

# スクリプトエディタをブラウザで開く
npm run gas:open

# 現在のデプロイの一覧を確認する
npm run gas:deployments

# 既存のデプロイを新しいバージョンに更新する(公開 URL は変わらない)
npm run gas:deploy -- -i <デプロイ ID>

# 新しいデプロイを作成する(公開 URL が新しく発行される)
npm run gas:deploy
```

## 注意事項

- 公開中の `exec` URL(`js/script.js` の `loadTable()` で使用)は、デプロイを新規作成しない限り変わりません。新規作成には、`clasp deploy` と、スクリプトエディタからのデプロイの両方が含まれます。
- `clasp push` で変わるのは、スクリプトエディタのコードとテスト用の `dev` URL だけです。公開中の `exec` URL に反映するには、push のあとに既存のデプロイを新しいバージョンへ更新します。`npm run gas:deploy -- -i <デプロイ ID>` を実行するか、スクリプトエディタの「デプロイを管理」で編集して新バージョンを選びます。デプロイ ID は `npm run gas:deployments` で確認できます。
- `appsscript.json` の `oauthScopes` を変更した場合は、スクリプトエディタで関数を一度実行し、権限を承認し直す必要があります。
- `gas/.clasp.json` に含まれるスクリプト ID は秘密の情報ではないため、リポジトリにコミットして構いません。認証情報は別のファイル(`.clasprc.json`)にあります。
- スプレッドシートのデータは、このリポジトリでは管理していません。
