# [プロジェクト名]

## 最初に必ず読むファイル
- 仕様: docs/SPEC.md

## 技術スタック
- Google Apps Script (V8)
- ローカル開発: clasp（push / pull）
- 詳細は docs/SPEC.md を参照

## 開発ルール
1. 実装前に必ずプランモードで設計を確認すること
2. 1ファイル1責務を守ること。200行を超えたら分割する
3. エラーハンドリングを必ず実装する（握りつぶし禁止）
4. SPEC.md にない機能の先取り実装禁止
5. GAS組み込みサービスの呼び出しはラッパー関数経由にする
   （ログ挿入やエラーハンドリングを一元化するため）
6. Logger.log によるデバッグ出力はコミット前に削除する

## 禁止事項
- 仕様外機能の実装
- main への直接プッシュ
- Script Properties の値をコードにハードコード
- .env ファイルの内容をコードに記載

## 基本コマンド
```bash
clasp push          # GASにプッシュ
clasp pull          # GASからプル
clasp open          # スクリプトエディタを開く
clasp logs          # 実行ログを確認
```

## デバッグ
doPost() / doGet() / onEdit() 等のトリガー関数はGASエディタから直接実行できない。
`debug_` プレフィックスのシミュレーション関数を作成し、GASエディタ上で実行してテストする。

```javascript
// 例: debug_doPost() を作成し、モックイベントで doPost() を呼ぶ
function debug_doPost() {
  var mockEvent = {
    postData: {
      contents: JSON.stringify({ key: "value" }),
      type: "application/json"
    },
    parameter: {}
  };
  var result = doPost(mockEvent);
  Logger.log("doPost result: %s", JSON.stringify(result));
}
```

## 詳細ルール
詳細は .claude/rules/ を参照すること。
