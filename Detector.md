Detector は施設内に設置した受信機の情報を定義・ハンドリングするサブシステムです。
このサブシステムは以下の 4 つのコードファイルで構成されています。

- Detector.js
- DetectorRepository.js
- Handler.js
- Router.js

# Detector.js

Detector のデータ構造を定義するクラスです。  
Detector の構造は以下の変数で構成されています。

- detectorNumber ... 受信機の番号
- detectorGrid ... 受信機の地図上の座標
- detectorMap ... 受信機の設置場所の [MapID](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Map-And-Meta)
- detectorActiveLastTime ... 受信機の動作確認の最終時刻
- IPAddress ... 受信機の IP アドレス
- SSID ... 受信機の接続されているルーターの名称

`detectorGrid` は x 座標と y 座標のペアで定義されます。  
受信機は 1 分ごとに自身の IP アドレスと SSID を生存信号としてサーバーに送信しています。この生存信号を受け取ると`detectorActiveLastTime`、`IPAddress`そして `SSID` が更新されます。

# DetectorRepository.js

DetectorRepository は Detector の生成と永続化、検索などを担うオブジェクトです。
Detector の生成や削除、DB への Detector の登録や更新、DB の検索などを行います。

## addDetector

引数として`detectorNumber`、`detectorGrid`、`detectorMap`をオブジェクトとしてまとめて受け取り Detector を生成、DB へ登録を行います。  
戻り値として DB へのクエリ実行結果を返します。

## getDetector

`detectorNumber`を引数として受け取り該当する Detector を DB で検索し、戻り値として該当する Detector のデータを返します。  
引数を指定しなかった場合にはすべての Detector の情報を配列にして返します。

## removeDetector

`detectorNumber`を引数として受け取り該当する Detector を DB から削除します。  
戻り値として DB へのクエリ実行結果を返します。

## updateDetector

更新したい Detector の`detectorNumber`と更新後の Detector の情報をオブジェクトとしてまとめて引数として受け取り、Detector の情報の更新を行います。  
戻り値として DB へのクエリ実行結果を返します。

## updateDetectorActiveLastTime

引数として `detectorNumber`、`IPAddress`、`SSID`をオブジェクトとしてまとめて受け取り、該当する`detectorNumber`の持つ Detector の `detectorActiveLastTime`、`IPAddress`、`SSID`を更新します。`detectorActiveLastTime` はメソッドが実行された時刻を取得して登録します。  
戻り値として DB へのクエリ実行結果を返します。

# Router.js と Handler.js

`DetectorRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。

| API                        | Method                         |
| :------------------------- | :----------------------------- |
| `GET /api/detector`        | `getDetector`                  |
| `POST /api/detector`       | `addDetector`                  |
| `DELETE /api/detector`     | `removeDetector`               |
| `PUT /api/detector/axis`   | `updateDetector`               |
| `PUT /api/detector/active` | `updateDetectorActiveLastTime` |
