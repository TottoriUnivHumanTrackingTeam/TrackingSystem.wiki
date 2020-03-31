Scheduleは施設で決められてる入所者のスケジュールの情報を定義・ハンドリングするサブシステムです。
このサブシステムは以下の 4 つのコードファイルで構成されています。

- Schedule.js
- ScheduleRepository.js
- Handler.js
- Router.js

# Schedule.js

Schedule のデータ構造を定義するクラスです。  
Schedule の構造は以下の変数で構成されています。

- scheduleID ... スケジュールのID
- name ... スケジュールの名称
- openingTime ... スケジュールの開始時間
- closingTime ... スケジュールの終了時間
- room ... 入所者がスケジュールを行う部屋
- trackerList ... そのスケジュールを行う入所者のリスト

openingTimeとclosingTimeはDate型でDBに保存して、呼び出すときにHH:MMに変換します。

# ScheduleRepository.js

ScheduleRepository は Schedule の生成と永続化、検索などを担うオブジェクトです。
Schedule の生成や削除、DB への Map の登録や更新、DB の検索などを行います。

## addSchedule

引数として `name` 、`openingTime`、 `closingTime`、 `room` をオブジェクトとしてまとめて受け取り Schedule を生成、DB へ登録を行います。  
戻り値として DB へのクエリ実行結果を返します。

## removeSchedule

引数として `scheduleID` を受け取り、該当する schedule を DB から削除します。  
戻り値として DB へのクエリ実行結果を返します。 

## getschedule

引数として `scheduleID` を受け取り該当する schedule を DB で検索し、戻り値として該当する schedule のデータを返します。  

## updateTrackerList

引数として `scheduleID` 、`trackerIDList`を受け取り、trackerIDListにscheduleIDを追加してそのListを返します。

# Router.js と Handler.js

`ScheduleRepository.js` の各メソッドを API に登録し、ハンドリングします。  
登録している API と対応するメソッドは以下のとおりです。

| API                           | Method                    |
| :---------------------------- | :------------------------ |
| `GET /api/schedule`            | `getSchedule`           |
| `POST /api/schedule`           | `addSchedule`              |
| `GET /api/schedule/:id`        | `selectSchedule`       |
| `PUT /api/schedule/:id`        | `putSchedule`       |
| `DELETE /api/schedule/:id`     | `deleteSchedule`           |