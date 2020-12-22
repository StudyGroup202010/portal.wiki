## 目次

- [アプリケーション構成](#アプリケーション構成)
- [セキュリティ](#セキュリティ)
- [ブランチ運用ルール](#ブランチ運用ルール)
- [デプロイ](#デプロイ)
- [開発の進め方](#開発の進め方) 
- [環境](#環境)
- [環境構築手順](#環境構築手順)
- [ＩＤＥの補足](#IDEの補足)  
- [ＲＤＢの補足](#RDBの補足)  
- [開発規約](#開発規約) 


## アプリケーション構成
com   
 └ portal  
　　├ z  ・・・　全体の共通機能  
　　│　├ common  ・・・zの共通機能  
　　│　│　├ aspect  
　　│　│　├ config  
　　│　│　├ controller  
　　│　│　└ domain  
　　│　│　　├ util  ・・・共通処理（文字列分割や日付加算など、ＤＢアクセスなし）  
　　│　│　　├ model  
　　│　│　　├ service  
　　│　│　　├ logic  ・・・ serviceで使う共通処理（ＤＢアクセスあり）  
　　│　│　　└ repository  
　　│　└ 〇〇〇  ・・・zの個別機能（〇〇画面など）  
　　│　　　├ controller  
　　│　　　└ domain  
　　│　　　　　├ model  
　　│　　　　　├ service  
　　│　　　　　├ logic  
　　│　　　　　└ repository  
　　│  
　　├ a  ・・・アプリケーションＡ  
　　│　├ common  ・・・Ａの共通機能  
　　│　│　├ config  
　　│　│　├ controller  
　　│　│　└ domain  
　　│　└ 〇〇〇  ・・・Ａの個別機能  
　　│　　├ controller  
　　│　　└ domain  
　　│  
　　└ b  ・・・アプリケーションＢ     
 

## セキュリティ  
* セキュリティ関連機能について以下の実装がされています。
  * ログインパスワード認証  
  * パスワードロック機能（指定回数間違えた場合、ログインできなくなります。）  
  * パスワード有効期限設定（指定有効期限を超えたら再設定を促します）  
  * 管理者によるアカウントの停止  

 
## ブランチ運用ルール  
ブランチ運用ルールはGitHubFlowにします。（https://engineer-life.dev/git-operation-rule/)  

（イメージ）   
　◆StudyGroup202010  
 　　└ portal  
　　　　├ masterブランチ  
　　　　├ TopicブランチＡ   
　　　　└ TopicブランチＢ 
    
　　:arrow_down:(Fork)　　:arrow_up:（PullRequest)  
     
　◆開発者アカウント  
 　　└ portal  
　　　　├ masterブランチ  
　　　　├ TopicブランチＡ   
　　　　└ TopicブランチＢ 
    
　　:arrow_down:(Clone)　　:arrow_up:（Push)  
    
　◆開発者ローカルＰＣ  
 　　└ portal  
　　　　└ TopicブランチＢ   


１．課題対応用に、管理者がStudyGroup202010にTopicブランチを切ります。（#34_202010など）  
２．開発者が、開発者ローカルＰＣにそれをCloneして実装します。  
３．テストまで済んだら開発者アカウントにPushし、StudyGroup202010にPullRequestを投げます。  
４．管理者のレビューが済んだら、管理者がmasterブランチにマージします。  


## デプロイ
Heroku（https://jp.heroku.com/home ）にデプロイします。    
　⇒参考（https://qiita.com/sho7650/items/ebd87c5dc2c4c7abb8f0　)  
　　※準備２以降が該当します。  
　　※Herokuに作成したアプリケーションにBuildpacks(java)を追加する必要があります。  

　デプロイ後のURL　⇒　https://portalemd.herokuapp.com/  
 

## 開発の進め方  
１．開発基盤の整理（共通部品やひな形など開発に必要なものを揃えます）:point_left:イマココ  
２．業務機能開発（業務で使う画面などを開発します）  


## 環境
* git (ギット)
  * Git for Windows (https://gitforwindows.org/)
  * TortoiseGit (トータスギット) (https://tortoisegit.org/) (Language Packsも必要です）
  * MAC用はこちら　⇒　github desktop(https://ferret-plus.com/8498?page=3 ) 
* JDK
  * Adopt Open JDK 11  (https://adoptopenjdk.net/) 
* RDB  
  * PostgreSQL 12.4 (https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
* IDE
  * Spring Tool Suite 4.4.6.2 (https://spring.io/tools) ※Spring Tools 4 for Eclipseがお勧めです。  
* FrameWork
  * Spring（https://spring.pleiades.io/ ）  
* RDBアクセス
  * JDBC、MyBatis (マイバティス) （https://mybatis.org/mybatis-3/ja/ ）  
* CSS
  * Bootstrap (ブートストラップ) （https://getbootstrap.jp/docs/4.2/getting-started/introduction/ ）  
* HTML テンプレートエンジン
  * Thymeleaf (タイムリーフ) （https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf_ja.html ）  
* Build
  * Maven (メイベン)
* データベース設計
  * X-TEAモデラー（ http://dbc.in.coocan.jp/xead.html )  
* その他
  * Lombok (ロンボック/ロンボク) (https://projectlombok.org/download)
  

## 環境構築手順
１．GitHubアカウントを作成し、自PCにgitツールをインストールします。  
　　⇒アカウント参考（https://note.com/snmal_jp/n/n3ef510a8181e )  
　　⇒ツール参考（https://qiita.com/SkyLaptor/items/6347f38c8c010f4d5bd2  )  
　　⇒Git for Windowsの注意事項（https://qiita.com/uggds/items/00a1974ec4f115616580 )  
　　※作業手順は公開鍵の登録まででOKです。  
２．JDKをインストールします。  
　　⇒参考（https://www.javadrive.jp/start/install/index6.html ）  
３．RDBをインストールします。  
　　⇒参考（https://eng-entrance.com/postgresql-download-install ）  
  　　※パスワードは自由に決めてください。実装は環境変数から取得する方式としています。  
　　⇒pgAdminを日本語化します（https://qiita.com/sanapuuu/items/4e43f6ed0cf0a597efb5 )  
４．IDEをインストールします。  
　　⇒参考（https://techfun.cc/spring/windows-spring-install.html  )  
  　　日本語化（https://nobuzii.hatenablog.com/entry/2020/03/17/002607 )  
５．Lombokをインストールします。  
　　⇒参考（ https://qiita.com/r_saiki/items/82231ded1450f5ed5671 )  
６．自GitHubアカウントにStudyGroup202010アカウントのportalリポジトリをforkしてください。  
　　⇒参考（https://denno-sekai.com/github-fork/ ）  
７．自PCに作業用フォルダを作り、自GitHubアカウントにforkしたリポジトリのmasterブランチを、クローン（複製）してください。  
　　⇒参考（https://bit.ly/37Js1qf ）  
８．自PCにクローンしたmasterブランチのenvironmentフォルダにあるSQLを使って、RDBにDBとTableを作成してください。  
　　⇒データベースの作成（https://dev.to/programmingmonky/postgresqlsql-3dja )  
　　⇒テーブルの作成はクエリツールでSQLを実行して作ってください。  
　　※テストデータも追加してください。  
９．IDEにアプリケーションをインポートしてビルドし実行してみてください。ブラウザから「http://localhost:8080/login」 が起動できます。  
　　起動できたら「administrator」でログインしてみてください。  
　　⇒インポート参考（https://bit.ly/3iTNHSk ）  
　　⇒ビルドと実行の参考（https://www.tuyano.com/index3?id=7576003&page=3 )  
　　※インポートするときの「ルートディレクトリ」は、クローンした「portal」フォルダを指定してください。  
　　※ログインユーザ「administrator」の初期パスワードは「admin」です。  
  

## IDEの補足
１．propertiesファイルで日本語を入力すると文字化けします。  
　　　⇒文字化け対策（https://dolphinpg.net/program/java-spring-propertiesmojibake/ ）  
２．ＤＢの接続情報は環境変数で登録しておきます。  
　　　⇒参考（https://qiita.com/mr-hisa-child/items/aee31e6a39265291c7d5 ）  
　　　　　　【注意】「Javaアプリケーション」ではなく「Spring Bootアプリケーション」に登録してください。  
　　　⇒「環境変数とは？」　（https://www.adminweb.jp/command/command/index4.html )  
　　例）  
　　　変数名　　　　　　　　　　　値  
　　　DATASOURCE_URL　　　　　　 jdbc:postgresql://localhost:5432/SAMPLE  
　　　DATASOURCE_USERNAME　　　postgres  
　　　DATASOURCE_PASSWORD　　　admin  
　　※データベース名は大文字と小文字に気を付けてください。  
　　※パスワードはＲＤＢをインストールした時に設定した値を登録してください。  
３．タブはスペース４文字で置きかえます。また、インデントもスペース４文字で揃えます。   
　　　⇒参考 （https://www.ipentec.com/document/software-eclipse-tab-width-and-tab-replace-to-space ）


## RDBの補足
１．ＲＤＢに関する実装は、environmentフォルダのスクリプトで行います。  
２．ＤＢの設定内容は「CREATEDATABASE.sql」に記載しています。 


## 開発規約

## Overview  
チームでシステムを開発する上で、みんなの共通認識としたい規約や基準など。  
開発標準を定めておくことで、システム全体での統一感を生み出し、開発しやすさ、保守のしやすさを実現してくれます。 

目次
-------
#### [・アプリケーションのレイヤーについて](#アプリケーションのレイヤーについて-1)
#### [・例外について](#例外について-1)
#### [・ログについて](#ログについて-1)
#### [・アプリケーション内定数について](#アプリケーション内定数について-1)
#### [・データベースについて](#データベースについて-1)
#### [・コミットについて](#コミットについて-1)

アプリケーションのレイヤーについて
-------
* view　⇒　controller　⇒　service　⇒（logic）⇒　repository　⇒　DB  
  * この矢印の流れを守ってください。例えば、logicからservice、controllerからrepositoryを呼ばないなど。  
  * commonから個別機能を呼ばない。zから他のアプリを呼ばない。  

例外について
-------
* 例外はGlobalControllAdviceにて全体で例外を拾うようにしています。(com\portal\z\common\controller)  
  なので、原則として個々のクラス内で例外を拾う処理は記述しなくても大丈夫です。  
  業務的に必要がある場合のみ、記述してください。  
  
ログについて
-------
* ログはAspectにて、メソッドの開始と終了時に統一して出力するようにしています。(com\portal\z\common\aspect)   
* 必要に応じてSlf4jを使ってログを出力してください。  

アプリケーション内定数について
-------
* ログイン失敗回数の最大値など、アプリケーションで使う定数については、  
  「環境マスタ」でデータとして持つようにしています。  
  定数を使いたいときは、できるだけコード内に直書きせず、環境マスタの使用を検討してください。  
* 指定した環境ＩＤに対する環境値が数字の時は、selectIntOneを使うようにしてください。

```
例）環境ＩＤ「PASS_UPDATE_NXT」が数字しかとらない時
  Env env = envService.selectIntOne("PASS_UPDATE_NXT");
  if (env != null ) {
    PASS_UPDATE_NXT = Integer.parseInt(env.getEnv_txt());
  }
  ⇒仮にselectOneを使うとしたら、環境値の値が数字かどうか確認する必要があるので、その部分を共通化した形となります。
```
  
データベースについて
-------
* ＳＱＬを実装するときは、できるだけ[ＳＱＬスタイルガイド](https://github.com/StudyGroup202010/portal/blob/main/スタイルガイド（ＳＱＬ）.md)に従ってください。  

コミットについて
-------
コミットするときには、以下の点に注意しましょう。  
[git commit するまえに考えるべき10のこと](https://hiroki.jp/2012/09/05/5523/)  

