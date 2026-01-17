# Droid Exec パラメータリファレンス

Factory AIのDroid Exec（ヘッドレス実行モード）のパラメータと機能をまとめたドキュメントです。

---

## 概要

Droid Execは、CI/CDパイプライン、シェルスクリプト、バッチ処理に最適な一回限りのタスク実行モードです。

---

## 基本コマンド

| コマンド | 説明 | 例 |
|---------|------|-----|
| `droid exec "query"` | タスクを非対話モードで実行 | `droid exec "summarize src/auth"` |
| `droid exec -f prompt.md` | ファイルからプロンプトを読み込み | `droid exec -f .factory/prompts/review.md` |
| `cat file \| droid exec` | パイプで入力 | `git diff \| droid exec "release notes"` |
| `droid exec -s <id> "query"` | 既存セッションを継続 | `droid exec -s session-123 "continue"` |
| `droid exec --list-tools` | 利用可能なツール一覧を表示 | `droid exec --list-tools` |

---

## CLIフラグ一覧

| フラグ | 説明 | 例 |
|-------|------|-----|
| `-f, --file <path>` | ファイルからプロンプトを読み込み | `droid exec -f plan.md` |
| `-m, --model <id>` | モデルを指定 | `droid exec -m claude-opus-4-5-20251101` |
| `-s, --session-id <id>` | 既存セッションを継続 | `droid exec -s session-abc123` |
| `--auto <level>` | 自律性レベルを設定 (`low`, `medium`, `high`) | `droid exec --auto medium "run tests"` |
| `--enabled-tools <ids>` | 特定のツールを有効化（カンマ区切り） | `droid exec --enabled-tools ApplyPatch,Bash` |
| `--disabled-tools <ids>` | 特定のツールを無効化 | `droid exec --disabled-tools execute-cli` |
| `--list-tools` | 利用可能なツールを表示して終了 | `droid exec --list-tools` |
| `-o, --output-format <format>` | 出力形式 (`text`, `json`, `stream-json`, `stream-jsonrpc`) | `droid exec -o json "document API"` |
| `--input-format <format>` | 入力形式 (`stream-json`, `stream-jsonrpc`) | `droid exec --input-format stream-jsonrpc` |
| `-r, --reasoning-effort <level>` | 推論努力レベル (`off`, `none`, `low`, `medium`, `high`) | `droid exec -r high "debug test"` |
| `--spec-model <id>` | 仕様計画用の別モデルを指定 | `droid exec --spec-model claude-sonnet-4-5-20250929` |
| `--spec-reasoning-effort <level>` | 仕様モードの推論努力レベル | `droid exec --use-spec --spec-reasoning-effort high` |
| `--use-spec` | 仕様モードで開始（実行前に計画） | `droid exec --use-spec "add user profiles"` |
| `--skip-permissions-unsafe` | 全ての権限チェックをスキップ（⚠️危険） | `droid exec --skip-permissions-unsafe` |
| `--cwd <path>` | 作業ディレクトリを指定 | `droid exec --cwd ../service "run tests"` |
| `--delegation-url <url>` | 委任セッション用URL | `droid exec --delegation-url <url>` |
| `-v, --version` | CLIバージョンを表示 | `droid -v` |
| `-h, --help` | ヘルプを表示 | `droid --help` |

---

## 自律性レベル (Autonomy Levels)

| レベル | 用途 | 許可される操作 |
|-------|------|---------------|
| (デフォルト) | 読み取り専用 | ファイル読み取り、git diff、環境調査 |
| `--auto low` | 安全な編集 | ファイル作成/編集、フォーマッター実行、非破壊的コマンド |
| `--auto medium` | ローカル開発 | 依存関係インストール、ビルド/テスト、ローカルgitコミット |
| `--auto high` | CI/CD・オーケストレーション | git push、デプロイスクリプト、長時間実行操作 |
| `--skip-permissions-unsafe` | 隔離されたサンドボックス専用 | 全てのガードレールを解除（⚠️使い捨てコンテナでのみ使用） |

### 各レベルの詳細

#### デフォルト（読み取り専用モード）
- ✅ ファイル/ログの読み取り: `cat`, `less`, `head`, `tail`
- ✅ 表示コマンド: `echo`, `pwd`
- ✅ 情報収集: `whoami`, `date`, `uname`, `ps`, `top`
- ✅ Git読み取り操作: `git status`, `git log`, `git diff`
- ✅ ディレクトリ一覧: `ls`, `find`（-deleteや-execなし）
- ❌ ファイルやシステムの変更は不可

#### `--auto low`（低リスク操作）
- ✅ プロジェクトディレクトリ内のファイル作成/編集
- ❌ システム変更やパッケージインストールは不可

