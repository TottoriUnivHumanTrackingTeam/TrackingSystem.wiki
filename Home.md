この Wiki では TrackingSystem のシステム構成や開発におけるコンテキストなどを解説します。  
本システムは javaScript により作成されています。利用している javaScript のバージョンは [ES2015(EcmaScript2015)](http://www.ecma-international.org/ecma-262/6.0/index.html) です。  
システムの開発目的や概要などは筆者(牧田)の修論を参照してください。

# 目次

## System Architecture

サーバーサイドとクライアントサイドのシステムアーキテクチャや各サブシステムのシステムにおける位置づけについて解説します。

### Server Side

#### Data Sub System Group

- [Abstract](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Server-Side-Abstract)
- [Tracker](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker)
- [Detector](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Detector)
- [DetectionData](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/DetectionData)
- [Map](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Map)
- [Meta](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Meta)
- [Location](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Location)
- [FixMapLocation](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/FixMapLocation)
- [Schedule](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Schedule)

#### Functional Sub System Group

- [Service](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Service)
- [Alert](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Alert)
- [DBmigrations](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/DBmigrations)

### Client Side

- [Abstract](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Client-Side-Abstract)

## Development

開発を行う上で必要となる運用周りについて解説します。

- [Operation](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Operation)
- [Coding Support Tools](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Coding-Support-Tools)
