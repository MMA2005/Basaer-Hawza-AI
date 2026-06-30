# كتاب (Book)

مصدر معرفي مكتوب أو منشور رقمي يُستخدم في قاعدة المعرفة.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | المعرف الفريد مثل BOOK-0001 |
| title_ar | Title | Required | العنوان العربي |
| title_en | Text | Optional | العنوان الإنجليزي |
| short_title | Text | Optional | الاسم المختصر |
| author_id | Relation:Author | Required | المؤلف |
| primary_subject_id | Relation:Subject | Required | التخصص الرئيسي |
| secondary_subjects | MultiRelation:Subject | Optional | تخصصات فرعية |
| collection_id | Relation:Collection | Optional | السلسلة أو الموسوعة |
| publisher_id | Relation:Publisher | Optional | دار النشر |
| language | Select | Required | العربية، الفارسية، الإنجليزية... |
| source_rank | Select | Required | A+ / A / A- / B+ / B / C |
| reliability_note | Text | Optional | ملاحظة حول الاعتماد العلمي |
| file_url | URL | Optional | رابط الملف |
| official_url | URL | Optional | رابط المصدر الرسمي |
| ocr_quality | Select | Optional | ممتاز، جيد، متوسط، ضعيف، صورة فقط |
| volumes_count | Number | Optional | عدد المجلدات |
| pages_count | Number | Optional | عدد الصفحات |
| status | Status | Required | مخطط، مجموع، مرفوع، مراجع، معتمد |
| notes | Text | Optional | ملاحظات |

## العلاقات

- Author
- Subject
- Collection
- Publisher
- Website
- Concept
- Test