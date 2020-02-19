[Map](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Map) と Meta は施設の地図を定義・ハンドリングするサブシステムです。  
Meta は施設区画を表現し、Map は施設の部屋を表現しており、Meta は Map を包含しています。なぜこのような実装になったかは筆者(牧田)の修論か、実装を担当した佃の卒論を参照してください。  
Meta サブシステムはそれぞれ以下のコードファイルで構成されています。

- Meta.js
- MetaRepository.js
- Handler.js
- Router.js

# Meta.js

Meta のデータ構造を定義するクラスです。
Meta の構造は以下の変数で構成されています。

- name ... Meta の名称
- size ... Meta の地図上の範囲
- mapIDList ... Meta に属している map の ID のリスト

size は以下のような構造の座標のリストで表現します。

```
{
  max: { x: 100, y: 100 },
  min: { x: 0, y: 0 }
}
```

# MetaRepository.js

MetaRepository は Meta の生成と永続化、検索などを担うオブジェクトです。
Meta の生成や削除、DB への Meta の登録や更新、DB の検索などを行います。

## addMeta

引数として `name` 、 `size` をオブジェクトとしてまとめて受け取り Meta を生成、DB へ登録を行います。  
戻り値として DB へのクエリ実行結果を返します。

## removeMeta

引数として `name` を受け取り、該当する Meta を DB から削除します。  
戻り値として DB へのクエリ実行結果を返します。

## getMeta

引数として `name` を受け取り該当する Meta を DB で検索し、戻り値として該当する Meta のデータを返します。
現状はサーバーサイドでのみ利用しているため、実装はされていますが API にルーティングされていません。

## getAllMeta

DB に登録されているすべての Meta のデータの配列を返します。

## updateMeta

引数として `name` と `mapID` を受け取り、`name` が一致する Meta の `mapIDList` に引数の`mapID`を追加します。  
戻り値として DB へのクエリ実行結果を返します。

# Router.js と Handler.js

`DetectorRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。

| API                    | Method       |
| :--------------------- | :----------- |
| `GET /api/meta`        | `getAllMeta` |
| `POST /api/meta`       | `addMeta`    |
| `PUT /api/meta`        | `updateMeta` |
| `DELETE /api/meta/:id` | `deleteMeta` |
