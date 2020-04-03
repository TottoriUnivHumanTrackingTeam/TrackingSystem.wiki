Alart にはアラート機能を実現するサブシステムが定義されています。Alart のサブシステムは以下の 4 つのコードファイルで構成されています。

- Alart.js
- KeepOut.js
- Lost.js
- Schedule.js

# Alart.js

アラート全体のハンドリングとメール通知の発信を行うクラスです。  
アラート処理を行う `check` メソッドと 通知メールの送信を行う `sendMail` メソッドで構成されています。
`KeepOut.js`、`Lost.js`、`Schadule.js` の各アラートクラスは以下のように定義された interface を持ちます。  
(実際には javaScript は interface をサポートしていないので、コードを書く人が気をつけるようにするだけです)  
今後アラートクラスを追加する場合も以下の interface を満たすよう設計してください。

```ts
// この interface は TypeScript で表現しています
interface Checker {
  check(): string | null;
}
```

## `check` メソッド

アラート処理を行うメソッドです。アラート処理の流れは以下のとおりです。

### 1. 全 Tracker の情報を取得

[TrackerRepository](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker#trackerrepositoryjs) の [`getAllTracker`](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker#getalltracker) により全 Tracker の情報と最新の位置推定結果を取得します。  
この後の処理は各 Tracker 毎に繰り返して行います。

### 2. アラートの確認

後述する `KeepOut.js`、`Lost.js`、`Schadule.js` にて実装されている各アラートクラスの `check` メソッドに Tracker の情報を渡し、各アラートの確認を行います。
`check` メソッドはアラート条件を満たしている場合はそのアラートに対応するメッセージを、満たしていなければ `Null` を返します。以下のように、各アラートの返り値を変数にそれぞれ格納します。

```js
const lostResult = await Lost.check(tracker);
const keepOutResult = await KeepOut.check(tracker);
const scheduleResult = await Schedule.check(tracker);
```

### 3. メール通知の発信

いずれかのアラート条件を満たしていた場合、メールの本文を各アラートの返り値を組み合わせて作成し、`sendMail` メソッドにより登録されているメールアドレスへ通知します。
メールによる通知処理とともに、[TrackerRepository](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker#trackerrepositoryjs) の [`updateTracker`](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/wiki/Tracker#updatetracker) により Tracker のアラートステータスを更新します。

## `sendMail` メソッド

メールの送信を行うメソッドです。処理の流れは以下のとおりです。

1. メール送信を短期間に繰り返さないように、`tracker.mailTimeStamp` を確認し、10 分以上メール送信が行われていないかどうかを確認します。もし行われている場合はここで処理を打ち切ります。

2. `tracker.notifyAddressList` からその Tracker に登録されているメール通知先リストを取得し、各アドレスへメールの発信処理を行います。メールの発信処理は [nodeMailer](https://nodemailer.com/about/) を利用しています。

3. メール発信が完了した後、`tracker.mailTimeStamp` の時刻をメール発信完了時刻に更新します。

# KeepOut.js

立入禁止区域に Tracker が侵入した場合に反応するアラートクラスです。

以下のように`KeepOutMapList.json`に、立ち入り禁止設定したい区域がmetaのときは`MetaName`と立ち入り禁止にするユーザの`TrackerID`,
mapのときは`MapName`とユーザの`TrackerID`、Metaの中のMapを立ち入り禁止区域に設定したいときは`MetaName`,`MapName`,`TrackerID`を記述して設定します。

```KeepOutMapList.json
{
  "map": [
    {
      "meta": "学生居室(大)",
      "IDList": ["118374e91a-ec4f-4090-a7f7-dff43a40cc54"]
    },
    {
      "name": "3810",
      "IDList": ["1h89g3t54h-gj5k-8237-h3b3-asgb43hfdh5x"]
    },
    {
      "meta": "学生居室(大)",
      "name": "3810",
      "IDList": ["11837feae-g4y4-4765-g337-dgrw6jgfdh4g"]
    }
  ]
}
```

処理の流れは以下のとおりです。


1.`KeepOutMapList.json`の`map`配列のもつオブジェクトをfor文で1つずつ見ていきます。オブジェクトが「metaとtrackerIDのみをもつとき」、「mapとtrackerIDのみをもつとき」、「metaとmapとtrackerIDをもつとき」の3つで場合分けをします。


2-1.「metaとtrackerIDのみをもつとき」は`check`で受け取った`tracker`の位置情報が立ち入り禁止区域に設定したmetaと一致し、かつその`tracker`の`trackerID`がオブジェクトのもつ`trackerID`と一致したときに`tracker.alert.keepOut`を`true`にします。条件に一致しなかった場合は`false`にします。

2-2.「mapとtrackerIDのみをもつとき」は`check`で受け取った`tracker`の位置情報が立ち入り禁止区域に設定したmapと一致し、かつその`tracker`の`trackerID`がオブジェクトのもつ`trackerID`と一致したときに`tracker.alert.keepOut`を`true`にします。条件に一致しなかった場合は`false`にします。


2-3.「metaとmapとtrackerIDをもつとき」は`check`で受け取った`tracker`の位置情報が立ち入り禁止区域に設定したmetaとmap両方と一致し、かつその`tracker`の`trackerID`がオブジェクトのもつ`trackerID`と一致したときに`tracker.alert.keepOut`を`true`にします。条件に一致しなかった場合は`false`にします。

# Lost.js

Tracker を見失った(一定時間以上位置情報が更新されなかった)場合に反応するアラートクラスです。

# Schedule.js

Tracker が予定されている行動を取らなかった場合に反応するアラートクラスです。  

処理の流れは以下のとおりです。

1.システムに登録されている`schedules`をfor文で1つずつ見ていきます。`check`で受け取った`tracker`の`trackerID`が`schedule`の`trackerList`に含まれているとき、2に進みます。もし含まれていない場合は次の`schedule`にいきます。

2.現在時刻と`schedule`の`openingTime`と`closingTime`を比較します。現在時刻が`schedule`の時間内であり、かつ`tracker`の位置情報が`tracker.room`と一致していないとき、`tracker.alert.schedule`を`true`にします。条件に一致しなかった場合は`false`にします。

