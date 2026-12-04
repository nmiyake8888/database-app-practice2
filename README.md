# database-app-practice

## 概要
COACHTECH 教材 Tutorial 9-3「データベース操作ハンズオン演習」で作成した成果物です。 Laravelを使用して商品管理システムのデータベースを構築し、商品名・価格・在庫数・カテゴリを一覧表示する機能を実装しました。

## 使用技術
- PHP 8.5.13
- Laravel 10.0
- MySQL
- Laravel Sail
- Docker
- Blade
- phpMyAdmin
- マイグレーション、シーダー、クエリビルダ

## 学んだこと
- マイグレーションを使用して、テーブルやカラムの構成を定義し、データベースを構築する方法
- シーダーを使用して、テストデータをまとめてデータベースに登録する方法
- クエリビルダを使用してデータを取得し、コントローラーからBladeに渡して画面に表示するまでの流れ

## 動作確認
- Dockerを起動する。
- プロジェクトのルートディレクトリで以下のコマンドを実行する。
```bash
./vendor/bin/sail up -d
```
- マイグレーションとシーダーを実行する。
```bash
./vendor/bin/sail artisan migrate
./vendor/bin/sail artisan db:seed --class=ProductSeeder
```
- ブラウザで以下のURLにアクセスする。
```text
http://localhost/products
```
- 商品一覧ページに5件の商品が表示されることを確認する。
- 確認後、Dockerコンテナを停止する。
```bash
./vendor/bin/sail down
```

## ミスした部分・分からなかった部分
- 各カラムの文字数制限などの書き方
- Seederの記載方法・使い方
- その他誤字脱字

## メモ
- DatabaseSeeder.phpにシーダークラスの呼び出しを書いておくと、シーダーの指定をしなくても実行できるようになる
```bash
public function run(): void
{
    $this->call([
        ProductSeeder::class,
    ]);
}
```