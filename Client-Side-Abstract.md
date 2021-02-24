クライアントは `webapp` ディレクトリ内で作成しています。
UI の作成には [React](https://ja.reactjs.org/)、装飾には [Material-UI](https://material-ui.com/) を使用しています。それぞれの使い方とかチュートリアルはインターネットにたくさん転がっています。  
扱いやすさはもちろん、そういったドキュメントの豊富さもこれらのフレームワークの採用理由です。  
また、CSS の代わりに[SCSS](https://dev.classmethod.jp/slide/scss-tutorial/)を使っています。

# Client の構成

クライアント全体は [create-react-app](https://github.com/facebook/create-react-app) により作成しています。  
コードの実態は主に `src` ディレクトリに入っています。 `src` の内訳は以下のとおりです。

## Whereabouts

位置情報の表示を行う UI が定義されています。入所者の所在をアニメーションで表示する UI を備えます。アニメーションには [p5.js](https://p5js.org/) を利用しています。

- RealTime ... リアルタイムに入所者の情報を表示する UI
- Playback ... 履歴機能を追加し、過去の入所者の情報を表示する UI
- ListUpTrackerByMap ... 時間帯とマップを指定することでその時間帯にそのマップにいた入所者をリストアップする UI
- CompareSchedule ... 入所者の過去の位置情報とスケジュール上の位置を比較する UI
- MovementTable ... 入所者の１日の行動履歴の確認とCSV形式でのダウンロードができる UI

## Graph

入所者の過去の位置情報の統計グラフを表示する UI です。グラフ表示には [react-chartjs-2](https://github.com/jerairrest/react-chartjs-2) 、ヒートマップ表示には [heatmap.js](https://www.patrick-wied.at/static/heatmapjs/) そして時系列ヒートマップの表示には [react-heatmap-grid](https://www.npmjs.com/package/react-heatmap-grid) を利用しています。

- Movement ... 入所者のある期間における所在履歴を折れ線グラフで表示する UI
- MovementHeatMap ... 入所者のある期間における所在履歴を時系列ヒートマップで表示する UI
- StayTimes ... 入所者のある期間における所在履歴を場所ごとの滞在時間の割合を棒グラフで表示する UI
- HeatMap ... 入所者のある期間における所在履歴を滞在場所の密度をヒートマップで表示する UI

## Setting

Detector や Map などのシステムの構成要素の情報を設定する UI です。

- Detector ... Detector の位置を GUI で設定する UI
- Meta ... Meta の範囲や位置を GUI で設定する UI
- Map ... Map の範囲や位置を GUI で設定する UI
- Schedule ... Schedule を設定する UI
- Tracker ... Tracker を設定する UI
