# عالم / مؤلف (Author)

شخصية علمية مرتبطة بمؤلفات أو آراء أو مدرسة علمية.

## الحقول
| Field | Type | Required | Notes |
|---|---|---|---|
| id | Text | Required | AUTH-0001 |
| full_name_ar | Title | Required | الاسم الكامل |
| short_name_ar | Text | Optional | الاسم المختصر |
| kunya | Text | Optional | الكنية |
| laqab | Text | Optional | اللقب |
| name_en | Text | Optional | الاسم بالإنجليزية |
| name_fa | Text | Optional | الاسم بالفارسية |
| birth_year | Text | Optional | سنة الولادة |
| death_year | Text | Optional | سنة الوفاة |
| century_hijri | Select | Optional | القرن الهجري |
| country_id | Relation:Country | Optional | البلد |
| city_id | Relation:City | Optional | المدينة |
| seminary_id | Relation:Seminary | Optional | الحوزة |
| school_affiliation | Select | Required | إمامي، مقارن، غير ذلك |
| specializations | MultiSelect | Optional | فقه، أصول، حديث... |
| is_marja | Checkbox | Required | هل هو مرجع تقليد؟ |
| status | Status | Required | حي، متوفى، غير محقق |
| official_url | URL | Optional | الموقع الرسمي |
| bio | Text | Optional | نبذة |
| notes | Text | Optional | ملاحظات |

## العلاقات

- Book
- Marja
- Seminary
- Country
- City