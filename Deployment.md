## Frontend

- Main: main branch of [togodx/togodx-app](https://github.com/togodx/togodx-app/tree/main)
- Dev: develop branch of [togodx/togodx-app](https://github.com/togodx/togodx-app/tree/develop)

## Backend

- SPARQList
  - sparqlist-production: https://integbio.jp/togosite/sparqlist/
  - sparqlist-dev: https://integbio.jp/togosite_dev/sparqlist/
- DX-server
  - dx-server-ep:
    - app/main: https://togodx.dbcls.jp/human/
    - app/develop: http://togodx-dx-server-dev.s3-website-ap-northeast-1.amazonaws.com
  - dx-server-aws: TBA

## Deployment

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
