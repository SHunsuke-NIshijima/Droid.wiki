# droid exec の使い方

### 対話モード
droid exec

インタラクティブに会話しながら作業を進めます。

### コマンドモード
droid exec "やりたいことを指示"

単一のタスクを実行して終了します。

## コマンドラインパラメータ一覧（完全版）

| パラメータ | 説明 | 使用例 |
|-----------|------|--------|
| --prompt | DROIDへの指示内容 | droid exec --prompt "ファイル一覧を表示" |
| --model | 使用するAIモデル | droid exec --model claude-sonnet-4-20250514 |
| --working-directory | 作業ディレクトリを指定 | droid exec --working-directory /path/to/dir |
| --cwd | 作業ディレクトリを指定（短縮形） | droid exec --cwd /path/to/dir |
| --reference-paths | 参照ファイル/フォルダパス（複数指定可） | droid exec --reference-paths src/ docs/ |
| --auto-approve | ファイル変更を自動承認 | droid exec --auto-approve |
| --yolo | 高リスク操作も含めすべて自動承認 | droid exec --yolo |
| --yolo-low | 低リスク操作のみ自動承認 | droid exec --yolo-low |
| --yolo-medium | 中リスク以下の操作を自動承認 | droid exec --yolo-medium |
| --auto | 自動化レベルの指定（low, medium, high） | droid exec --auto high |
| --output-format | 出力形式の指定（text, json, stream-json） | droid exec --output-format stream-json |
| --print | 結果を標準出力に表示 | droid exec --print |
| --output-file | 結果をファイルに出力 | droid exec --output-file result. txt |
| --no-git-context | gitコンテキストを無効化 | droid exec --no-git-context |
| --context-limit | コンテキストトークン制限 | droid exec --context-limit 100000 |
| --droid | カスタムドロイド設定を使用 | droid exec --droid custom-droid |
| --task | 事前定義タスクを実行 | droid exec --task test |
| --mcp-server | MCPサーバーを追加 | droid exec --mcp-server "npx @anthropic/mcp-server-xxx" |
| --spec | 仕様モードで実行（計画立案のみ） | droid exec --spec |

## 実用例

### ファイル操作
droid exec --prompt "このフォルダ内のファイル一覧を表示して"

### コード作成
droid exec --prompt "PythonでHello Worldを出力するスクリプトを作成" --cwd ./scripts

### 参照パスを指定してコード分析
droid exec --prompt "このコードをレビューして" --reference-paths src/main.py docs/

### 自動承認で実行
droid exec --prompt "テストを実行して" --auto-approve

### YOLOモードで自動実行
droid exec --prompt "utils. jsをリファクタリングして" --yolo

### 特定のモデルを使用
droid exec --model claude-sonnet-4-20250514 --prompt "コードレビューして"

### 出力をファイルに保存
droid exec --prompt "プロジェクトの概要を作成" --output-file summary.txt

### 仕様モードで計画立案
droid exec --prompt "新機能を設計して" --spec

### MCPサーバー連携
droid exec --prompt "Webページの情報を取得して" --mcp-server "npx @anthropic/mcp-server-puppeteer"

## 自動承認オプションの比較

| オプション | リスクレベル | 説明 |
|-----------|------------|------|
| --auto-approve | 基本的な自動承認 | ファイル変更を自動承認 |
| --yolo-low | 低リスクのみ | 低リスク操作のみ自動承認 |
| --yolo-medium | 中リスク以下 | 中リスク以下の操作を自動承認 |
| --yolo | すべて | 高リスク操作も含めすべて自動承認 |
| --auto low | GUI用：低 | 各アクションで確認を求める |
| --auto medium | GUI用：中 | 一部のアクションは自動実行 |
| --auto high | GUI用：高 | ほとんどのアクションを自動実行 |

注意: --yoloオプションは強力ですが、予期しない変更が発生する可能性があります。Gitリポジトリで使用し、変更をレビューすることをお勧めします。

## 出力形式（--output-format）

| 形式 | 説明 | 用途 |
|------|------|------|
| text | プレーンテキスト形式 | 通常の出力 |
| json | JSON形式 | プログラムでの処理用 |
| stream-json | ストリーミングJSON形式 | リアルタイム進捗表示用 |

## 利用可能なAIモデル

| モデル名 | 説明 |
|---------|------|
| claude-opus-4-5-20251101 | 最高性能モ��ル |
| claude-sonnet-4-20250514 | バランス型（推奨） |
| claude-sonnet-4-5-20241022 | 旧Sonnetバージョン |
| claude-haiku-4-20250116 | 高速軽量モデル |

## カスタムドロイドの使用

. factory/droids/ディレクトリにカスタム設定を作成：

droid exec --droid gui-developer --prompt "GUIコンポーネントを作成"

## ログ出力

実行するたびにlogsフォルダにログファイルが自動生成されます。

### ログファイル名の形式
droid_YYYYMMDD_HHMMSS.log

### ログに含まれる内容
- 実行日時
- プロンプト内容
- 作業ディレクトリ
- 使用モデル
- DROIDの検討過程（思考プロセス）
- 実行結果
- 完了時刻

## スラッシュコマンド（対話モード用）

対話モード中に / を入力すると使用できるコマンド：

| コマンド | 説明 |
|---------|------|
| /help | ヘルプを表示 |
| /clear | 会話履歴をクリア |
| /compact | 会話を要約してコンテキストを圧縮 |
| /status | 現在のセッション状態を表示 |
| /model | 使用するAIモデルを変更 |
| /mcp | MCPサーバーの管理 |
| /memory | メモリ（記憶）の管理 |
| /config | 設定の表示・変更 |
| /permissions | 権限設定の管理 |
| /diff | 変更差分を表示 |
| /undo | 直前の変更を取り消し |
| /hooks | フックの管理 |
| /pr-comments | PRコメントの取得 |
| /init | プロジェクト初期化 |
| /review | コードレビュー |
| /bug | バグレポートを送信 |
| /login | ログイン |
| /logout | ログアウト |
| /quit または /exit | DROIDを終了 |

## 注意事項

- --cwdを指定しない場合、カレントディレクトリが作業ディレクトリとなります
- --yoloや--auto highを使用する場合は、実行内容に注意してください
- ログファイルには機密情報が含まれる可能性があるため、取り扱いに注意してください
- --reference-pathsは複数のパスをスペース区切りで指定できます
- MCPサーバーを使用する場合は、事前にサーバーのセットアップが必要です

## 参考リンク

- Factory. ai DROID 公式ドキュメント:  https://docs.factory.ai/cli/droid-exec/overview
- プロジェクトリポジトリ: https://github.com/SHunsuke-NIshijima/Droid