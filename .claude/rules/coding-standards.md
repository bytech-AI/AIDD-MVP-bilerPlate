# GAS コーディング規約

## 命名規則
- 変数・関数: camelCase
- 定数: UPPER_SNAKE_CASE
- ファイル名: kebab-case（例: spreadsheet-utils.gs）
- デバッグ関数: `debug_` プレフィックス（例: debug_doPost）

## ファイル構成
- 1ファイル1責務。200行を超えたら分割する
- トリガー関数（doPost/doGet/onOpen/onEdit等）は main.gs に集約し、薄く保つ
  実ロジックは別ファイルの関数に委譲する
- 機能ごとにファイルを分ける（例: spreadsheet-utils.gs, slack-notifier.gs）
- デバッグ関数は debug.gs にまとめる

### 大規模化時の構成例
```
src/
├── main.gs              # トリガー関数のみ（薄いエントリ）
├── config.gs            # Script Properties ヘルパー
├── spreadsheet-utils.gs # SpreadsheetApp ラッパー
├── fetch-utils.gs       # UrlFetchApp ラッパー
├── feature-xxx.gs       # 機能別ファイル
└── debug.gs             # デバッグ関数
```

## GAS固有ルール
- GAS組み込みサービス（SpreadsheetApp等）は直接呼ばず、
  薄いラッパー関数を作る（ログ挿入・エラーハンドリング一元化のため）
- Script Properties はヘルパー関数経由でアクセスする
  （未設定時にわかりやすいエラーを投げるため）
- UrlFetchApp の呼び出しは必ずエラーハンドリングする
  （レスポンスコード確認必須）

## エラーハンドリング
- 空の catch 禁止
- トリガー関数のトップレベルで try/catch し、
  失敗時はメール通知 or スプレッドシートにログ出力する
- Logger.log はデバッグ専用。本番ログは別の手段で永続化する

## デバッグ関数の規約
- 関数名は `debug_` プレフィックスで統一
- GASエディタのドロップダウンから選択して実行する前提
- モックイベントを作成して本番関数を呼び出すパターンで書く
- 本番データを壊さないよう注意書きをコメントで残す

## コメント
- コメントは「なぜ」を書く。「何を」はコードから読める
- マジックナンバー禁止。定数として定義する

## Git
- コミットメッセージは Conventional Commits 形式
  （feat / fix / refactor / docs / chore）
- 1コミット1変更。複数の変更を混ぜない

## ブランチ戦略
SPEC.md の「ブランチ構成」欄で、develop ブランチを使うか決める。

### パターン A: main + develop（検証環境がある場合）
- `main`: 本番環境。常にデプロイ可能な状態を保つ。直接プッシュ禁止
- `develop`: 検証環境。動作確認はここで行う。軽微な修正は直接コミットしてよい
- `feat/<機能名>`: 新機能の開発ブランチ（develop から切る）

#### フロー
1. develop から feat ブランチを切る
2. 実装 → PR作成 → develop にマージ
3. develop で動作確認 → 問題なければ develop → main にPRを作成してマージ
4. 軽微なバグ修正は develop に直接コミットしてよい

### パターン B: main のみ（小規模 / 検証環境なし）
- `main`: 本番相当。直接プッシュ禁止
- `feat/<機能名>`: 新機能の開発ブランチ（main から切る）

#### フロー
1. main から feat ブランチを切る
2. 実装 → PR作成 → main にマージ
3. マージ後はブランチを削除する
