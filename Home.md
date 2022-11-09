# 環境構築

## 要件

- Node.js >= v18.0.0
- Docker >= v20.0.0
- yarn >= v1.22.17

## 手順

### リポジトリをクローンする

```
git clone https://github.com/hota1024/mochimono
# or
gh repo clone hota1024/mochimono
```

### 依存関係のインストール

```
cd mochimono
yarn
```

### コンテナを立ち上げる

```
docker-compose up -d
```

### 環境変数ファイルの作成

```
# .env

POSTGRES_PASSWORD="password"
POSTGRES_USER="postgres"
DATABASE_URL="postgresql://postgres:password@localhost:5432/postgres?schema=public"
```

```
# .env.local

MAIL_SERVER=#smtp://...
MAIL_FROM=#user@example.com
```

### マイグレーションの反映

// TODO

### 開発サーバーの起動

```
yarn dev
```
