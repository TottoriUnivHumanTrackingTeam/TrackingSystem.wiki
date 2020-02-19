Location は施設内に設置した受信機の情報を定義・ハンドリングするサブシステムです。
このサブシステムは以下の 4 つのコードファイルで構成されています。

- Location.js
- LocationRepository.js
- Handler.js
- Router.js

# Location.js

Location のデータ構造を定義するクラスです。  
Location の構造は以下の変数で構成されています。

- beaconID ... 位置推定の対象となったビーコンの固有番号
- grid ... 推定結果の座標
- map ... 推定結果が含まれている MapID
- locatedTime ... 位置推定の実施時刻

# LocationRepository.js

LocationRepository は Tracker の生成と永続化、検索などを担うオブジェクトです。
Location の生成や削除、DB への Location の登録や更新、DB の検索などを行います。

## addLocation

引数として `beaconID`、`grid`、`map`、`locatedTime` をオブジェクトとしてまとめて受け取り Location を生成、DB へ登録を行います。  
戻り値として DB へのクエリ実行結果を返します。

## getLocationByTime

引数として `beaconID` と 取得したい期間を受け取り、該当する Location の配列を戻り値として返します。  
取得したい期間は開始時刻と終了時刻のペアで表現します。この時刻は UNIXTIME で扱います。

## getLocationByTimeAndMap

引数として `mapID` と 取得したい期間を受け取り、該当する Location の配列を戻り値として返します。  
取得したい期間は開始時刻と終了時刻のペアで表現します。この時刻は UNIXTIME で扱います。

## getLocationByBeaconIDOnly

引数として `beaconID` を受け取り、該当する Location の配列を戻り値として返します。  
実装してみたものの、現状利用していません(2020/2/20)。

## getLocationRecently

引数として `beaconID` を受け取り、該当する Location のうち最新のものを戻り値として返します。

# Router.js と Handler.js

`LocationRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。
Location は基本的にサーバサイド内部でのみ利用しているので、現状外部から API として利用できるメソッドは`getLocationByTimeAndMap`のみです。

| API                     | Method                    |
| :---------------------- | :------------------------ |
| `GET /api/location/:id` | `getLocationByTimeAndMap` |
