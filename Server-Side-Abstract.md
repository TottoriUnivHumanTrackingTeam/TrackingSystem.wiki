サーバーサイドは DDD(Domain Driven Design) に基づいてシステムを構成しています。
サーバーサイドが行うのは DB との連携、位置推定、そして [クライアント](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Client-Side-Abstract) と [RESTful API](https://www.setouchino.cloud/blogs/81) の提供です。  
DDD に関しては Wiki 内では細かく説明しませんが、理解しておくとこのシステムのアーキテクチャを理解しやすいです。DDD については以下の記事や書籍を参考にしてください。

- [新卒にも伝わるドメイン駆動設計のアーキテクチャ説明[DDD]](https://little-hands.hatenablog.com/entry/2018/12/10/ddd-architecture)
- [エリック・エヴァンスのドメイン駆動設計](https://www.amazon.co.jp/dp/B00GRKD6XU)

## サーバーサイドの構成

サーバーサイドは以下のサブシステム群によって構成されています。

### データサブシステム群

データサブシステム群は位置推定や各種機能の実現に利用するデータ構造を定義するサブシステム群です。  
データ構造、Repository、API の定義、API のルーティングの 4 つで構成されています。  
DDD のタームで表現するならば、

- データ構造 → Domain 層
- Repository → Infrastructure 層
- API の定義 → Application 層
- API のルーティング → Presentation 層

という対応付けになります。各サブシステムが表現するものは以下のとおりです。

- [Tracker](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker) ... 追跡対象者、つまり入所者の個人情報
- [Detector](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Detector) ... 受信機の位置や識別番号
- [DetectionData](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/DetectionData) ... 受信機の検知したビーコンのデータ
- [Map](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Map) and [Meta](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Meta) ... システムの検知範囲の地図
- [Location](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location) ... 推定した所在履歴
- [FixMapLocation](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/FixMapLocation) ... 補正した所在履歴
- [Schedule](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Schedule) ... 入所者のスケジュール

### 機能サブシステム群

機能サブシステム群はデータサブシステム群が表現するデータ構造を利用して位置推定などのシステムの各機能を実行するサブシステム群です。DDD のタームで表現すれば Service に該当します。  
各サブシステムが実現する機能は以下のとおりです。

- [Service](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Service) ... 位置推定
- [Alert](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Alert) ... 侵入や無断外出アラート
- [DBmigrations](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/DBmigrations) ... DB の初期化

## サーバーサイドに利用しているライブラリ

サーバーサイドの実装には、以下のライブラリを利用しています。詳細は `TrackingSystem/package.json` に記載されていますので、ここでは代表的なものについて触れます。修論の方にもある程度記述されているので、そちらも参考にしてください。

### [Node.js](https://nodejs.org/ja/)

Node.JS はサーバーサイドのシステムを JavaScript で記述できるようにするための JavaScript 環境です。イベント駆動であることなどが特徴です。

### [mongoDB](https://www.mongodb.com/)

mongoDB はシステムのデータの永続化に使用しています。システムでは基本的にデータサブシステムのデータ構造を永続化する場合に mongoDB のエンティティへ変換して保存し、再利用の際には mongoDB のエンティティからデータサブシステムのデータ構造へ変換してから利用するスタイルを取っています。  
ドキュメント式であることが大きな特徴で、水平スケーリングに強いです。

### [Express](https://expressjs.com/ja/)

Express は Node.js 用の Web フレームワークです。
システムでは API の動作やルーティングなどに利用しています。

### [Mongo-Express](https://github.com/mongo-express/mongo-express)

mongoDB の管理画面を Express 上に構築するアプリケーションです。システムが利用している mongoDB の管理用に導入しています。
