### sonarqubeを動かすためJava(JDK)のインストールを行う
sonarqubeはjavaの静的コード解析ツールなので、javaは基本入ってるはずなのでインストール先のパス確認程度で良い

### 1.sonarqubeのインストールを行う
[公式ページ](https://www.sonarqube.org/)からDownloadを選択して任意な箇所に解凍する

### 2./sonar/conf/wrapper.confの編集を行う
```wrapper.java.command=java 以下に変更する(環境によっては少し違うかも)``` 
```wrapper.java.command=/インストールしたJava(JDK)のパス/bin/java```  

### 3./sonar/conf/sonar.propertiesの編集を行う
```sonar.web.context = /任意のパス（例：/sonar）```
```sonar.web.port = ローカルのポート番号でぶつからないようにする(例：9000） ```

### 4.シェルスクリプトを実行してsonarqubeを起動する
```/sonar/bin/OSによって指定(例；linux-x86-64)/sonar.sh start```  
起動に成功したら```localhost:9000/sonar/```を開く（起動に少し時間がかかる）  
ログイン画面が表示されたら成功、以下を入力するとログイン可能  
ログインID：admin  
パスワード：admin

### 5.gradleプロジェクトをsonarqubeに反映
```
./gradlew sonarqube \
  -Dsonar.projectKey=sample2 \
  -Dsonar.host.url=http://localhost:9000/sonar \
  -Dsonar.login=1cdb24917b6392f537426e4c356dac6ae3c0a0c3
```