## 目次

- [アプリケーション構成](#アプリケーション構成)
- [セキュリティ](#セキュリティ)
- [ブランチ運用ルール](#ブランチ運用ルール)
- [デプロイ](#デプロイ)
- [開発の進め方](#開発の進め方) 
- [環境について](https://github.com/StudyGroup202010/portal/wiki/環境について)
- [環境構築手順](https://github.com/StudyGroup202010/portal/wiki/環境について#環境構築手順)
- [ＩＤＥの補足](https://github.com/StudyGroup202010/portal/wiki/環境について#IDEの補足)  
- [ＲＤＢの補足](https://github.com/StudyGroup202010/portal/wiki/環境について#RDBの補足)  
- [開発規約](#開発規約) 
- [ＳＱＬスタイルガイド](#SQLスタイルガイド) 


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


## 開発規約

### Overview  
チームでシステムを開発する上で、みんなの共通認識としたい規約や基準など。  
開発標準を定めておくことで、システム全体での統一感を生み出し、開発しやすさ、保守のしやすさを実現してくれます。 

### 目次
-------
#### [・アプリケーションのレイヤーについて](#アプリケーションのレイヤーについて-1)
#### [・例外について](#例外について-1)
#### [・ログについて](#ログについて-1)
#### [・アプリケーション内定数について](#アプリケーション内定数について-1)
#### [・データベースについて](#データベースについて-1)
#### [・コミットについて](#コミットについて-1)

### アプリケーションのレイヤーについて
-------
* view　⇒　controller　⇒　service　⇒（logic）⇒　repository　⇒　DB  
  * この矢印の流れを守ってください。例えば、logicからservice、controllerからrepositoryを呼ばないなど。  
  * commonから個別機能を呼ばない。zから他のアプリを呼ばない。  

### 例外について
-------
* 例外はGlobalControllAdviceにて全体で例外を拾うようにしています。(com\portal\z\common\controller)  
  なので、原則として個々のクラス内で例外を拾う処理は記述しなくても大丈夫です。  
  業務的に必要がある場合のみ、記述してください。  
  
### ログについて
-------
* ログはAspectにて、メソッドの開始と終了時に統一して出力するようにしています。(com\portal\z\common\aspect)   
* 必要に応じてSlf4jを使ってログを出力してください。  

### アプリケーション内定数について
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
  
### データベースについて
-------
* ＳＱＬを実装するときは、できるだけ[ＳＱＬスタイルガイド](#SQLスタイルガイド)に従ってください。  

### コミットについて
-------
コミットするときには、以下の点に注意しましょう。  
[git commit するまえに考えるべき10のこと](https://hiroki.jp/2012/09/05/5523/)  


## SQLスタイルガイド
======================

### Overview  
本スタイルガイドはＳＱＬ開発者向けのスタイルガイドです。


### Table of contents
#### [・命名規約](#命名規約-1)
#### [・フォーマット規約](#フォーマット規約-1)  
#### [　　ＳＥＬＥＣＴ](#SELECT)  
#### [　　ＩＮＳＥＲＴ](#INSERT)  
#### [　　ＵＰＤＡＴＥ](#UPDATE)  
#### [　　ＤＥＬＥＴＥ](#DELETE)  
#### [　　ＣＲＥＡＴＥ](#CREATE)  

### 命名規約
・名前には英字、数字、アンダースコアのみを使用する。  
　　理由：ＳＱＬ標準に準拠。  
・名前は半角英字で始めなければならない。数字で始めてはいけない。  
　　理由：ＳＱＬ標準に準拠。  
・名前はアンダースコアでは終わらない。  
　　理由：見づらいため。  
　　　例：COLUMN1_　　←←←アンダースコア付けています。  
・複数の連続したアンダースコアの使用を避ける。  
　　理由：読取るのが難しくなるため。  
　　　例：COLUMN__01　←←←アンダースコア２つ付けています。   
・名前にスペースを含めるのが自然な場合は、アンダースコアを使用する。（スネークケースとも呼ばれます）  
　　　例：first nameはfirst_name  
・テーブルはテーブル種類＋連番_名称  
　　　例：M001_HINMOKU  
　　　　　テーブル種類：Ｍ（マスタ）、Ｔ（トランザクション）、Ｗ（ワーク）、Ｓ（システム）、Ｖ（ビュー）  
・インデックスはidx_テーブル名_連番  
　　　例：idx_TABLE01_01  
　　　　：ux_TABLE01_01  ・・・　ユニークインデックス  


### フォーマット規約
・タブを使わず、スペースを使う。  
・インデントは2スペース（4スペースでも良い）  
・予約語も含めて原則小文字で書く。  
　　理由：大文字か小文字かで迷ったりレビューで指摘するのがムダに思えるためです。  
・項目名を並べるときは、カンマを先頭にする。  
　　理由：カンマを項目の後にすると、仮に項目を１行追加するとき、１行変更して１行追加となってしまうため。  
・文末のセミコロンは改行して書く。  
　　理由：カンマと同じ理由。  
・コメントは--（ハイフンハイフン）で書く。/* （スラッシュアスタリスク）は使わない。  
　　理由：grep検索したときにコメント行かどうかがすぐわかるため。  
・フラグ項目はflgをつけて、boolean型とし、"False","True"のみとする。   
　　　例：有効フラグ（enabled_flg）  
　　　　　"False"　・・・　有効でない  
　　　　　"True"　 ・・・　有効  
・区分項目は複数の意味を持たせるときに使う。固定長文字列のみ  
　　　例：品目区分＝"01(製品)","02(部品)","03(材料)"  
・演算子にはカッコ（　）をつける。  
　　　理由：演算順序の勘違いを防ぐため。  
　　　　　　Ｘ：A OR B AND C  
　　　　　　〇：A OR ( B AND C )  

#### SELECT
・SELECTは全体がごく短い場合は１行で書いても良い。  
　　　例：select A from B where A='1'  
・全列ワイルドカード * （アスタリスク）の使用はせず、カラム名を明記する。  
・別名を定義するときはASをつける。  
　　　例：COLUMN1 AS 列名  
・FROMには複数のテーブル名を並べない。JOINを使う。  
　　悪い例：from TABLE01,TABLE02  
　　良い例：from TABLE01  
　　　　　　inner join TABLE02  
・INNER JOINを先に記述し、その後にLEFT JOINを記述する。RIGHT JOINは使わない。  
　　理由：機能的な意味は無く、制限が強いものから順番に書いた方がわかり易いと思うため。  
・EXISTS句は１を使う。  
　　　例：exists (select 1 from TABLE04 ・・・  
・ORDER BY句、GROUP BY句は数字ではなくカラム名を使う  
　　悪い例：order by 1 , 2  
　　良い例：order by COLUMN1,COLUMN2  

    【サンプル】
    select
       COLUMN1
      ,COLUMN2
      ,COLUMN3
      ,sum(COLUMN4) as SUM_D
    from
      TABLE01 as TB1
      inner join TABLE02 as TB2
        on  TB1.COLUMN1 = TB2.COLUMN1
        and TB1.COLUMN2 = TB2.COLUMN2
        and '1'         = TB2.COLUMN3
      left join TABLE03 as TB3
        on  TB1.COLUMN1 = TB3.COLUMN1
        and TB1.COLUMN2 = TB3.COLUMN2
    where
          TB1.COLUMN4 = 'A'
      and TB1.COLUMN5 = 'B'
      and exists (select 1
                  from 
                    TABLE04 as TB4
                  where
                        TB1.COLUMN1 = TB4.COLUMN1
                    and '1'         = TB4.COLUMN2
                  )
    group by
       COLUMN1
      ,COLUMN2 
      ,COLUMN3
    order by
       COLUMN1
      ,COLUMN2
      ,COLUMN3
    ;


#### INSERT
    【サンプル】
    insert into
      TABLE01 (
       COLUMN1
      ,COLUMN2
      ,COLUMN3
      )
    values (
       VALUE1
      ,VALUE2
      ,VALUE3
      )
    ;


#### UPDATE
    【サンプル】
    update
      TABLE01 AS TB1
    set
       TB1.COLUMN3 = 100
      ,TB1.COLUMN4 = 100
    where
          TB1.COLUMN1 = 10
      and TB1.COLUMN2 = 20
    ;


#### DELETE
    【サンプル】
    delete
    from
      TABLE01 AS TB1
    where
          TB1.COLUMN1 = 1
      and TB1.COLUMN2 = 2
    ;


#### CREATE
・できるだけベンダー固有のデータ型は使用しないようにする。  
　　理由：これからシステムの保守をする人が、必ずしもそのＤＢに詳しいとは限らないため。    
・数値型はNUMERICとDECIMAL型が望ましい。  
　　理由：浮動小数点は誤差に気をつける必要があるため。  
