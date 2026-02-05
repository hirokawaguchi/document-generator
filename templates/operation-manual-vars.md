---
name: operation-manual-vars
description: 変数付き業務マニュアルテンプレート
category: manual
---

# {{business_name:業務名}} マニュアル

**文書番号**: {{doc_number:DOC-XXXX}}  
**版数**: {{version:1.0}}  
**作成日**: {{TODAY}}  
**最終更新**: {{TODAY}}  
**作成者**: {{author:未設定}}  
**承認者**: {{approver:未設定}}  

---

## 1. 目的

{{purpose:本マニュアルは、対象業務の標準的な処理手順を定め、業務の品質確保と効率化を図ることを目的とします。}}

## 2. 適用範囲

### 2.1 対象業務
{{target_business:- 対象となる業務の範囲を記載}}

### 2.2 対象者
{{target_users:- このマニュアルを使用する担当者を記載}}

### 2.3 適用開始日
{{effective_date:YYYY-MM-DD}}

## 3. 用語定義

| 用語 | 定義 |
|------|------|
| {{term1:用語1}} | {{term1_def:定義1}} |
| {{term2:用語2}} | {{term2_def:定義2}} |
| {{term3:用語3}} | {{term3_def:定義3}} |

## 4. 業務フロー

### 4.1 全体フロー

{{flow_overview:```
[開始] → [手順1] → [手順2] → [判断] → [手順3] → [終了]
```}}

### 4.2 フロー説明

{{flow_description:業務フローの概要説明を記載してください。}}

## 5. 処理手順

### 5.1 {{step1_name:手順1}}

**目的**: {{step1_purpose:この手順の目的}}

**担当**: {{step1_person:担当者/部署}}

**所要時間**: {{step1_time:目安時間}}

**手順**:

{{step1_detail:1. 操作1
2. 操作2
3. 操作3}}

**完了条件**: {{step1_complete:この手順が完了したと判断する条件}}

---

### 5.2 {{step2_name:手順2}}

**目的**: {{step2_purpose:この手順の目的}}

**担当**: {{step2_person:担当者/部署}}

**所要時間**: {{step2_time:目安時間}}

**手順**:

{{step2_detail:1. 操作1
2. 操作2
3. 操作3}}

**完了条件**: {{step2_complete:この手順が完了したと判断する条件}}

---

### 5.3 {{step3_name:手順3}}

**目的**: {{step3_purpose:この手順の目的}}

**担当**: {{step3_person:担当者/部署}}

**所要時間**: {{step3_time:目安時間}}

**手順**:

{{step3_detail:1. 操作1
2. 操作2
3. 操作3}}

**完了条件**: {{step3_complete:この手順が完了したと判断する条件}}

---

## 6. 例外処理

### 6.1 {{exception1_name:例外ケース1}}

**発生条件**: {{exception1_condition:どのような場合に発生するか}}

**対応手順**:
{{exception1_action:1. 対応1
2. 対応2
3. エスカレーション先に連絡}}

### 6.2 {{exception2_name:例外ケース2}}

**発生条件**: {{exception2_condition:どのような場合に発生するか}}

**対応手順**:
{{exception2_action:1. 対応1
2. 対応2}}

## 7. 注意事項

### 7.1 セキュリティ上の注意
{{security_notes:- セキュリティに関する注意事項を記載}}

### 7.2 品質上の注意
{{quality_notes:- 品質に関する注意事項を記載}}

### 7.3 よくある間違い
{{common_mistakes:- よくある間違いと正しい対応を記載}}

## 8. 関連文書

| 文書名 | 文書番号 | 備考 |
|--------|----------|------|
| {{related_doc1:関連文書1}} | {{related_doc1_number:DOC-XXXX}} | {{related_doc1_note:参照する場面}} |
| {{related_doc2:関連文書2}} | {{related_doc2_number:DOC-XXXX}} | {{related_doc2_note:参照する場面}} |

## 9. 問い合わせ先

| 内容 | 担当 | 連絡先 |
|------|------|--------|
| 業務に関する質問 | {{contact_business:担当者}} | {{contact_business_info:連絡先}} |
| システムに関する質問 | {{contact_system:担当者}} | {{contact_system_info:連絡先}} |
| マニュアルの改訂依頼 | {{contact_revision:担当者}} | {{contact_revision_info:連絡先}} |

## 10. 改訂履歴

| 版数 | 改訂日 | 改訂者 | 改訂内容 |
|------|--------|--------|----------|
| {{version}} | {{TODAY}} | {{author}} | {{revision_note:初版作成}} |

---
**機密性**: {{confidentiality:internal}}
