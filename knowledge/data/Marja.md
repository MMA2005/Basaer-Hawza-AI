# مرجع تقليد (Marja)

كيان خاص بمن تصدّى للمرجعية أو له رسالة عملية معروفة.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | MARJ-0001 |
| display_name | Title | Required | الاسم المشهور |
| author_id | Relation:Author | Required | العالم المرتبط |
| status | Status | Required | حي، متوفى |
| resalah_books | MultiRelation:Book | Optional | الرسالة العملية |
| istifta_books | MultiRelation:Book | Optional | الاستفتاءات |
| official_site | URL | Optional | الموقع الرسمي |
| office_contact | Text | Optional | معلومات المكتب |
| residence_city_id | Relation:City | Optional | مدينة الإقامة |
| notes | Text | Optional | ملاحظات |

## العلاقات

- Author
- Book
- City
- Website
- Fatwa