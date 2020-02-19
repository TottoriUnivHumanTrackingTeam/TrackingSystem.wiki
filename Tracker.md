Tracker は追跡対象者、つまり入所者の個人情報を定義・ハンドリングするサブシステムです。
このサブシステムは以下の 4 つのコードファイルで構成されています。

- Tracker.js
- TrackerRepository.js
- Handler.js
- Router.js

# Tracker.js

Tracker のデータ構造を定義するクラスです。  
Tracker の構造は個人情報を表す変数群とアラートの状況を表す変数群で構成されています。

## 個人情報の変数

- trackerName ... 追跡対象者の氏名
- trackerID ... 追跡対象者の ID
- beaconID ... 紐付いているビーコンの ID
- userStatus ... ユーザーの属性(入所者か、職員か)
- userImage ... ユーザーアイコン

trackerID と userImage はオブジェクト生成時にランダムかつユニークなものが自動生成されます。  
trackerID は [UUIDv4](https://www.npmjs.com/package/uuid)、userImage は [Identicon](https://qiita.com/pira/items/dd4057ef499154968f69) を [js 用ライブラリ](https://github.com/stewartlord/identicon.js/tree/master)によって生成して登録しています。

## アラート状況の変数

- alart ... アラートが発信されているかどうか　アラートの種類毎に `true/false` が入る
  - lost ... 見失いアラート
  - keepOut ... 立入禁止エリアに侵入アラート
  - schedule ... スケジュール無視アラート
- notifyAddressList ... アラートが発信された場合のメール通知先のリスト
- mailTimeStamp ... メールの送信を期間をあけて送信するようにするための最終送信時刻のログ

# TrackerRepository.js

TrackerRepository は Tracker の生成と永続化、検索などを担うオブジェクトです。
Tracker の生成や削除、DB への Tracker の登録や更新、DB の検索などを行います。

## addTracker

Tracker の追加と DB への登録を行うメソッドです。
引数として`trackerName`、`beaconID`、`userStatus`を受け取って Tracker を生成し、DB へ登録します。  
戻り値として DB へのクエリ実行結果を返します。

## removeTracker

Tracker の削除を行うメソッドです。
引数として削除したい Tracker の `beaconID` を受け取り、DB から Tracker を削除します。  
戻り値として DB へのクエリ実行結果を返します。

## getAllTracker

DB に登録されている全 Tracker 情報の取得を行うメソッドです。
Tracker の情報だけでなく、各 Tracker の最新の所在情報([Location](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location))を紐付けて返します。  
Option として、第 2 引数に取得したい所在履歴の期間をミリ秒で指定すると指定した期間の所在履歴を紐付けた Tracker 情報を返します。

## getTrackerByBeaconID

引数に `BeaconID` を指定することでその `BeaconID` を持つ Tracker を検索して返します。  
`getAllTracker` と同様に最新の所在履歴を紐付けて返します。第 2 引数に期間を渡すことで指定期間の所在履歴を紐付けるのも同様です。

## getTrackerByTrackerID

引数に `TrackerID` を指定することでその `TrackerID` を持つ Tracker を検索して返します。  
`getAllTracker` と同様に最新の所在履歴を紐付けて返します。第 2 引数に期間を渡すことで指定期間の所在履歴を紐付けるのも同様です。

## updateTracker

引数に `TrackerID` と更新したい項目のクエリを渡すことでその`TrackerID`をもつ Tracker の情報を更新します。  
戻り値として DB へのクエリ実行結果を返します。

# Router.js と Handler.js

`TrackerRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。

| API                           | Method                    |
| :---------------------------- | :------------------------ |
| `GET /api/tracker`            | `getAllTracker`           |
| `POST /api/tracker`           | `addTracker`              |
| `GET /api/tracker/:id`        | `searchTrackerByID`       |
| `PUT /api/tracker/:id`        | `updateTrackerByID`       |
| `DELETE /api/tracker/:id`     | `deleteTracker`           |
| `GET /api/tracker/beacon/:id` | `searchTrackerByBeaconID` |
