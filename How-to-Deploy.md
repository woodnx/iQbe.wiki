# デプロイの方法 
## Dockerを用いる場合
### 前提
- Gitのインストール
- Dockerのインストール

### リポジトリのクローン
```bash
git clone https://github.com/woodnx/iQbe.git
cd iQbe
```

### 各種設定
```bash
cp .config/docker-example.env .env
cp compose_example.yml docker-compose.yml
```
然るべきように変更する

### Dockerの立ち上げ
```bash
docker compose up -d
```

### データベースの初期化
```bash
docker compose exec app npm run migrate:exe
```