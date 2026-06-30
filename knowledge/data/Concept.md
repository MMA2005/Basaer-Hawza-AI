# مفهوم معرفي (Concept)

موضوع أو مسألة أو مصطلح مركزي في العلوم الإسلامية.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | CON-0001 |
| name_ar | Title | Required | اسم المفهوم |
| name_en | Text | Optional | الاسم الإنجليزي |
| primary_subject_id | Relation:Subject | Required | العلم الأساسي |
| parent_concept_id | Relation:Concept | Optional | المفهوم الأعلى |
| definition | Text | Optional | تعريف محرر |
| definition_status | Status | Required | مسودة، مراجع، معتمد |
| keywords | MultiSelect | Optional | كلمات مفتاحية |
| notes | Text | Optional | ملاحظات |

## العلاقات

- Subject
- Concept
- Book
- Verse
- Hadith
- PromptModule
- Test