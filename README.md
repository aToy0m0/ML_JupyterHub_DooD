# JupyterHub_DOoD

Docker Compose で JupyterHub + PostgreSQL を起動するための最小セット。
このディレクトリ単体で完結するため、リポジトリをクローンしたら本フォルダに移動して以下の手順どおりに実行する。

## 前提条件
- Docker 24 以降 / Docker Compose v2 以降
- `stat` や `sudo` が利用できる Linux (WSL2 含む)
- コンテナイメージをビルドできるネットワーク接続

## 初回セットアップ
1. リポジトリを取得して移動する
   ```bash
   git clone https://github.com/aToy0m0/ML_JupyterHub_DOoD.git JupyterHub_DOoD
   cd JupyterHub_DOoD
   ```
2. `.env` を確認し、ホストの Docker ソケットの GID を設定する
   ```bash
   stat -c '%g' /var/run/docker.sock
   # 出力値を DOCKER_GID=xxx に書き換える
   ```
   ```
   stat -c '%g' /var/run/docker.sock は、そのファイル（Docker デーモンの UNIX ソケット）に設定されている「グループ ID (GID)」を数値で返します。
   ソケットを所有しているグループが誰かを知るためのものです。

   この GID はホストごとに異なりますが、通常は頻繁に変わりません。
   Docker をインストールし直したり、/var/run/docker.sock の所有グループを手動で変更しない限り固定です。
   ただし別のマシンや VM では別の値になるので、環境が変わればその都度確認する必要があります。

   設定する理由は、JupyterHub コンテナ（内の jovyan ユーザー）がホストの Docker デーモンにアクセスできるようにするためです。
   docker-compose.yml で /var/run/docker.sock をマウントしていますが、ソケットのグループ ID と同じ GID をコンテナ側に伝えないと、Dockerspawner が Permission denied を起こして Notebook コンテナを生成できません。
   そこで .env の DOCKER_GID=<stat で得た値> を使って group_add に渡し、コンテナ内ユーザーをそのグループに追加してアクセス権を合わせています。
   ```
   `COMPOSE_PROJECT_NAME` を変更する場合は、`jupyterhub_config.py` の `c.DockerSpawner.network_name` も同じ名前規則に合わせて編集する。
3. 永続ディレクトリを作成し、Hub が書き込める権限を与える
   リポジトリで追跡しているのは `data/` のみなので、clone 直後や `data/` を掃除した後は以下を実行する。
   `mkdir -p` は既に存在する場合でもそのまま安全に実行できる。
   ```bash
   mkdir -p data/jupyterhub data/postgres data/users data/shared
   sudo chown -R 1000:100 data/jupyterhub
   ```
4. Notebook ユーザー用ワークスペースと共有ディレクトリの権限を `jovyan` (通常 UID=1000) に揃える
   ```bash
   sudo chown -R 1000:1000 data/users data/shared
   ```
   ※環境によって UID/GID が異なる場合は、コンテナ内で `id jovyan` を実行して取得した数値に置き換える。
5. (任意) 既存の `.env` や `jupyterhub_config.py` を編集して認証方式・ボリューム・ポートを調整する。

## 起動と利用
- ビルド + 起動
  ```bash
  docker compose up -d
  ```
- 動作確認とログ
  ```bash
  docker compose ps
  docker compose logs -f jupyterhub
  ```
- JupyterHub へのアクセス: ブラウザで `http://localhost:8901` (リモートの場合はホスト IP) を開く。
  NativeAuthenticator のサインアップ画面からユーザーを登録すると即時ログイン可能。

## 各種管理用URL
### サインアップ
http://localhost:8901/hub/signup
### ログインのURL
http://localhost:8901/hub/login
### 管理画面のURL
http://localhost:8901/hub/admin
### ユーザー承認画面のURL(本リポジトリの設定では自動承認)
http://localhost:8901/hub/authorize

