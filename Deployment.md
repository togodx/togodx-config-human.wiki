## Actions

togodx/togodx-config-human の repo で設定してある actions は以下。

- [build-document](https://github.com/togodx/togodx-config-human/blob/develop/.github/workflows/build-document.yaml)
  - togodx の `docs` をビルドする。手動実行のみ。
- [deploy.dx-server.dev](https://github.com/togodx/togodx-config-human/blob/develop/.github/workflows/deploy.dx-server.dev.yaml)
  - dev 環境のデプロイする。`develop` ブランチに push されると走る。togodx/togodx-app の変更のみ反映させるため、手動でも実行できる。
- [deploy.production](https://github.com/togodx/togodx-config-human/blob/develop/.github/workflows/deploy.production.yaml)
  - production 環境のデプロイする。`main` ブランチに push されると走る。togodx/togodx-app の変更のみ反映させるため、手動でも実行できる。
- [release](https://github.com/togodx/togodx-config-human/blob/develop/.github/workflows/release.yaml)
  - ソースコードを zip に固めて github 上で release する。 `main` ブランチに push されると走る。

togodx/togodx-app では 手動もしくは `develop` ブランチへの push で走る dev 環境へのデプロイ action がある ([deploy.dx-server.dev](https://github.com/togodx/togodx-app/blob/develop/.github/workflows/deploy.dx-server.dev.yaml)) が、これは app 変更後の動作確認用。

## Frontend

- Main: main branch of [togodx/togodx-app](https://github.com/togodx/togodx-app/tree/main)
- Dev: develop branch of [togodx/togodx-app](https://github.com/togodx/togodx-app/tree/develop)

## Backend

- SPARQList
  - sparqlist-production: https://integbio.jp/togosite/sparqlist/
  - sparqlist-dev: https://integbio.jp/togosite_dev/sparqlist/
- DX-server
  - dx-server-ep: https://togodx.dbcls.jp/human/breakdown
  - dx-server-aws: TBA

## Deployment

### 202211

|Env|app URL|config-human branch|backend|
|:--|:--|:--|:--|
|Production|https://togodx.dbcls.jp/human/|main|ep.dbcls.jp|
|Development|http://togodx-dx-server-dev.s3-website-ap-northeast-1.amazonaws.com/|dev|ep.dbcls.jp|

### 202201-

|Backend/Frontend|Main|Dev|
|:--:|:--:|:--:|
|sparqlist-dev||[sparqlist-dev](http://togodx-dev-dev.s3-website-ap-northeast-1.amazonaws.com/)|
|dx-server-ep||[dx-server-dev](http://togodx-dx-server-dev.s3-website-ap-northeast-1.amazonaws.com)|
|dx-server-aws|[togodx.dbcls.jp/human](https://togodx.dbcls.jp/human/)||

#### S3 bucket

- `sparqlist-dev`: togodx-sparqlist-dev
- `dx-server-dev`: togodx-dx-server-dev
- `togodx.dbcls.jp/human`: togodx-dx-server

### 旧

|Backend/Frontend|Main|Dev|
|:--:|:--:|:--:|
|sparqlist-production|[production](http://togodx-production.s3-website-ap-northeast-1.amazonaws.com/)|[dev-pro](http://togodx-dev-production.s3-website-ap-northeast-1.amazonaws.com/)|
|sparqlist-dev||[dev-dev](http://togodx-dev-dev.s3-website-ap-northeast-1.amazonaws.com/)|
|dx-server-ep|[dx-server](https://togodx.dbcls.jp/human/)|[dx-server-dev](http://togodx-dx-server-dev.s3-website-ap-northeast-1.amazonaws.com)|
|dx-server-aws|dx-server-aws (TBA)||

## ToDo

- [x] app の現行の develop を main にマージしてリリースを作る (PR+action)
- [x] dx-server が app の main を参照するように actions を修正する
- [x] dx-server-dev bucket を作って app の dev を参照してデプロイする actions を作る
