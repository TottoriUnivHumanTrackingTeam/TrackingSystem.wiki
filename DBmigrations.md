DBmigration はその名の通り DB の初期設定を行うサブシステムです。  
[migrate-mongo](https://www.npmjs.com/package/migrate-mongo) を利用して実装しています。
使い方は公式ドキュメントの通りなので、利用する場合には参照してください。
DB の運用開始時のマイグレーション処理をまとめて記述しています。ただ `DBmigration`を使わずに `mongo-express` の UI で直接編集することも可能です。
