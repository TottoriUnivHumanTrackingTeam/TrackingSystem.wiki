[Map](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Map) と Meta は施設の地図を定義・ハンドリングするサブシステムです。  
Meta は施設区画を表現し、Map は施設の部屋を表現しており、Meta は Map を包含しています。なぜこのような実装になったかは筆者(牧田)の修論か、実装を担当した佃の卒論を参照してください。  
Meta サブシステムはそれぞれ以下のコードファイルで構成されています。

- Meta.js
- MetaRepository.js
- Handler.js
- Router.js

# Meta.js

# MetaRepository.js

MetaRepository は Meta の生成と永続化、検索などを担うオブジェクトです。
Meta の生成や削除、DB への Meta の登録や更新、DB の検索などを行います。

## addMeta

## removeMeta

## getMeta

## getAllMeta

## updateMeta

# Router.js と Handler.js

`DetectorRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。

| API                | Method          |
| :----------------- | :-------------- |
| `GET /api/tracker` | `getAllTracker` |
