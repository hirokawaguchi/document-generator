# Universal Document Generator

汎用的なドキュメント生成スキル。対話を通じてユーザーの要件を明確化し、テンプレートに基づいて高品質なドキュメントを生成します。

## 対応プラットフォーム

- **ChatGPT GPTs** (主対応)
- **Claude Code / Claude Projects**
- その他のAIアシスタント

---

## ディレクトリ構成

```
universal-document-generator/
├── README.md                  # この説明ファイル
├── SKILL.md                   # スキル定義（メイン）
├── questions/
│   ├── clarification.md       # 要件明確化の質問テンプレート
│   └── confirmation.md        # 確認・承認の質問テンプレート
├── templates/
│   ├── proposal.md            # 提案書テンプレート
│   ├── proposal-vars.md       # 変数付き提案書
│   ├── report.md              # 報告書テンプレート
│   ├── report-vars.md         # 変数付き報告書
│   ├── meeting-summary.md     # 議事録テンプレート
│   ├── meeting-summary-vars.md # 変数付き議事録
│   ├── faq.md                 # FAQテンプレート
│   ├── faq-vars.md            # 変数付きFAQ
│   ├── operation-manual.md    # 業務マニュアルテンプレート
│   └── operation-manual-vars.md # 変数付き業務マニュアル
└── examples/
    └── batch-config-sample.json # バッチ生成設定のサンプル
```

---

## GPTs での使い方

### セットアップ手順

1. **GPT Builder を開く**
   - ChatGPTで「Explore GPTs」→「Create」または既存GPTを編集

2. **Instructions に SKILL.md の内容を貼り付け**
   - `SKILL.md` の全文をコピー
   - GPT Builderの「Instructions」欄に貼り付け

3. **Knowledge にテンプレートをアップロード**
   - `templates/` フォルダ内のファイルをすべてアップロード
   - `questions/` フォルダ内のファイルもアップロード

4. **Conversation starters を設定（任意）**
   ```
   - 提案書を作成したい
   - 報告書を書いてほしい
   - FAQを作って
   - 議事録を要約して
   - 業務マニュアルを作成したい
   ```

### GPTs設定例

#### Name
```
Document Generator
```

#### Description
```
対話を通じて要件を確認し、提案書・報告書・FAQ・議事録・業務マニュアルなどを生成するアシスタント
```

#### Instructions（要約版）
`SKILL.md` の全文を貼り付けてください。文字数制限がある場合は以下の優先順位で含めてください：

1. 「対話フロー」セクション（必須）
2. 「テンプレート」セクション
3. 「重要な原則」セクション

### GPTsでの動作イメージ

```
ユーザー: 提案書を作成して

GPT: ドキュメント作成を承りました。いくつか確認させてください。

1. **目的**: このドキュメントの目的は何ですか？
2. **対象読者**: 誰が読むドキュメントですか？
3. **参照資料**: 参考にしたい既存資料はありますか？

ユーザー: 新システム導入の提案で、経営層向けです。過去の提案書を参考にしたい。

GPT: 承知しました。以下の構成でよいですか？
1. エグゼクティブサマリー
2. 背景・目的
...
```

---

## Claude Code / Claude Projects での使い方

### Claude Projects

1. **新規プロジェクトを作成**
2. **Project Knowledge に追加**
   - `SKILL.md` をアップロード
   - `templates/` と `questions/` のファイルをアップロード
3. **Custom Instructions に以下を追加**
   ```
   ドキュメント作成の依頼があった場合は、Project Knowledge内の
   SKILL.mdに従って対話的に進めてください。
   ```

### Claude Code（Cursor / VS Code）

1. **ワークスペースにスキルを配置**
   - このディレクトリをプロジェクトにコピー
   
2. **AGENTS.md や .cursor/rules に追記**
   ```markdown
   ## ドキュメント生成
   
   ドキュメント作成の依頼があった場合は、
   `universal-document-generator/SKILL.md` を参照して
   対話的に進めてください。
   ```

---

## テンプレートの種類

| テンプレート | 用途 | 変数版 |
|-------------|------|--------|
| `proposal.md` | 提案書・企画書 | `proposal-vars.md` |
| `report.md` | 報告書・レポート | `report-vars.md` |
| `meeting-summary.md` | 議事録・会議要約 | `meeting-summary-vars.md` |
| `faq.md` | FAQ・Q&A | `faq-vars.md` |
| `operation-manual.md` | 業務マニュアル・作業手順書 | `operation-manual-vars.md` |

### 変数テンプレートの書式

```markdown
# {{title:デフォルト値}} 提案書

**作成日**: {{TODAY}}
**作成者**: {{author:未設定}}
```

| 変数 | 説明 |
|------|------|
| `{{変数名}}` | 必須変数 |
| `{{変数名:デフォルト値}}` | デフォルト値付き |
| `{{TODAY}}` | 今日の日付 |
| `{{NOW}}` | 現在日時 |

---

## カスタマイズ

### テンプレートの追加

1. `templates/` に新しいテンプレートファイルを作成
2. `SKILL.md` のテンプレート一覧を更新
3. GPTsの場合は Knowledge にアップロード

### 質問テンプレートの追加

新しいドキュメントタイプ用の質問を `questions/clarification.md` に追加：

```markdown
### [新しいタイプ]の場合

\```
[タイプ名]作成ですね。追加で確認させてください。

- **質問1**: ...
- **質問2**: ...
\```
```

---

## ライセンス

MIT License
