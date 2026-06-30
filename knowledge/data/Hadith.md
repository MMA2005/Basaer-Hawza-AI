# رواية (Hadith)

نص روائي مع مصدره وسنده ودرجة اعتباره عند الإمكان.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | HAD-0001 |
| matn_ar | Title | Required | متن الرواية |
| source_book_id | Relation:Book | Required | المصدر |
| citation_text | Text | Required | الجزء/الصفحة/رقم الحديث |
| sanad_text | Text | Optional | السند |
| grade | Select | Optional | صحيح، موثق، حسن، ضعيف، مرسل، غير محقق |
| concept_ids | MultiRelation:Concept | Optional | المفاهيم المرتبطة |
| notes | Text | Optional | ملاحظات |

## العلاقات

- Book
- Concept
- Narrator