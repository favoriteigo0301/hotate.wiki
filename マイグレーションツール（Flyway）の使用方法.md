今回はFlywayの使用するまでの手順とコマンドについてGradleを用いてまとめたいと思います。

### 前提
１．Gradleの依存関係追加方法について理解していること
２．データベース作成からテーブル作成まで一通りできること

### 手順１
build.gradleに以下を追加する
```gradle:gradle.build
plugins { 
  id 'org.flywaydb.flyway' version '7.4.0'
}

dependencies {
  compile group: 'org.flywaydb', name: 'flyway-core', version: '7.4.0'
}  

flyway {
  url = 'jdbc:使用データベース://localhost:3306(環境例)/データベース名'  
  user = 'ユーザ名'  
  password = 'パスワード' 
}
```

### 手順２
実行するSQLファイルを以下の規則で作成する
＜命名規則＞
V<Version(数値)>__<Description（ドキュメント名）>.sql
例：V2_1__create_table.sql
＜ファイル配置場所＞
/src/main/resources/db/migrationの直下

### 手順３
flywayコマンドを叩いてみる よく使用するコマンドを書いておく  

```
gradle flywayInfo  
マイグレーションがどのバージョンまで実行されているかの情報が表示される  

gradle flywayMigrate  
マイグレーションを実行する  

gradle flywayClean  
テーブルを全削除する  
```