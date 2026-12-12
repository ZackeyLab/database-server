# DatabaseServer

MySQL及びphpMyAdminを使用した共通データベースサーバー。

## コンテナ構成

| サービス名 | イメージ | 用途 |
|:-|:-|:-|
| db | mysql:8.4 | データベースサーバー |
| phpmyadmin | phpmyadmin:5.2 | データベース管理画面 |

## ポート構成

| サービス | 内部ポート | 公開ポート |
|:-|:-|:-|
| MySQL | 3306 | 3306 |
| phpMyAdmin | 80 | 8080 |

公開ポートは環境変数ファイルで変更可能。

## 環境構築

Docker及びDocker Composeが導入されていることを前提とする。

### 1. 環境変数ファイルの作成

```bash
cp .env.example .env
```

使用する環境に合わせて `.env` を編集する。

| 設定項目 | 開発環境 | 本番環境 |
|:-|:-|:-|
| BIND_IP | 0.0.0.0 | 0.0.0.0 |
| RESTART_POLICY | no | unless-stopped |

`MYSQL_ROOT_PASSWORD` に管理者パスワードを設定する。

### 2. コンテナの起動

```bash
docker compose up -d
```

### 3. phpMyAdminへのアクセス

ブラウザから以下のURLへアクセスする。

http://localhost:8080

rootユーザー及び設定したパスワードでログインする。

### 4. データベースの作成

各アプリケーションのプロジェクト名を使用して、
データベースを作成する。

文字コードは `utf8mb4` を使用する。

### 5. 接続ユーザーの作成

アプリケーションから接続するためのユーザーを作成し、
対象データベースへの操作権限を付与する。

アプリケーションからrootユーザーを使用しないこと。

## アプリケーションからの接続

| 設定項目 | 開発環境 | 本番環境 |
|:-|:-|:-|
| DB_CONNECTION | mysql | mysql |
| DB_HOST | host.docker.internal | 192.168.1.101 |
| DB_PORT | 3306 | 3306 |
| DB_DATABASE | プロジェクト名 | プロジェクト名 |
| DB_USERNAME | 接続ユーザー名 | 接続ユーザー名 |
| DB_PASSWORD | 接続パスワード | 接続パスワード |

## データの永続化

MySQLのデータは `data/mysql/` に保存する。

環境変数ファイル及びデータディレクトリはGitの管理対象外とする。

## 起動・停止

| 操作 | コマンド |
|:-|:-|
| 起動 | `docker compose up -d` |
| 停止 | `docker compose stop` |
| 再起動 | `docker compose restart` |
| コンテナの削除 | `docker compose down` |
| 状態確認 | `docker compose ps` |
| ログ確認 | `docker compose logs -f` |

## 注意事項

- MySQL及びphpMyAdminをインターネットに直接公開しない。
- ファイアウォールで接続元を制限する。
- データディレクトリを定期的にバックアップする。
- MySQLの初期化後に環境変数のパスワードを変更しても、
  既存ユーザーのパスワードは変更されない。