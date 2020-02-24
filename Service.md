Service には位置推定を行うサブシステムが定義されています。Service のサブシステムは以下のファイルで構成されています。

- PositionTracking.js
- PositionTrackingHandlers.js
- PositionTrackingRouter.js

# PositionTracking.js

位置推定を行うメソッドを定義しているクラスです。
定義されているメソッドは `updateLocations` と `positionCalc` と `estimationMap` の 3 つです。

`updateLocations` は推定を行う時刻 (`calcTime`) を引数として受け取り、計算に必要な情報の収集と計算結果の DB への登録を行います。
戻り値はありません。

`positionCalc` は `beaconID` と計算に使うデータの配列 (`detectionDatas`) を引数として受け取り、位置推定計算を行います。

`estimationMap` は計算結果の位置座標 (`grid`) を引数として受け取り、座標の属する `map` を割り出します。

## 位置推定処理全体の流れ

位置推定処理の全体の流れは以下のようになっています。

### 1. 全 Tracker の情報を取得

[TrackerRepository](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker#trackerrepositoryjs) の [`getAllTracker`](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker#getalltracker) により全ての Tracker の一覧を取得します。  
このあとの処理は各 Tracker 毎に繰り返し実施します。

### 2. detectionData を取得

[DetectionDataRepository](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/DetectionData#detectiondatarepositoryjs)の [`getDetectionData`](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/DetectionData#getdetectiondata) に引数として Tracker の `beaconID` と DetectionData を取得する期間(`calcTimeQuery`)を渡し、指定条件をみたす DetectionData を取得します。

`calcTimeQuery` は以下に示すオブジェクトにより定義されています。

```js
{
  start: calcTime - 3000,
  end: calcTime
}
```

なお、条件を満たす DetectionData が 1 件も見つからなければ以後の処理は全て無視します。

取得した DetectionData は `detectorNumber` ごとにグループ分けします。グループ分けには [underscore.js](https://underscorejs.org/) の [`groupBy`](https://underscorejs.org/#groupBy) メソッドを利用しています。

### 3. Detector 毎に RSSI の平均を計算

Detector 毎にグループ分けした各 DetectionData の RSSI を平均します。
平均の処理は繰り返しにより全ての RSSI を合計した後、合計値を配列のサイズで除算することで導出します。
平均を導出した後は変数 `fixedDetectionData` にデータをまとめます。データの形式を以下に示します。

```js
let fixedDetectionData = {
  detectorNumber: detectorNum, // 受信機の番号
  RSSI: aveRSSI, // RSSIの平均値
  TxPower: dataGroupByDetectorNum[detectorNum][0].TxPower, // TxPower
  numOfDataForAve: sortedDetectorData.length // 計算に使用したDetectionDataの数
};
```

平均の前に `RSSI` でソートを行っていますが、これは中央値によるフィルタリング操作の名残です。  
現在(2020/2)は運用時に中央値フィルタが有効になるほどのデータ量が取得できなかったため、中央値フィルタはオミットしています。
中央値フィルタの内容は論文を参照してください。

データ作成後、Detector 毎の `fixDetectionData` を 配列 (`fixedDetectionDatas`) に登録します。

### 4. 位置推定と DB への登録

`fixedDetectionDatas`が完成したら、`beaconID` とともに `positionCalc` メソッドに渡します。
`positionCalc` メソッドから計算結果が返ってきたら [LocationRepository](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location#locationrepositoryjs)の [`addLocation`](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location#addlocation) メソッドにより DB に計算結果を登録します。

## `positionCalc` の処理の流れ

`positionCalc`の処理の流れは以下のようになっています。

### 1. 返すデータ構造の生成

まず、位置推定結果を格納するデータ構造の定義を行います。データ構造は以下のようになっています。

```js
let beaconAxis = {
  beaconID: beaconID, // 引数で渡されたビーコンID
  grid: { x: 0, y: 0 }, // 位置推定結果(0で初期化)
  weight: 0, // 重心計算に使う重み(返り値にするときは構造から除去)
  map: "", // 推定結果の属するmapID
  time: date.getTime() // 推定を実施した時刻(初期化時に登録)
};
```

### 2. 位置推定

引数として渡された `fixDetectionData` を利用して位置推定を実施します。
位置推定の実際の計算内容については論文を参照してください。  
繰り返し処理によりステップ 1 で作成したデータ構造内の変数に直接数値を代入しながら計算を行います。  
データ数を利用したデータの重み付けもこのタイミングで実施しています。

### 3. 1 つ前の推定結果と平均

[LocationRepository](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location#locationrepositoryjs) の [`getLocationByTime`](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location#getlocationbytime) を利用し 1 つ前の計算結果を取得します。
取得できた場合に計算結果と 1 つ前の計算結果を平均します。単純平均ではなく指数平滑法的に加重平均を行っています。  
現在は `(1つ前の推定結果 * 1.6 + 今回の推定結果 * 0.4) / 2` で計算していますが、この数値は何十回もの実験により経験的に定められた数値です。

### 4. マップの特定

以上の処理を経た推定結果が該当するマップを `estimationMap` メソッドにより検索します。検索は以下の 3 ステップで行います。

1. マップを全て取得
2. マップ構造の持つ Grid 以内に推定結果の Grid が収まるか確認
3. 収まるマップが存在すればそのマップの mapID を返す

収まるマップが見つからなかった場合、`fixDetectionData` 内のデータのうち最もビーコンとの距離が近い Detector の属する mapID を代わりに登録します。

# PositionTrackingHandlers.js and PositionTrackingRouter.js

`PositionTracking.js` の位置推定処理を API に登録し、ハンドリングします。
`PositionTrackingHandlers.js` では以下の 2 つのメソッドが定義されています。

### `startPositionTracking`

位置推定を開始するメソッドです。メソッド内で `setInterval` により一定間隔で位置推定処理をタイマー割り込みにより実行します。
タイマー割り込みでは [Alert](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Alert) の処理の実行も同時に行います。

### `endPositionTracking`

位置推定を終了するメソッドです。`startPositionTracking` 実行時にタイマー ID をグローバル変数に控えておき、控えたタイマー ID を引数に渡し `clearInterval` を実行することでタイマー割り込みを停止させます。

登録している API と対応するメソッドは以下のとおりです。

| API                       | Method                  |
| :------------------------ | :---------------------- |
| `GET /api/tracking/start` | `startPositionTracking` |
| `GET /api/tracking/stop`  | `endPositionTracking`   |
