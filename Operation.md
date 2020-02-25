# 開発の流れ

開発の流れは [GitHub Flow](https://gist.github.com/Gab-km/3705015) に準じています。  
**開発に関わるメンバーは必ず GitHub Flow を熟読しておいてください。**  
これは強く念を押しておきますが、**開発チームで定められている開発フローを無視して開発を行う人間は、チームメンバーではありません。** たとえ開発しているものがアプリケーションに大きく寄与するものであったとしてもです。  
Flow に正しく従わずに GitHub 開発を行うと GitHub の強みを生かした開発ができないことはもちろん大失敗(例えば master ブランチを消し飛ばすとか)が発生する可能性がとても大きくなるからです。  
なのであなたが GitHub Flow に準じた開発を行うつもりがないのならば、あなたはチームメンバーではありません。早急に別の研究班に移ってください。

以下に Git Flow の理解に役立つ資料をいくつか列挙しておきます。

- [GitHub の機能を活用した GitHub Flow による開発の進め方](https://www.slideshare.net/takemikami/githubgithub-flow)
- [GitHub Flow 図解](https://qiita.com/tbpgr/items/4ff76ef35c4ff0ec8314)
- [GitHub を使った開発フロー(初心者用)](https://qiita.com/naogify/items/a5d1dccc89c5e96abed6)

PullRequest は必ず以下のことに気をつけて作成してください。

- PullRequest のタイトルは実装した機能がわかるものにする
- PullRequest を作成する前に master ブランチを rebase して元のソースを最新にしておく
- ローカルで動作確認をちゃんとしておく(rebase してから)
- PullRequest の本文に変更箇所と変更内容を列挙する
- UI の変更の場合、PullRequest の本文に変更前と変更後の画面のスクリーンショットを貼り付ける

PullRequest を開いた後は、必ず先輩にコードレビューをしてもらってください。

# ローカルの動作環境

動作環境の構築についてはこのレポジトリの [README.md](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/blob/master/README.md) を参照してください。

# サーバーでのシステム運用

## 1. サーバーに Git、Node.js をインストール

使用するサーバーに Git と Node.js をインストールします。
インストールの方法は OS により異なるため、それぞれ調べてインストールしてください。

## 2. サーバーに TrackingSystem のレポジトリをダウンロード

サーバーのルートディレクトリ内で `git clone` コマンドにより TrackingSystem のレポジトリをサーバーにインストールします。インストール時には git アカウントの登録を求められる事があるので、その場合は TottoriUnivHumanTrackingTeam に登録しているアカウントを設定してください。

## 3. .env ファイルを作成

ダウンロードした `TrackingSystem` のディレクトリに `.env`ファイル(設定ファイル)を追加します。 `.env` ファイルの内容は [README.md](https://github.com/TottoriUnivHumanTrackingTeam/TrackingSystem/blob/master/README.md)にも記載していますが以下のようにします。

```dotenv
# 実行するポート設定
PORT = 3000  #設定しなければデフォルトで3000番ポートで実行されます

# mongoDB設定
DB_NAME = tracking #利用するmongoDB名
DB_URL = mongodb://localhost:27017/ #利用するmongoDBのアドレス

# メール通知用設定
MAIL_HOST = smtp.gmail.com #利用するホスト
MAIL_USER = hogehoge@gmail.com #送信に利用するメールアドレス
MAIL_PASS = piyopiyo #送信に利用するアカウントのPW

# MongoExpress(DBViewer)の設定
MONGO_EXPRESS_AVAILABLE = 1 #Viewerを有効化するかどうか
ME_CONFIG_MONGODB_AUTH_DATABASE = tracking #Viewerが参照するDB名(システム本体の利用するDBと同一)
ME_CONFIG_BASICAUTH_USERNAME = tracking #Viewerにアクセスする際のユーザー名
ME_CONFIG_BASICAUTH_PASSWORD = fugafuga #Viewerにアクセスする際のPW
```

次に `TrackingSystem/webapp` に移動してクライアント用の `.env` ファイルを作成します。
ファイルの内容は以下に示すとおりです。

```dotenv
REACT_APP_API_URL=http://160.15.35.23 # クライアントがアクセスするシステムのアドレス
REACT_APP_API_MAP=../map.png # マップ表示に使用するマップ画像の設定
REACT_APP_API_MAP_WIDTH=1320 # マップの画像の幅(px)
REACT_APP_API_MAP_HEIGHT=768 # マップの画像の高さ(px)
```

## 3. TrackingSystem の依存ライブラリをインストール

ダウンロードした `TrackingSystem` のディレクトリの直下で `npm install` コマンドを実行し、システムの依存ライブラリをインストールします。わりと時間がかかるので辛抱強く待ってください。

## 4. Client(`webapp/`)の依存ライブラリをインストール

`TrackingSystem/webapp` に移動して `npm install` コマンドを実行し、Client の依存ライブラリをインストールします。
クライアント側とサーバー側のシステムは完全に独立しているため、こちらは別に依存ライブラリをインストールする必要があります。

## 5. Client のビルド

インストールが完了したら `webapp` 内で `npm run build` コマンドを実行してクライアントアプリをビルドします。  
ビルドが成功するとディレクトリ内に `build` というディレクトリが生成されます。このディレクトリ内に生成される `index.html` がサーバー側でルートに設定されているので、このステップを行わないとシステムを起動したときに UI が表示されないので注意してください。

## 6. システムを起動

以上のステップを完了したら、`TrackingSystem` ディレクトリに戻り、`node index.js` コマンドを実行してシステムを起動します。起動後に Web ブラウザで `http://[サーバーのアドレス]:3000/` にアクセスして UI が表示されれば起動成功です。  
`.env` ファイルの `PORT` を 80 に設定していた場合は`http://[サーバーのアドレス]/`で直接アクセスできます。ただし、この設定の場合はシステムの起動を管理者権限(`sudo`)で行う必要があります。
