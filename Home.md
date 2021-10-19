Welcome to the togodx-config-human wiki!

## 目次

* [[Deployment]] サーバ設置状況
* [[Mapping IDs Example]] Map your IDs のサンプル例

## 関連情報

* [TogoDX説明スライド](https://docs.google.com/presentation/d/1mlRAX8Hyt4C-X9s6-sACo2s8R2UU-LuQjMdt6qyj_u0/edit?usp=sharing)
* [TogoDX-server設置手順Wiki](https://github.com/togodx/togodx-server/wiki)

### TODO

* [今後すべきこと](https://docs.google.com/document/d/17BIkRUhNx_VZ7bvFLW1CF6zVJqKi7Wi0sM7XrCNasSU/edit) (DBCLS Google docs)
  * 本当にあるべきバーをもう少し真面目に考えていく
    * バーを増やしていくためにも汎用的にするためにも RDF-config を整備し、そこからの SPARQList 生成フローを確立する
  * 俯瞰ビューに求められるものを再考する、データサイエンスのための結果取得を改善する
    * Gapminder的プロットやデータフレームの高度化
* [TODOリストシート](https://docs.google.com/spreadsheets/d/1Co_3yo9UBy3CMVVepYPKLv8sJJEqCbny/edit#gid=1834326510) (DBCLS Google sheets)
  * 技術的な落ち穂拾い

### わりと急ぎメモ

* properties.json → attributes.jsonに移行する時にフラグ化したいもの
  * ソート順の mode
  * DAGかどうか
  * Map your IDsの対象とするかどうか
  * Select target dataset の対象とするかどうか

* View resultsのJSON改訂
  * → Map attributesが遅い部分のロジック改修

* ルーティングの変わったIDペアの relations への取り込み