#### `--auto medium`（開発操作）
- ✅ 信頼できるソースからのパッケージインストール: `npm install`, `pip install`
- ✅ 信頼できるエンドポイントへのネットワークリクエスト
- ✅ ローカルリポジトリを変更するGit操作: `git commit`, `git checkout`, `git pull`
- ✅ ビルドツール: `make`, `npm run build`, `mvn compile`
- ❌ `git push`、`sudo`コマンド、本番環境の変更は不可

#### `--auto high`（本番操作）
- ✅ 任意のコード実行
- ✅ ポート公開やファイアウォールルールの変更
- ✅ `git push`操作
- ✅ 本番デプロイメント、データベースマイグレーション
- ❌ `sudo rm -rf /`やシステム全体の変更はブロック

---

## 出力形式 (Output Formats)

| 形式 | 説明 | 用途 |
|------|------|------|
| `text` | 人間が読める出力（デフォルト） | ログやコンソール出力 |
| `json` | 構造化JSON出力 | スクリプトや自動化での解析 |
| `stream-json` | リアルタイムのストリーミングJSONL | エージェントの実行監視 |
| `stream-jsonrpc` | JSON-RPCストリーミング | SDK統合、マルチターン会話 |

### JSON出力例
```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "duration_ms": 5657,
  "num_turns": 1,
  "result": "...",
  "session_id": "8af22e0a-d222-42c6-8c7e-7a059e391b0b"
}
```

---

## 利用可能なモデル

| モデルID | 名前 | 推論サポート | デフォルト推論 |
|---------|------|-------------|--------------|
| `claude-opus-4-5-20251101` | Claude Opus 4.5（デフォルト） | Off/Low/Medium/High | off |
| `gpt-5.1-codex-max` | GPT-5.1-Codex-Max | Low/Medium/High/Extra High | medium |
| `gpt-5.1-codex` | GPT-5.1-Codex | Low/Medium/High | medium |
| `gpt-5.1` | GPT-5.1 | None/Low/Medium/High | none |
| `gpt-5.2` | GPT-5.2 | Low/Medium/High | low |
| `claude-sonnet-4-5-20250929` | Claude Sonnet 4.5 | Off/Low/Medium/High | off |
| `claude-haiku-4-5-20251001` | Claude Haiku 4.5 | Off/Low/Medium/High | off |
| `gemini-3-pro-preview` | Gemini 3 Pro | Low/High | high |
| `gemini-3-flash-preview` | Gemini 3 Flash | Minimal/Low/Medium/High | high |
| `glm-4.6` | Droid Core (GLM-4.6) | None only | none |

---

## 終了コード

| コード | 意味 |
|-------|------|
| `0` | 成功 |
| `1` | 一般的なランタイムエラー |
| `2` | 無効なCLI引数/オプション |

---

## 使用例

### 基本的な使い方
```bash
# 直接プロンプト
droid exec "analyze code quality"

# ファイルからプロンプト
droid exec -f prompt.md

# パイプ入力
echo "summarize repo structure" | droid exec
```

### 自律性レベルの指定
```bash
# 読み取り専用（デフォルト）
droid exec "Analyze the auth system and create a plan"

# 低自律性 - 安全な編集
droid exec --auto low "Add JSDoc comments to all functions"

# 中自律性 - 開発作業
droid exec --auto medium "Install deps, run tests, fix issues"

# 高自律性 - デプロイメント
droid exec --auto high "Run tests, commit, and push changes"
```

### 仕様モードの使用
```bash
droid exec --use-spec --auto low "refactor the auth module"
droid exec --use-spec --spec-model claude-haiku-4-5-20251001 --auto medium "implement feature X"
```

### バッチ処理と並列実行
```bash
# ファイルを並列処理（GNU xargs -P）
find src -name "*.ts" -print0 | xargs -0 -P 4 -I {} \
  droid exec --auto low "Refactor file: {} to use modern TS patterns"
```

---

## ベストプラクティス

1. **`--auto low`を推奨** - 変更を最小限に保ち、コミット/プッシュはスクリプト化されたステップで実行
2. **`--skip-permissions-unsafe`は避ける** - 完全にサンドボックス化されている場合のみ使用
3. **アーティファクトの出力を依頼** - パイプラインで検証できるようにエージェントに出力を依頼
4. **`--cwd`でスコープを制限** - モノレポでは作業ディレクトリを指定

---

## 参考リンク

- [Droid Exec Overview](https://docs.factory.ai/cli/droid-exec/overview)
- [CLI Reference](https://docs.factory.ai/reference/cli-reference)
- [Pricing & Models](https://docs.factory.ai/pricing)
