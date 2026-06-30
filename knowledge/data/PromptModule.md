# وحدة برومبت (PromptModule)

جزء مستقل من عقل المنصة، مثل الفقه أو الحديث أو التوثيق.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | PROMPT-0001 |
| module_name | Title | Required | اسم الوحدة |
| purpose | Text | Required | الغرض |
| depends_on | MultiRelation:PromptModule | Optional | اعتمادات |
| related_concepts | MultiRelation:Concept | Optional | مفاهيم مرتبطة |
| status | Status | Required | مسودة، قيد المراجعة، معتمد |
| version | Text | Required | v0.1 |
| content_file | Text | Optional | مسار الملف |

## العلاقات

- Concept
- Test
- Feature