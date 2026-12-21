# つぶやきアプリ

Twitterライクの文章投稿アプリです。

- スクリーンショット：  
トップ画面  
![画像](/doc/screenshot/img1.png)  
投稿の個別表示  
![画像](/doc/screenshot/img2.png)

## 開発背景・目的
書籍で題材になっていて改めて自分で機能を考えて作ってみようと思い作成しました。

## 主な機能
- **投稿の閲覧**：データベースに保存されているすべての投稿を閲覧できます。
- **投稿**：文章を投稿できます。
- **いいね**：投稿に対していいねが出来て、その投稿についたいいね数を見ることができます。
- **返信**：投稿に対して返信ができます。

## 使用技術
- フロントエンド：HTML/CSS, Bootstrap
- バックエンド：Java（サーブレット/JSP）, H2Database

## 工夫した点
- **データベース設計**：いいねや返信の機能を入れるためにデータベースの設計を工夫しました。

## ローカル環境での起動方法
1. Eclipse IDE(WEB対応版)もしくはpleiades All in oneを導入

2. H2Databaseを導入

3. リポジトリをクローン
``` bash
git clone https://github.com/Haruki-katachi/tsubuyakiApp.git
```

4. eclipse IDEにインポート

5. プロジェクトのターゲットランタイムにtomcat10.1を指定

6. H2databaseを起動して組み込みモードで以下のJDBC_URLに接続
```
jdbc:h2:~/tsubuyaki_app
```

7. 以下のSQL文を入力して実行
``` SQL
CREATE TABLE accounts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(254) NOT NULL,
    password VARCHAR(20) NOT NULL,
    name VARCHAR(50) NOT NULL,
    is_deleted INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    account_id INT NOT NULL,
    item VARCHAR(280) NOT NULL,
    to_id INT,
    is_deleted INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE good_table (
    id INT PRIMARY KEY AUTO_INCREMENT,
    account_id INT NOT NULL,
    post_id INT NOT NULL,
    is_good INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

8. eclipseからLoginServletをサーバーで実行する。

