DetectionData は受信機が検知したビーコンのデータを定義・ハンドリングするサブシステムです。
このサブシステムは以下の 4 つのコードファイルで構成されています。

- DetectionData.js
- DetectionDataRepository.js
- Handler.js
- Router.js

# DetectionData.js

DetectionData のデータ構造を定義するクラスです。  
DetectionData の構造は以下の変数で構成されています。

- detectorNumber ... 検知した受信機の番号
- RSSI ... 検知されたビーコンの RSSI
- TxPower ... 検知されたビーコンの TxPower
- beaconID ... 検知されたビーコンの識別番号
- detectedTime ... 検知された時刻(unixtime)

# DetectionDataRepository.js

DetectionDataRepository は DetectionData の生成と永続化、検索などを担うオブジェクトです。
DetectionData の生成や削除、DB への DetectionData の登録や更新、DB の検索などを行います。

## addDetectionData

DetectionData の要素をまとめた json の配列を受け取り、まとめて DB へ登録を行うメソッドです。
引数として`detectorNumber`、`RSSI`、`TxPower`、`beaconID`、`detectedTime`をまとめたオブジェクトの配列を受け取り DetectionData を生成しまとめて DB へ登録します。  
戻り値として DB へのクエリ実行結果を返します。

## getDetectionData

引数に `BeaconID` と 取得したい `detectedTime` の期間を指定することで条件を満たす DetectionData の配列を返します。

# Router.js と Handler.js

`DetectionDataRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。`getDetectionData` はサーバー内部で位置推定にのみ使われているため、仕様は決められていますが実装はされていません。

| API                       | Method             |
| :------------------------ | :----------------- |
| `POST /api/detectionData` | `addDetectionData` |
| `GET /api/detectionData`  | `getDetectionData` |
