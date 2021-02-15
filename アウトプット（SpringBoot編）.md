# SpringBootを使用することで得られた知識

### 自端末の環境構築
・ubuntuのイメージ作成を行い、USB経由でデスクトップPCにインストール  
・java開発環境としてintelliJ IDEAをインストール  
・ビルドツールとしてgradleをインストール  

### データベース関連
・SpringJDBCはSQLを直書きに対して、SpringJPAは基本CRUD文については自動生成
・データベースとしてmariadbをインストール  
　・すべての操作ができるようにユーザを新規作成  
　　```create user '[ユーザ名]'@'[ホスト名]' identified by '[パスワード]'```  
　・すべての権限付与  
　　```grant all privileges on *.* to [ユーザ名]@[ホスト名]```  

### カスタムエラーページ
・カスタムエラーページを作成するためにはErrorControllerインターフェースを実装することで実現可能

### ホットリロード すべての設定が終わったら、bootRunを実行するとホッとリロードができるようになる  
 ##### intellijの設定
 １．file>settings>Build>Compilerを開き、Build project automaticallyにチェックを入れる  
 ２．Ctrl + Shift + A　を押下し、Registryを実行し、```compiler.automake.allow.when.app.running```にチェックを入れる  
 #### コード設定  
 1.build.gradleに```bootRun {sourceResources sourceSets.main}```を設定する  
 2.application.propertiesに```spring.thymeleaf.cache = false```を設定する
 
### Gradleからのflyway  
 #### build.gradleに追記
 1.flywayを使用できるようにする  
  ```plugins { id 'org.flywaydb.flyway' version '7.4.0'}```  
  ```dependencies {compile group: 'org.flywaydb', name: 'flyway-core', version: '7.4.0'}```  
 2.データベース情報を設定する  
  ```
    flyway {  
      url = 'jdbc:mariadb://localhost:3306/hotate'  
      user = 'favopg'  
      password = 'sakura0301'  
    }  
  ```  
 #### SQLファイル名の命名規則  
 ```V<Version(数値)>__<Description（ドキュメント名）>.sql```  
 例：V2_1__create_table.sql

 #### flywayコマンド（よく使用するもの）  
 1.```gradle flywayInfo```  
 マイグレーションがどのバージョンまで実行されているかの情報が表示される  
 
 2.```gradle flywayMigrate```  
 マイグレーションを実行する  

 3.```gradle flywayClean```  
 テーブルを全削除する
 
### lomboc使用時の注意点
以下の記事を参考にすると良い
https://qiita.com/extra-wasabi-jp/items/702b5a1c4358c8e41667

### JPAで１対多関連性についての注意点
・以下の記事を参考にすると基本は抑えられて良い  
　https://qiita.com/yukihigasi/items/54e224ce346dbd89e981  

#### StackOverFlowErrorの原因について  
　以下の記事を参考にすると良い  
　https://qiita.com/zakki/items/fb5b8920c847832216a8

### PlantUMLについて
以下の記事が参考にすると良い
https://qiita.com/ot-aoyagi/items/d2bfbff219c592822d53
クラス図やシーケンス図といったUMLの絵がコードで表現できるようになる（すごすぎる）
絵を書いて説明を記載してたのがコードで表現できるので、作業が短縮される。

### カバレッジを観測するためのjacocoの導入
  #### build.gradleにjacocoについて記述  
```
  jacocoTestReport {
    reports {
        html.enabled true
    }
  }
```
  記述したら```gradle test ```コマンドを実行

sonarqubeの使い方
```
    ./gradlew sonarqube \
            -Dsonar.projectKey=sample\
            -Dsonar.host.url=http://localhost:9000/sonar \
            -Dsonar.login=a0610c0cec3363637a637fc91bd67fc9bff8cf2b
```