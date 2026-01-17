# Gitコマンドまとめ

このページでは、日常的なGit操作とPull Requestワークフローで使用する主要なコマンドをまとめています。

## 目次
- [基本的なワークフロー](#基本的なワークフロー)
- [ブランチ操作](#ブランチ操作)
- [リモート操作](#リモート操作)
- [履歴の確認](#履歴の確認)
- [PRマージ後のクリーンアップ](#prマージ後のクリーンアップ)
- [よく使うシナリオ](#よく使うシナリオ)
- [トラブルシューティング](#トラブルシューティング)
- [便利なエイリアス設定](#便利なエイリアス設定)

---

## 基本的なワークフロー

### リポジトリのクローン
```bash
# HTTPSでクローン
git clone https://github.com/ユーザー名/リポジトリ名. git

# SSHでクローン
git clone git@github.com:ユーザー名/リポジトリ名.git

# 特定のブランチをクローン
git clone -b ブランチ名 https://github.com/ユーザー名/リポジトリ名.git
```

### ブランチの作成と切り替え
```bash
# 新しいブランチを作成して切り替え
git checkout -b feature-branch

# 新しい書き方（Git 2.23以降推奨）
git switch -c feature-branch

# 既存のブランチに切り替え
git checkout main
git switch main
```

### 他の作業者のブランチにチェックアウト
```
# リモートの最新情報を取得
git fetch origin

# リモートブランチをローカルにチェックアウト
git checkout -b copilot/create-desktop-gui origin/copilot/create-desktop-gui
```

### 変更の確認とコミット
```bash
# 変更状態を確認
git status

# 変更差分を確認
git diff

# ステージングエリアの差分を確認
git diff --staged

# ファイルをステージング
git add ファイル名

# 全ての変更をステージング
git add .

# 特定の拡張子のみステージング
git add *. js

# コミット
git commit -m "コミットメッセージ"

# ステージングとコミットを同時に（追跡済みファイルのみ）
git commit -am "コミットメッセージ"

# 直前のコミットを修正
git commit --amend -m "修正したコミットメッセージ"
```

### リモートへのプッシュ
```bash
# 初回プッシュ（ブランチを作成）
git push -u origin feature-branch

# 2回目以降
git push

# 強制プッシュ（注意：他の人の作業を上書きする可能性あり）
git push -f

# より安全な強制プッシュ（リモートが想定と異なる場合は失敗）
git push --force-with-lease
```

---

## ブランチ操作

### ブランチの確認
```bash
# ローカルブランチ一覧
git branch

# リモートブランチも含めて表示
git branch -a

# 各ブランチの最新コミットも表示
git branch -v

# マージ済みのブランチ一覧
git branch --merged

# まだマージされていないブランチ一覧
git branch --no-merged
```

### ブランチの削除
```bash
# ローカルブランチを削除（マージ済みのみ）
git branch -d feature-branch

# 強制削除（マージされていなくても削除）
git branch -D feature-branch

# リモートブランチを削除
git push origin --delete feature-branch
```

### ブランチ名の変更
```bash
# 現在のブランチ名を変更
git branch -m 新しいブランチ名

# 他のブランチ名を変更
git branch -m 古いブランチ名 新しいブランチ名
```

---

## リモート操作

### リモートの確認
```bash
# リモートリポジトリ一覧
git remote

# リモートリポジトリの詳細表示
git remote -v

# リモートの詳細情報
git remote show origin
```

### リモートの最新情報を取得
```bash
# リモートの情報を取得（ローカルにマージはしない）
git fetch origin

# 全てのリモートブランチを取得
git fetch --all

# 削除されたリモートブランチの参照を削除
git fetch --prune
git fetch -p

# リモートの変更を取得してマージ
git pull origin main

# rebaseしながらpull（履歴を綺麗に保つ）
git pull --rebase origin main
```

---

## 履歴の確認

### コミット履歴
```bash
# 基本的なログ表示
git log

# 1行で表示
git log --oneline

# グラフ表示
git log --graph --oneline

# 全ブランチのグラフ表示
git log --graph --oneline --all

# 詳細なグラフ表示
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --all

# 最新5件のみ表示
git log -5

# 特定のファイルの履歴
git log -- ファイル名

# 特定の作者のコミット
git log --author="名前"

# 日付範囲で絞り込み
git log --since="2026-01-01" --until="2026-01-17"
```

### 特定のコミットの確認
```bash
# コミットの詳細を表示
git show コミットハッシュ

# 特定のコミットの変更ファイル一覧
git show --name-only コミットハッシュ

# コミット間の差分
git diff コミット1 コミット2
```

### 作業履歴の確認
```bash
# HEADの移動履歴を表示
git reflog

# 特定のブランチのreflog
git reflog show feature-branch
```

---

## PRマージ後のクリーンアップ

### 標準的なクリーンアップ手順
```bash
# 1. mainブランチに切り替え
git checkout main

# 2. リモートの最新を取得してマージ
git pull origin main

# 3. マージ済みのローカルブランチを削除
git branch -d feature-branch

# 4. リモートの削除済みブランチの参照を整理
git fetch -p
```

### 一括クリーンアップ
```bash
# マージ済みのブランチを一覧表示（main以外）
git branch --merged | grep -v '\*\|main\|master'

# マージ済みのブランチを一括削除（main, master以外）
git branch --merged | grep -v '\*\|main\|master' | xargs -n 1 git branch -d
```

---

## よく使うシナリオ

### シナリオ1: 新機能を開発してPRを作成
```bash
# 1. mainの最新を取得
git checkout main
git pull origin main

# 2. 新しいブランチを作成
git checkout -b feature/new-feature

# 3. 作業してコミット
git add .
git commit -m "Add new feature"

# 4. リモートにプッシュ
git push -u origin feature/new-feature

# 5. GitHubでPRを作成（Webブラウザ）
```

### シナリオ2: 他の人のPRをローカルで確認
```bash
# 1. リモートの情報を取得
git fetch origin

# 2. PRのブランチをチェックアウト
git checkout -b review-branch origin/feature-branch

# 3. コードを確認・テスト

# 4. 元のブランチに戻る
git checkout main

# 5. 不要なら削除
git branch -d review-branch
```

### シナリオ3: mainの最新を自分のブランチに取り込む
```bash
# 方法1: merge（マージコミットが作成される）
git checkout feature-branch
git fetch origin
git merge origin/main

# 方法2: rebase（履歴を綺麗に保つ）
git checkout feature-branch
git fetch origin
git rebase origin/main

# コンフリクトが発生した場合
# ファイルを編集して解決後
git add .
git rebase --continue

# rebaseを中止する場合
git rebase --abort
```

### シナリオ4: 間違ったコミットを取り消す
```bash
# 直前のコミットを取り消す（変更は残す）
git reset --soft HEAD~1

# 直前のコミットを取り消す（変更もステージングも残す）
git reset HEAD~1

# 直前のコミットを完全に取り消す（変更も削除）
git reset --hard HEAD~1

# 特定���コミットを打ち消す新しいコミットを作成
git revert コミットハッシュ
```

### シナリオ5: 作業を一時的に退避
```bash
# 変更を退避
git stash

# メッセージ付きで退避
git stash save "作業中の機能"

# 退避した変更を一覧表示
git stash list

# 最新の退避を適用（stashは残る）
git stash apply

# 最新の退避を適用して削除
git stash pop

# 特定の退避を適用
git stash apply stash@{1}

# 退避を削除
git stash drop stash@{0}

# 全ての退避を削除
git stash clear
```

---

## トラブルシューティング

### コンフリクトの解決
```bash
# マージ中のコンフリクト
# 1. コンフリクトファイルを編集
# 2. 解決後
git add .
git commit

# rebase中のコンフリクト
# 1. コンフリクトファイルを編集
# 2. 解決後
git add .
git rebase --continue
```

### 間違ったブランチで作業してしまった場合
```bash
# 変更をstashに退避
git stash

# 正しいブランチに切り替え
git checkout correct-branch

# 変更を適用
git stash pop
```

### プッシュしてしまったコミットを修正
```bash
# ⚠️ 注意:  他の人が使っているブランチでは避ける

# 1. ローカルで修正
git reset --soft HEAD~1
# 修正作業
git add .
git commit -m "修正したコミット"

# 2. 強制プッシュ
git push --force-with-lease
```

### リモートとローカルの状態を完全に同期
```bash
# リモートの状態に完全に合わせる（ローカルの変更は破棄）
git fetch origin
git reset --hard origin/main
```

---

## 便利なエイリアス設定

`.gitconfig`に追加すると便利なエイリアス：

```bash
# グラフ表示
git config --global alias.graph "log --graph --oneline --all"

# 詳細なグラフ表示
git config --global alias. lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --all"

# ステータスを短く表示
git config --global alias. st "status -sb"

# マージ済みブランチを一括削除
git config --global alias.cleanup "! git branch --merged | grep -v '\\*\\|main\\|master' | xargs -n 1 git branch -d"

# 最新のmainを取得してrebase
git config --global alias.sync "!git fetch origin && git rebase origin/main"

# 使い方
git graph          # グラフ表示
git lg            # 詳細なグラフ表示
git st            # ステータス確認
git cleanup       # マージ済みブランチを一括削除
git sync          # mainの最新に同期
```

---

## 設定の確認と変更

```bash
# 現在の設定を確認
git config --list

# ユーザー名とメールアドレスを設定
git config --global user. name "Your Name"
git config --global user.email "your. email@example.com"

# デフォルトブランチ名を設定
git config --global init. defaultBranch main

# エディタを設定
git config --global core.editor "code --wait"

# 改行コードの自動変換設定（Windows）
git config --global core.autocrlf true

# 改行コードの自動変換設定（Mac/Linux）
git config --global core.autocrlf input
```

---

## 参考リンク

- [Git公式ドキュメント](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [Pro Git Book（日本語版）](https://git-scm.com/book/ja/v2)

---

**最終更新**:  2026-01-17