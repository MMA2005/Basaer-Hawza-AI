# آية (Verse)

آية قرآنية مرتبطة بالمفاهيم والتفاسير والروايات.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | AYA-0001 |
| surah | Select | Required | اسم السورة |
| ayah_number | Number | Required | رقم الآية |
| text_ar | Title | Required | نص الآية |
| concept_ids | MultiRelation:Concept | Optional | المفاهيم |
| tafsir_links | MultiRelation:Book | Optional | مصادر التفسير |
| notes | Text | Optional | ملاحظات |

## العلاقات

- Concept
- Book
- Hadith