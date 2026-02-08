# tmux + git worktree + Claude Code 並列開発ガイド

## 概要

tmuxとgit worktreeを組み合わせて、複数のClaude Codeサブエージェントを独立したディレクトリで並列動作させる手法。
各ウィンドウが別ブランチ・別ディレクトリで動くため、ファイル編集の競合を防げる。

---

## 1. リポジトリをクローン

WSLターミナルを開く（Windows Terminalで「Ubuntu」タブ、またはコマンドプロンプトで `wsl` と入力）。

```bash
# 作業ディレクトリに移動
cd ~/projects    # なければ mkdir -p ~/projects && cd ~/projects

# リポジトリをクローン
git clone https://github.com/your-user/your-repo.git
cd your-repo
```

## 2. .gitignoreにworktreeディレクトリを追加

worktreeの格納先がgit管理に含まれないようにする。

```bash
echo ".worktrees/" >> .gitignore
git add .gitignore
git commit -m "Add .worktrees to gitignore"
```

## 3. セットアップスクリプト (dev-session.sh)

以下のスクリプトが `~/bin/dev-session.sh` に配置済み。

```bash
#!/bin/bash
set -euo pipefail

# === 設定 ===
PROJECT_DIR="${1:-.}"
SESSION_NAME="${2:-dev}"
WORKTREE_BASE="${3:-.worktrees}"

# 絶対パスに変換
PROJECT_DIR="$(cd "$PROJECT_DIR" && pwd)"

# gitリポジトリか確認
if ! git -C "$PROJECT_DIR" rev-parse --git-dir &>/dev/null; then
    echo "エラー: $PROJECT_DIR はgitリポジトリではありません"
    exit 1
fi

# ウィンドウ定義: 名前:ブランチ名
WINDOWS=(
    "main:main"
    "backend:feature/backend"
    "frontend:feature/frontend"
    "test:feature/test"
)

# === Worktree作成 ===
echo "Worktreeをセットアップ中..."
WORKTREE_DIR="$PROJECT_DIR/$WORKTREE_BASE"
mkdir -p "$WORKTREE_DIR"

for entry in "${WINDOWS[@]}"; do
    name="${entry%%:*}"
    branch="${entry##*:}"

    # mainウィンドウは元のディレクトリを使用
    if [ "$name" = "main" ]; then
        continue
    fi

    wt_path="$WORKTREE_DIR/$name"

    # 既にworktreeが存在する場合はスキップ
    if [ -d "$wt_path" ]; then
        echo "  [OK] $name: 既存のworktreeを使用 ($wt_path)"
        continue
    fi

    # ブランチが存在しなければ作成
    if ! git -C "$PROJECT_DIR" show-ref --verify --quiet "refs/heads/$branch" 2>/dev/null; then
        git -C "$PROJECT_DIR" branch "$branch" 2>/dev/null || true
    fi

    git -C "$PROJECT_DIR" worktree add "$wt_path" "$branch" 2>/dev/null || {
        echo "  [!] $name: worktree作成をスキップ (既に$branchはチェックアウト済み)"
        git -C "$PROJECT_DIR" worktree add --detach "$wt_path" 2>/dev/null || true
    }
    echo "  [OK] $name: worktree作成完了 ($wt_path)"
done

# === tmuxセッション作成 ===
echo "tmuxセッションを作成中: $SESSION_NAME"

# 既存セッションがあればアタッチ
if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
    echo "既存セッション '$SESSION_NAME' にアタッチします"
    exec tmux attach-session -t "$SESSION_NAME"
fi

# 最初のウィンドウ (main) でセッション作成
tmux new-session -d -s "$SESSION_NAME" -n "main" -c "$PROJECT_DIR"
tmux send-keys -t "$SESSION_NAME:main" "claude" Enter

# 残りのウィンドウを作成
for entry in "${WINDOWS[@]:1}"; do
    name="${entry%%:*}"
    wt_path="$WORKTREE_DIR/$name"

    if [ ! -d "$wt_path" ]; then
        wt_path="$PROJECT_DIR"
    fi

    tmux new-window -t "$SESSION_NAME" -n "$name" -c "$wt_path"
    tmux send-keys -t "$SESSION_NAME:$name" "claude" Enter
done

# mainウィンドウに戻る
tmux select-window -t "$SESSION_NAME:main"

echo ""
echo "セットアップ完了!"
echo ""
echo "セッション: $SESSION_NAME"
echo "ウィンドウ:"
for entry in "${WINDOWS[@]}"; do
    name="${entry%%:*}"
    if [ "$name" = "main" ]; then
        echo "  - $name: $PROJECT_DIR (メイン調整用)"
    else
        echo "  - $name: $WORKTREE_DIR/$name"
    fi
done
echo ""
echo "操作方法:"
echo "  tmux attach -t $SESSION_NAME    # セッションに接続"
echo "  Ctrl+b n                         # 次のウィンドウ"
echo "  Ctrl+b p                         # 前のウィンドウ"
echo "  Ctrl+b d                         # デタッチ"
echo ""

exec tmux attach-session -t "$SESSION_NAME"
```

