# eloquent-app-practice

## 概要
COACHTECH 教材 Tutorial 9-4「Eloquent ORM ハンズオン演習」で作成した成果物です。
Eloquentモデルを使って「ブログシステム」の投稿一覧機能を作成しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Eloquent ORM
- MySQL

## 学んだこと
- sail artisan make:model Post -mでPostモデルとマイグレーションを同時作成すること
- マイグレーションファイルのupメソッドを編集し、でテーブル構造を定義・実行すること
- モデルで$fillableや$castsを使い属性を指定すること
- コントローラーを作成し、Eloquent モデルを使ったCRUD操作（Model::all(), create(), update(), delete()）実装すること
- ルーティングを設定する際のリソースコントローラ（index/create/store/edit/update/destroy）の役割

## 動作確認
http://localhost/posts にアクセスし、以下４点を確認しました。
-  /postsにアクセスすると投稿一覧が表示される
- 「新規作成」から投稿を追加できる
- 「編集」から投稿を更新できる
- 「削除」で投稿が削除される
