# [プロジェクト名]

<!-- このREADMEはボイラープレートの雛形です。プロジェクト開始時に書き換えてください。 -->

## 概要

（何をするGASツールか1〜2行で）

## セットアップ

```bash
git clone <repository-url>
cd <project-name>
clasp login
clasp clone <scriptId> --rootDir src
```

## 開発

```bash
clasp push          # GASにプッシュ
clasp pull          # GASからプル
clasp open          # スクリプトエディタを開く
clasp logs          # 実行ログを確認
```

## Script Properties

GAS スクリプトエディタ > プロジェクトの設定 > スクリプトプロパティ で設定する。
一覧は [.env.example](.env.example) を参照。

## 技術スタック

詳細は [docs/SPEC.md](docs/SPEC.md) を参照。
