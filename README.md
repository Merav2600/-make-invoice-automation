# -make-invoice-automation
Gmail → AI → Data Store invoice classifier (Make blueprint)

## מסמכי תכנון
| מסמך | תוכן |
|---|---|
| [SPEC.md](SPEC.md) | אפיון הסוכן: אופן פעולה, הנחיות (Prompt), סכמת JSON, כלים וניהול זיכרון |
| [Architecture.md](Architecture.md) | ארכיטקטורה: טריגרים, זרימת מידע, בסיס נתונים, דשבורד ויעדי פלט |
| [AGENT_CONFIG.md](AGENT_CONFIG.md) | קונפיגורציית הסוכן: מודל, רמת מאמץ, הנחיות (פרומפט), כלים, טריגר ופרמטרים |
| [Invoice Classifier.blueprint.json](Invoice%20Classifier.blueprint.json) | תרחיש Make הקיים (אב-טיפוס) |

## הדגמה: הסוכן רץ ב-Make
![הקנבס ב-Make](screenshots/01-make-canvas.png)

תוצאות ההרצה על 5 מיילי בדיקה (פירוט ב-[SPEC.md, סעיף 18](SPEC.md#18-יישום-בפועל-ותוצאות-בדיקה)):

![תוצאות בגיליון](screenshots/02-sheet-results.png)

מייל ההתראה שנשלח לבודק/ת עבור הקבלה שעברה את סף הסכום (בקרה אנושית):

![מייל התראה](screenshots/03-review-alert-email.png)
