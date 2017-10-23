# Docker で LAMP環境をつくって phpからmysqlへ接続

https://qiita.com/naga3/items/d1a6e8bbd0799159042e

↑これを参考に(というかgit cloneして)LAMP環境を構築

docker compose を実行するコマンドは
``` bash
$docker-compose up -d 
```

さらに繋いだmysqlへphpから接続するには

``` php
<?php
// mysqliクラスのオブジェクトを作成
$mysqli = new mysqli('mysql:3306', 'root', 'pass', 'test_mysql');
if ($mysqli->connect_error) {
    echo $mysqli->connect_error;
    exit();
} else {
    $mysqli->set_charset("utf8");
    echo 'succese';
}

// ここにDB処理いろいろ書く（後述）

// DB接続を閉じる
$mysqli->close();
?>
```

こんな感じで接続する.

https://qiita.com/yasumodev/items/bd2ba476f31804d527d3
ここを参考にした.


## mysqli について

上のリンクで学べる.

``` bash
// DB接続例：mysqliクラスをオブジェクト化してから使う
$mysqli = new mysqli('Host or IP', 'User', 'Pass', 'DBName');
```

と行うが引数に何を渡すかをみていこう


### Host or ip

ここにはhost か ipを渡すみたいだが, ip はうまくいかなかった. というか調べられなかった. 
host は 今回の場合は

```
mysql:3306
```

でよい. このmysqlというのはコンテナ名ではないことに注意. 
おそらく docker-compose.yml に書いてあるbuild : ./mysql だとおもう. 
3306はポート番号


### User 

ここはデフォルトでは 'root' だ.


### Pass

これは docker-compose.yml でしていしてある. pass だ.


### Dbname

これは以下で記述したように作ったDBの名前. 今回は 'test_mysql' だ.


## データベースの作成

データベースはあらかじめ作っておく. docker でつくるときに DATA_BASE_NAME的なやつを作れば最初で自動で生成されるらしいが、そこは要勉強。

今回は

``` bash
docker exec -it [コンテナname] bash
```

でコンテナに接続. コンテナ内で

``` bash
mysql -u root -p
```

を行ってmysqlへ接続

``` mysql
create database test_mysql;
```

でデータベースを作成した


