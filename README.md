# 機械学習向けテンプレートリポジトリ


# フォルダ構成
Github上のフォルダ構成は以下の通り．

```bash: tree
.
├── data
├── docker-compose.yml
├── environment
│   ├── Dockerfile.mlenv
│   └── install_gh.sh
├── README.md
└── src
    └── mylib
        ├── __init__.py
        └── initialize.py
```

コンテナ内のディレクトリ構成は以下の通り．

```bash: tree
/home/workdir
├── data
├── logs
├── models
├── figures
└── src
    └── mylib
        ├── __init__.py
        └── initialize.py
```

- `data/`: データセットを格納するディレクトリ
- `logs/`: ログファイルを格納するディレクトリ
- `models/`: 学習済みモデルを格納するディレクトリ
- `figures/`: 図を格納するディレクトリ
- `src/`: ソースコードを格納するディレクトリ
    - `mylib/`: 共通ライブラリを格納するディレクトリ


# Quick Start
1. テンプレートの使用
    - `Create a new repository` > `Repository template`から本リポジトリを選択
3. リポジトリのクローン
    ```bash
    git clone <repository_url>
    ```
4. Dockerコンテナの起動
    ```bash
    docker compose build --no-cache    # 初回起動時のみ必要
    docker compose up -d
    ```
