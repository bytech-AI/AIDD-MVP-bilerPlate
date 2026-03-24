# GASボイラープレート利用ガイド

AI駆動開発（AIDD）でGASプロジェクトを効率的に進めるためのテンプレートリポジトリ。
Claude Code / Cursor / Copilot / Cline 等で利用できる。

## クイックスタート

### 1. テンプレートから新規プロジェクトを作成

```bash
./init.sh my-gas-app
cd my-gas-app
```

> `init.sh` はボイラープレートのファイルをコピーし、Git履歴をリセットして
> 新規リポジトリとして初期化します。GitHub に private リポジトリを作成し、プッシュまで自動で行います。
>
> **前提:** `gh`（GitHub CLI）と `clasp` がインストール済みであること。

### 2. clasp でGASプロジェクトを紐付け

```bash
clasp login              # 未ログインの場合
clasp create --type sheets --rootDir src  # 新規作成
# または
clasp clone <scriptId> --rootDir src      # 既存スクリプト
```

### 3. SPEC.md を書く（15〜30分）

`docs/SPEC.md` を開き、以下を埋める:

- 目的（1行）
- 使用するGASサービス / UI形態 / デプロイ形態
- トリガー（onOpen / onEdit / doPost / 時間主導等）
- コア機能（3〜5個）
- Script Properties 一覧
- やらないこと
- 完了の定義

**これが最も重要なステップ。** SPEC.md がないまま実装を始めてはいけない。

### 4. AIエージェントに投げる

#### Claude Code（CLI）の場合

```
docs/SPEC.md と CLAUDE.md を読んでください。
読み終えたら、まずプランモードで以下を確認してください：
1. 実装する機能の一覧と順序
2. 必要なファイルの構成
3. 懸念点があれば指摘
承認後、実装を開始してください。
```

#### Cursor / Copilot / Cline 等の場合

1. `CLAUDE.md` をそのツールのルールファイルとして読み込ませる
2. `docs/SPEC.md` と `CLAUDE.md` を読ませてから実装を指示する
3. `.claude/rules/` 配下のルールも適宜参照させる

## テンプレートの構成

```
my-gas-app/
├── CLAUDE.md                    ← AIエージェントへの実装ルール
├── docs/
│   └── SPEC.md                  ← 仕様（GASサービス・トリガー・機能を定義）
├── src/                         ← clasp pull/push 対象（.gs ファイル）
├── .claude/
│   ├── settings.json            ← 権限設定（Claude Code CLI 用ガードレール）
│   ├── rules/                   ← 詳細ルール（コーディング規約）
│   └── agents/                  ← 専門サブエージェント（レビュー）
├── .github/
│   ├── ISSUE_TEMPLATE/          ← イシューテンプレート（初期/機能/バグ）
│   └── pull_request_template.md
├── .claspignore                 ← clasp push 時の除外設定
├── .env.example                 ← Script Properties の一覧管理用
├── .gitignore
└── README.md
```

## 開発フロー

```
SPEC.md を書く
  ↓
AIエージェントに投げる（プランモードで設計確認）
  ↓
実装 → debug_ 関数で動作確認 → clasp push
  ↓
PR作成 → 人間がレビュー → マージ
  ↓
次の機能へ（イシュー単位で繰り返す）
```

## 核心ルール

1. **SPEC.md なしで実装を始めない**
2. **仕様にない機能を先取りしない**
3. **main への直接プッシュ禁止（必ずPR経由）**
4. **Script Properties の値をハードコードしない**
