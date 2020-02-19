Map と [Meta](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Meta) は施設の地図を定義・ハンドリングするサブシステムです。  
Meta は施設区画を表現し、Map は施設の部屋を表現しており、Meta は Map を包含しています。なぜこのような実装になったかは筆者(牧田)の修論か、実装を担当した佃の卒論を参照してください。  
Map サブシステムはそれぞれ以下のコードファイルで構成されています。

- Map.js
- MapRepository.js
- Handler.js
- Router.js

# Map.js

Map のデータ構造を定義するクラスです。
Map の構造は以下の変数で構成されています。

- name ... Map の名称
- mapID ... map の固有 ID (UUIDv4)
- size ... Map の地図上の範囲
- mName ... 属している Meta の名称

size は以下のような構造の座標のリストで表現します。

```
{
  max: { x: 100, y: 100 },
  min: { x: 0, y: 0 }
}
```

# MapRepository.js

MapRepository は Map の生成と永続化、検索などを担うオブジェクトです。
Map の生成や削除、DB への Map の登録や更新、DB の検索などを行います。

## addMap

引数として `name` 、`size`、 `mName` をオブジェクトとしてまとめて受け取り Map を生成、DB へ登録を行います。  
戻り値として DB へのクエリ実行結果を返します。

## removeMap

引数として `name` を受け取り、該当する Map を DB から削除します。  
戻り値として DB へのクエリ実行結果を返します。  
_コレ mapID で削除できるようにしないと使えないのでは？ To 佃君_

## getMap

引数として `name` を受け取り該当する Meta を DB で検索し、戻り値として該当する Meta のデータを返します。  
現状はサーバーサイドでのみ利用しているため、実装はされていますが API にルーティングされていません。  
_コレ mapID で削除できるようにしないとユニークにできないのでは？ To 佃君_

## getAllMap

DB に登録されているすべての Map のデータの配列を返します。

# Router.js と Handler.js

`DetectorRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。

| API                   | Method      |
| :-------------------- | :---------- |
| `GET /api/map`        | `getAllMap` |
| `POST /api/map`       | `addMap`    |
| `DELETE /api/map/:id` | `removeMap` |