## その他コマンド
- Hub コンテナにシェルで入る
  ```bash
  docker compose exec jupyterhub bash
  ```
- PostgreSQL へ入る
  ```bash
  docker compose exec postgres psql -U jhub -d jhubdb
  ```

## 停止・更新
- 通常停止: `docker compose down`
- ボリュームも含めて完全に作り直す場合: `docker compose down -v` (データ消失に注意)
- `docker compose down -v` では `./data/postgres` や `./data/jupyterhub` のような bind mount は削除されない。ユーザー情報や Hub の状態も完全初期化したい場合は、停止後にこれらのディレクトリを手動で削除する。
- 完全初期化の例:
  ```bash
  docker compose down
  sudo rm -rf data/postgres data/jupyterhub
  mkdir -p data/postgres data/jupyterhub data/users data/shared
  sudo chown -R 1000:100 data/jupyterhub
  sudo chown -R 1000:1000 data/users data/shared
  docker compose up -d --build
  ```
- 設定を変更したあと再適用する場合は `docker compose up -d --build` を再実行する。

## ディレクトリ構成メモ
- `Dockerfile`: JupyterHub コンテナをビルドするためのレシピ
- `docker-compose.yml`: postgres + jupyterhub のサービス定義
- `jupyterhub_config.py`: NativeAuthenticator と DockerSpawner の設定
- `postgres/`: Postgres 用 Dockerfile と `postgresql.conf`/`pg_hba.conf`
- `templates/`: Hub のカスタムテンプレート (例: `header.html`)
- `data/jupyterhub`: Hub の DB / cookie secret などの永続データ
- `data/postgres`: PostgreSQL データ
- `data/users`: ユーザーごとの Notebook ワークスペース
- `data/shared`: 全ユーザーで共有するデータ領域
- `data/`: 永続データのルートディレクトリ。リポジトリではプレースホルダのみ追跡し、実データは git 管理しない

## よく使うメンテナンスコマンド
```bash
# Hub ログの tail
docker compose logs -f jupyterhub

# Postgres ログ
docker compose logs -f postgres

# 生成された Notebook コンテナの一覧 (ホスト側)
docker ps --filter label=com.docker.compose.project=jupyterhub-dood

# rootでjupyterhubコンテナにログイン
docker exec -u root -it jupyterhub_app bash

# rootでユーザーコンテナにログイン
docker exec -u root -it jupyter-<username> bash

# コンテナ内で libGL と関連パッケージを導入
apt-get update
apt-get install -y libgl1 libglib2.0-0
```

必要に応じて `jupyterhub_config.py` の `c.DockerSpawner.network_name` や `.env` の `COMPOSE_PROJECT_NAME` を同じ値に揃えること。

## License

このリポジトリ自体は MIT License で公開する想定。
ただし、JupyterHub・Jupyter Docker Stacks・PostgreSQL などの依存コンポーネントにはそれぞれ別ライセンスがあるため、それらを本リポジトリの MIT に変更するものではない。

主な依存コンポーネントのライセンス参考:

- JupyterHub: BSD-3-Clause
  https://github.com/jupyterhub/jupyterhub
- Jupyter Docker Stacks (`quay.io/jupyter/base-notebook`, `quay.io/jupyter/pytorch-notebook` の系統): BSD-3-Clause
  https://github.com/jupyter/docker-stacks
- DockerSpawner: BSD-3-Clause
  https://github.com/jupyterhub/dockerspawner
- NativeAuthenticator: BSD-3-Clause
  https://github.com/jupyterhub/nativeauthenticator
- configurable-http-proxy: BSD-3-Clause
  https://github.com/jupyterhub/configurable-http-proxy
- PostgreSQL: PostgreSQL License
  https://www.postgresql.org/about/license/

## 参考文献
Jupyterhubチュートリアル：https://jupyterhub.readthedocs.io/en/4.0.2/tutorial/quickstart.html
