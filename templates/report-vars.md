---
name: report-vars
description: 変数付き報告書テンプレート
category: report
---

# {{title:報告書タイトル}}

**報告日**: {{TODAY}}  
**報告者**: {{author:未設定}}  
**対象期間**: {{period_start:開始日}} 〜 {{period_end:終了日}}

---

## 1. 概要

{{summary:報告内容の要約を記載してください。}}

## 2. 背景・目的

{{background:この報告の背景と目的を記載してください。}}

## 3. 報告内容

### 3.1 {{section1_title:項目1}}

{{section1_content:詳細内容を記載してください。}}

### 3.2 {{section2_title:項目2}}

{{section2_content:詳細内容を記載してください。}}

### 3.3 {{section3_title:項目3}}

{{section3_content:詳細内容を記載してください。}}

## 4. 分析・考察

{{analysis:データの解釈や傾向分析を記載してください。}}

## 5. 課題・問題点

| 課題 | 影響 | 優先度 |
|------|------|--------|
| {{issue1:課題1}} | {{issue1_impact:影響}} | {{issue1_priority:中}} |
| {{issue2:課題2}} | {{issue2_impact:影響}} | {{issue2_priority:低}} |

## 6. 提言・推奨事項

{{recommendations:次のアクションや改善提案を記載してください。}}

## 7. 今後の予定

{{next_plan:次回報告予定やフォローアップ事項を記載してください。}}

---

**参照資料**
{{references:- 参照資料があれば記載}}

---
**機密性**: {{confidentiality:internal}}
