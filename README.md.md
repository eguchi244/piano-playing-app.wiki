# Laravel9テンプレート

## 概要
Laravel9をDockerで導入したテンプレートです。   

## 目的＆内容
下記のシステム構成でのテンプレートに使用することを目的にしています。  
この README は Github からローカル環境に構築するための手順です。

## システム構成
【システム構成】
* フレームワーク ： Laravel Framework 9.x.x
* フロントエンドビルドツール ： LaravelVite
* データベース ： MYSQL 5.7.36
* DB管理ツール ： phpMyAdmin latest
* PHP ： PHP 8.0.x
* Nginx ： Nginx latest
* Node.js ： node 14.18-alpine

【ディレクトリ構成】
```
laravel9-build-template（ルートディレクトリ）
├── docker-compose.yml
├── docker 
│   ├── php 
│   │   ├── Dockerfile 
│   │   └── php.ini 
│   └── nginx 
│       └── default.conf 
├── phpMyAdmin
└── src 
    └──  Laravel9TestProject（Laravelのプロジェクトディレクトリ）
```


## 環境構築
任意の作業フォルダ内で下記を実施してください。

1. GitHubよりプロジェクトをダウンロードする
```
$ git clone https://github.com/eguchi244/piano-playing-app.git
$ cd piano-playing-app
```
2. TXT

## 動作確認
1. ブラウザでLaravelのデフォルトページの表示を確認する  
ブラウザに [http://localhost/](http://localhost/) でアクセスして表示されればOKです。
2. phpMyAdmin（DB管理ツール）の表示を確認する  
ブラウザに [http://localhost:8080](http://localhost:8080) でアクセスして表示されればOKです。

以上です。