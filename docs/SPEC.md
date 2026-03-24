# [プロジェクト名] 仕様

作成日: YYYY-MM-DD
バージョン: 0.1

## 目的（1行で書く）
○○ができる GAS ツールを作る

## 対象ユーザー
- 誰が使うか（1〜2行）

## 技術スタック
- ランタイム: Google Apps Script (V8)
- 使用するGASサービス: （例: SpreadsheetApp / DriveApp / GmailApp / UrlFetchApp）
- UI: （例: サイドバー / ダイアログ / Webアプリ / アドオン / なし）
- 外部API: （例: Slack Webhook / OpenAI API / なし）
- デプロイ形態: （例: スプレッドシートバインド / スタンドアロン / Webアプリ / ライブラリ）

## トリガー
- （例: onOpen でメニュー追加）
- （例: onEdit で自動計算）
- （例: doPost で Webhook 受信）
- （例: 時間主導トリガーで毎日9時に実行）

## コア機能（3〜5個まで）
1. ○○ができる
2. ○○を表示する
3. ○○を保存する

## Script Properties（環境変数に相当）
- SLACK_WEBHOOK_URL: Slack通知先
- API_KEY: 外部APIキー

## ブランチ構成
<!-- どちらかを選んで残す -->
- パターン A: main（本番）+ develop（検証）
- パターン B: main のみ

## やらないこと（スコープ外）
- ○○は v2 以降
- ○○は対象外

## 完了の定義
- [ ] コア機能が手動テストで動作確認済み
- [ ] debug_ 関数でトリガー関数の動作確認ができる
- [ ] Script Properties の一覧が .env.example に記載されている
- [ ] clasp push でデプロイできる
