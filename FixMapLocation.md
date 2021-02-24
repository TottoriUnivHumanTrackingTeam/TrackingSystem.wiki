FixMapLocation は location の MapID を補正した後のデータを扱います。（テスト用）
また、施設内に設置した受信機の情報を定義・ハンドリングするサブシステムです。
このサブシステムは以下の 4 つのコードファイルで構成されています。

- FixMapLocation.js
- FixMapLocationRepository.js
- Handler.js
- Router.js

# FixMapLocation.js

FixMapLocation のデータ構造を定義するクラスです。  
FixMapLocation の構造は以下の変数で構成されています。

- beaconID ... 位置推定の対象となったビーコンの固有番号
- grid ... 推定結果の座標
- map ... 推定結果が含まれている MapID
- locatedTime ... 位置推定の実施時刻
- alert ... 直後の FixMapLocation の実施時刻が設定した値より遅いかどうか

# FixMapLocationRepository.js

FixMapLocationRepository は Tracker の生成と永続化、検索などを担うオブジェクトです。
FixMapLocation の生成や削除、DB への FixMapLocation の登録や更新、DB の検索などを行います。

## addLocation

引数として `beaconID`、`grid`、`map`、`locatedTime`、`alert` をオブジェクトとしてまとめて受け取り Location を生成、DB へ登録を行います。  
戻り値として DB へのクエリ実行結果を返します。

## getLocationByTime

引数として `beaconID` と 取得したい期間を受け取り、該当する Location の配列を戻り値として返します。  
取得したい期間は開始時刻と終了時刻のペアで表現します。この時刻は UNIXTIME で扱います。

# Router.js と Handler.js

`FixMapLocationRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。
Location は基本的にサーバサイド内部でのみ利用しているので、現状外部から API として利用できるメソッドは`getLocationByTimeAndMap`のみです。

| API                     | Method                    |
| :---------------------- | :------------------------ |
| `GET /api/location/:id` | `getLocationByTimeAndMap` |