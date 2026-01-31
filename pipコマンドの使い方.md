# pipコマンド完全ガイド

## pipコマンド一覧

| pipコマンド | 使い方 | 説明 |
|------------|--------|------|
| `pip install` | `pip install <パッケージ名>` | パッケージをインストール |
| `pip install` (バージョン指定) | `pip install <パッケージ名>==<バージョン>` | 特定バージョンのパッケージをインストール |
| `pip install` (requirements) | `pip install -r requirements.txt` | requirements.txtからパッケージを一括インストール |
| `pip uninstall` | `pip uninstall <パッケージ名>` | パッケージをアンインストール |
| `pip list` | `pip list` | インストール済みパッケージの一覧を表示 |
| `pip show` | `pip show <パッケージ名>` | パッケージの詳細情報を表示 |
| `pip freeze` | `pip freeze` | インストール済みパッケージとバージョンを一覧表示 |
| `pip freeze` (出力) | `pip freeze > requirements.txt` | パッケージリストをファイルに出力 |
| `pip search` | `pip search <キーワード>` | パッケージを検索（※現在無効化されています） |
| `pip check` | `pip check` | 依存関係の問題をチェック |
| `pip download` | `pip download <パッケージ名>` | パッケージをダウンロード（インストールはしない） |
| `pip wheel` | `pip wheel <パッケージ名>` | ��ッケージのwheelファイルを作成 |
| `pip install` (upgrade) | `pip install --upgrade <パッケージ名>` | パッケージを最新版にアップグレード |
| `pip install` (upgrade pip) | `pip install --upgrade pip` | pip自体をアップグレード |
| `pip list` (outdated) | `pip list --outdated` | 更新可能なパッケージを表示 |
| `pip config` | `pip config list` | pip設定を表示 |
| `pip cache` | `pip cache purge` | pipのキャッシュをクリア |
| `pip help` | `pip help` | ヘルプを表示 |
| `pip --version` | `pip --version` | pipのバージョンを表示 |

## よく使うオプション

| オプション | 使い方 | 説明 |
|-----------|--------|------|
| `--user` | `pip install --user <パッケージ名>` | ユーザーディレクトリにインストール |
| `--no-cache-dir` | `pip install --no-cache-dir <パッケージ名>` | キャッシュを使わずにインストール |
| `-q` / `--quiet` | `pip install -q <パッケージ名>` | 出力を最小限にする |
| `-v` / `--verbose` | `pip install -v <パッケージ名>` | 詳細な出力を表示 |
| `--proxy` | `pip install --proxy <プロキシURL> <パッケージ名>` | プロキシ経由でインストール |

## 依存関係を確認するコマンド

| コマンド | 使い方 | 説明 |
|---------|--------|------|
| `pip show` | `pip show <パッケージ名>` | 特定パッケージの依存関係を表示（Requires項目） |
| `pip check` | `pip check` | インストール済みパッケージの依存関係の問題をチェック |
| `pipdeptree` | `pipdeptree` | ツリー形式で依存関係を表示（要インストール） |
| `pipdeptree` (特定パッケージ) | `pipdeptree -p <パッケージ名>` | 特定パッケージの依存関係ツリーを表示 |

## 使用例

```bash
# 特定パッケージの依存関係を見る
pip show requests

# 依存関係の問題をチェック
pip check

# pipdeptreeを使う（最も見やすい）
pip install pipdeptree  # 最初にインストール
pipdeptree              # 全体の依存関係ツリー
pipdeptree -p requests  # requestsパッケージのみ