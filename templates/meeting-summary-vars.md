---
name: meeting-summary-vars
description: 変数付き議事録・会議要約テンプレート
category: meeting
---

# {{meeting_name:会議名}} 議事録

**日時**: {{meeting_date:YYYY-MM-DD}} {{start_time:HH:MM}} - {{end_time:HH:MM}}  
**場所**: {{location:オンライン}}  
**参加者**: {{participants:参加者名}}  
**記録者**: {{recorder:記録者名}}  

---

## 1. アジェンダ

1. {{agenda1:議題1}}
2. {{agenda2:議題2}}
3. {{agenda3:議題3}}

## 2. 議事内容

### 2.1 {{agenda1}}

**概要**: 
{{topic1_summary:議論の要点を記載}}

**決定事項**:
{{topic1_decisions:- 決定事項を記載}}

**議論のポイント**:
{{topic1_discussion:- 主要な意見を記載}}

---

### 2.2 {{agenda2}}

**概要**: 
{{topic2_summary:議論の要点を記載}}

**決定事項**:
{{topic2_decisions:- 決定事項を記載}}

**議論のポイント**:
{{topic2_discussion:- 主要な意見を記載}}

---

### 2.3 {{agenda3}}

**概要**: 
{{topic3_summary:議論の要点を記載}}

**決定事項**:
{{topic3_decisions:- なし（継続検討）}}

**議論のポイント**:
{{topic3_discussion:- 主要な意見を記載}}

---

## 3. アクションアイテム

| No | 内容 | 担当者 | 期限 | 状態 |
|----|------|--------|------|------|
| 1 | {{action1:アクション1}} | {{action1_owner:担当者}} | {{action1_due:期限}} | {{action1_status:未着手}} |
| 2 | {{action2:アクション2}} | {{action2_owner:担当者}} | {{action2_due:期限}} | {{action2_status:未着手}} |
| 3 | {{action3:アクション3}} | {{action3_owner:担当者}} | {{action3_due:期限}} | {{action3_status:未着手}} |

## 4. 次回予定

- **日時**: {{next_meeting_date:YYYY-MM-DD}} {{next_meeting_time:HH:MM}}
- **議題（予定）**:
  - {{next_agenda1:次回議題1}}
  - {{next_agenda2:次回議題2}}

## 5. 備考

{{notes:その他の注意事項や補足情報}}

---

## 参照資料

{{references:- 会議資料があれば記載}}

---
**機密性**: {{confidentiality:internal}}
