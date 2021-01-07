## 目次

- [アプリケーション構成](#アプリケーション構成)
- [セキュリティ](#セキュリティ)
- [デプロイ](#デプロイ)
- [環境について](https://github.com/StudyGroup202010/portal/wiki/環境について)
  - [環境構築手順](https://github.com/StudyGroup202010/portal/wiki/環境について#環境構築手順)
  - [ＲＤＢの補足](https://github.com/StudyGroup202010/portal/wiki/環境について#RDBの補足) 
  - [ＩＤＥの補足](https://github.com/StudyGroup202010/portal/wiki/環境について#IDEの補足)  
- ルール／規約など
  - [開発の進め方](#開発の進め方) 
  - [ブランチ運用ルール](#ブランチ運用ルール) 
  - [開発規約](https://github.com/StudyGroup202010/portal/wiki/開発規約) 
  - [ＳＱＬスタイルガイド](https://github.com/StudyGroup202010/portal/wiki/ＳＱＬスタイルガイド) 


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


## デプロイ
Heroku（https://jp.heroku.com/home ）にデプロイします。    
　⇒参考（https://qiita.com/sho7650/items/ebd87c5dc2c4c7abb8f0　)  
　　※準備２以降が該当します。  
　　※Herokuに作成したアプリケーションにBuildpacks(java)を追加する必要があります。  

　デプロイ後のURL　⇒　https://portalemd.herokuapp.com/  
 

## 開発の進め方  
１．開発基盤の整理（共通部品やひな形など開発に必要なものを揃えます）:point_left:イマココ  
２．業務機能開発（業務で使う画面などを開発します）  

 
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