## 4. スクリプトを実行

```bash
dev-session.sh . my-project
```

### 引数

| 引数 | 説明 | デフォルト |
|------|------|-----------|
| 第1引数 | プロジェクトディレクトリ | `.` (カレント) |
| 第2引数 | tmuxセッション名 | `dev` |
| 第3引数 | worktree格納ディレクトリ名 | `.worktrees` |

### 作成されるディレクトリ構成

```
your-repo/                  <- mainウィンドウ (mainブランチ)
├── .worktrees/
│   ├── backend/            <- backendウィンドウ (feature/backendブランチ)
│   ├── frontend/           <- frontendウィンドウ (feature/frontendブランチ)
│   └── test/               <- testウィンドウ (feature/testブランチ)
├── src/
├── ...
└── .gitignore
```

## 5. tmuxセッション内での操作

スクリプト実行後、自動的にtmuxセッションにアタッチされ、4つのウィンドウそれぞれで `claude` が起動する。

```
┌─────────────────────────────────────────────────┐
│ [main] | [backend] | [frontend] | [test]        │  <- ウィンドウタブ
├─────────────────────────────────────────────────┤
│                                                 │
│  claude >                                       │
│  (各ウィンドウで独立したClaude Codeが動作)        │
│                                                 │
└─────────────────────────────────────────────────┘
```

### ウィンドウ切り替え

| キー | 動作 |
|------|------|
| `Ctrl+b n` | 次のウィンドウへ |
| `Ctrl+b p` | 前のウィンドウへ |
| `Ctrl+b 0`〜`3` | 番号で直接移動 |
| `Ctrl+b w` | ウィンドウ一覧から選択 |
| `Ctrl+b d` | デタッチ（バックグラウンドで継続） |

## 6. 各ウィンドウでの作業例

**mainウィンドウ** (`Ctrl+b 0`) で全体設計を指示:

```
claude > このプロジェクトにユーザー認証機能を追加したい。設計方針を考えて
```

**backendウィンドウ** (`Ctrl+b 1`) でAPI実装:

```
claude > /api/auth/login エンドポイントを実装して
```

**frontendウィンドウ** (`Ctrl+b 2`) でUI実装:

```
claude > ログインフォームのコンポーネントを作成して
```

**testウィンドウ** (`Ctrl+b 3`) でテスト作成:

```
claude > 認証機能のユニットテストを書いて
```

## 7. セッションの再接続

デタッチ後やターミナルを閉じた後でも、セッションは生きている。

```bash
# セッション一覧を確認
tmux ls

# 再接続
tmux attach -t my-project
```

## 8. 作業完了後のマージ

各worktreeのブランチをmainにマージする。

```bash
cd ~/projects/your-repo

# 各ブランチをマージ
git merge feature/backend
git merge feature/frontend
git merge feature/test

# worktreeを削除
git worktree remove .worktrees/backend
git worktree remove .worktrees/frontend
git worktree remove .worktrees/test
```

## 9. セッションの終了

```bash
tmux kill-session -t my-project
```

---

## ポイント

- **worktreeの利点**: 各ウィンドウが別ディレクトリで動くので、複数のClaude Codeが同じファイルを同時編集する競合が起きない
- **ブランチ戦略**: 各ウィンドウが独自ブランチを持つので、変更が明確に分離される
- **永続性**: PCをスリープしてもWSLのtmuxセッションは維持される（WSLをシャットダウンしない限り）
- **APIコスト**: 複数のClaude Codeインスタンスを同時に動かすとAPI呼び出しが増加する点に注意
- **CLAUDE.md**: プロジェクトルートに `CLAUDE.md` を置くことで、全ウィンドウのClaude Codeに共通の指示を与えられる
