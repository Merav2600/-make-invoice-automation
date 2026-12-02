# Architecture: מערכת סוכן החשבוניות

| שדה | ערך |
|---|---|
| מסמך | ארכיטקטורת מערכת, טריגרים וזרימת מידע |
| מסמך משלים | [SPEC.md](SPEC.md): אפיון הסוכן, ההנחיות, סכמת ה-JSON ורשימת ההחלטות (סעיף 16) |
| פלטפורמה מרכזית | Make (אב-טיפוס קיים: `Invoice Classifier.blueprint.json`) |
| מודל AI | **Make AI Agent** עם Anthropic Claude: סוכן שבוחר כלים (סעיף 5.2) |
| בסיס נתונים (שלב 1) | **Google Sheets בלבד**: גיליון `Invoices DB` (החלטה D8) |
| גרסה | 0.3: נוסף תיאור המערכת כפי שנבנתה בפועל (סעיף 15) |

---

## תוכן עניינים
1. [תמונת על](#1-תמונת-על)
2. [מה מפעיל את הסוכן (טריגרים)](#2-מה-מפעיל-את-הסוכן-טריגרים)
3. [תרשים זרימת המידע המלא](#3-תרשים-זרימת-המידע-המלא)
4. [רכיבי המערכת](#4-רכיבי-המערכת)
5. [תרחישי Make](#5-תרחישי-make)
6. [רצף הרצה: מקרה בודד](#6-רצף-הרצה-מקרה-בודד)
7. [בסיס הנתונים (Google Sheets)](#7-בסיס-הנתונים-google-sheets)
8. [מחזור החיים של רשומה (סטטוסים)](#8-מחזור-החיים-של-רשומה-סטטוסים)
9. [מה עושים עם הפלט](#9-מה-עושים-עם-הפלט)
10. [הדשבורד](#10-הדשבורד)
11. [טיפול בשגיאות](#11-טיפול-בשגיאות)
12. [Make לעומת Anthropic: השוואת פלטפורמות](#12-make-לעומת-anthropic-השוואת-פלטפורמות)
13. [מצב קיים מול מצב יעד](#13-מצב-קיים-מול-מצב-יעד)
14. [החלטות ארכיטקטורה](#14-החלטות-ארכיטקטורה)
15. [המערכת כפי שנבנתה (As-Built)](#15-המערכת-כפי-שנבנתה-as-built)

---

## 1. תמונת על

המערכת בנויה בשלוש שכבות, כמו מפעל: **כניסה ← עיבוד ← יציאה**.

```mermaid
flowchart LR
    subgraph IN[📥 כניסה: מאיפה המידע מגיע]
        I1[Gmail<br/>מיילים עם תווית]
        I2[Google Drive<br/>תיקיית העלאה ידנית]
    end
    subgraph PROC[⚙️ עיבוד: Make]
        P1[🤖 סוכן AI<br/>Make AI Agent + Claude]
        P2[🔧 כלים<br/>+ בקרות אימות]
    end
    subgraph OUT[📤 יציאה: לאן המידע נשלח]
        O1[(📋 Google Sheets<br/>Invoices DB)]
        O2[📁 ארכיון Drive<br/>7 שנים]
        O3[📊 דשבורד]
        O4[🔔 התראות במייל]
        O5[📑 דוח חודשי<br/>לרו״ח]
    end
    IN --> PROC --> OUT
```

---

## 2. מה מפעיל את הסוכן (טריגרים)

**טריגר** הוא האירוע שגורם לסוכן להתחיל לעבוד. במערכת יש ארבעה טריגרים:

| # | טריגר | סוג | מה קורה | תרחיש |
|---|---|---|---|---|
| T1 | **מייל חדש עם תווית `Invoices`** | תזמון (Polling): Make בודק את התיבה **כל 15 דקות** (החלטה D5) | הסוכן מעבד כל מייל חדש | S1: עיבוד חשבוניות |
| T2 | **קובץ חדש בתיקיית Drive "העלאה ידנית"** | תזמון (Polling), כל 15 דקות | חשבונית שהגיעה בנייר או בוואטסאפ נסרקת ומועלית ידנית | S1 (אותו סוכן, כניסה שונה) |
| T3 | **תזמון חודשי:** ה-1 בכל חודש בשעה 08:00 | תזמון קבוע (Schedule) | הפקת דוח Excel ושליחתו במייל לרו״ח (D7) | S2: סגירת חודש |
| T4 | **תזמון יומי:** כל יום עבודה בשעה 09:00 | תזמון קבוע | תזכורת במייל לבודק/ת על רשומות שממתינות לבדיקה | S3: תזכורות |

### 2.1 איך המייל מקבל את התווית (לפני הטריגר)
הטריגר מגיב רק למיילים עם תווית. התווית נוספת בשלוש דרכים:
1. **מסנן אוטומטי ב-Gmail:** לפי שולח מוכר או מילים בנושא, כמו "חשבונית", "קבלה", "Invoice" ו-"Receipt".
2. **כתובת ייעודית:** ספקים שולחים לכתובת חשבוניות ייעודית, וכל מייל שמגיע אליה מתויג.
3. **ידנית:** העובד/ת מוסיף/ה את התווית למייל שפוספס.

> **למה לא להפעיל את הסוכן על כל תיבת הדואר?** כדי לחסוך עלויות (כל הרצה עולה פעולות Make וטוקנים), להפחית סיכון פרטיות ולצמצם "רעש". המסנן הראשוני הוא זול, והסוכן מבצע את ההחלטה המדויקת.

---

## 3. תרשים זרימת המידע המלא

```mermaid
flowchart TD
    %% ===== כניסה =====
    SUP[🏢 ספקים] -->|שולחים חשבונית| MAIL[📧 תיבת Gmail]
    MAIL -->|מסנן Gmail| LBL[🏷️ תווית Invoices]
    USR[👤 עובד/ת] -->|סריקה והעלאה| UPL[📁 Drive: העלאה ידנית]

    %% ===== טריגר =====
    LBL -->|T1: כל 15 דק׳| G
    UPL -->|T2: כל 15 דק׳| G

    subgraph S1[⚙️ תרחיש S1: עיבוד חשבוניות]
        direction TB
        G[קבלת מייל / קובץ] --> AG[🤖 Make AI Agent<br/>Claude + הנחיית מערכת]
        AG <-->|הסוכן בוחר כלי| TL[🔧 6 כלים<br/>תרחישים לפי דרישה]
        TL --> CHK[✔️ בקרות קבועות<br/>בתוך save_invoice:<br/>מע״מ 18%, תאריך, כפילות]
        CHK -->|תקין + high| OK[status = approved_auto]
        CHK -->|חריגה / medium / low| NR[status = needs_review]
        AG -->|is_invoice = false| IG[status = ignored]
    end

    %% ===== בסיס נתונים: Google Sheets =====
    subgraph DB[📋 Google Sheets: Invoices DB]
        direction LR
        TI[לשונית invoices]
        TV[לשונית vendors]
        TS[לשונית settings<br/>VAT_RATE = 0.18]
        TM[לשונית monthly_reports]
    end

    TL <-.->|חיפוש: כפילות, ספק,<br/>חשבוניות קודמות| TI
    TL <-.->|lookup_vendor| TV
    CHK <-.->|קריאת פרמטרים| TS
    OK --> TI
    NR --> TI
    IG --> TI
    OK --> DRV[📁 Drive: ארכיון<br/>שנה/חודש/ספק<br/>שמירה 7 שנים]
    NR --> DRV
    NR -->|התראה מיידית| NOT[🔔 מייל לבודק/ת]
    AG -.->|לוג הרצה| LOG[📜 Make Execution History]
    S1 -->|תווית Processed| MAIL

    %% ===== בקרה אנושית =====
    NOT --> REV[👩‍💼 מנהל/ת חשבונות<br/>בדיקה ותיקון תוך 3 ימי עבודה]
    REV -->|מאשר/ת ומתקן/ת שורה| TI
    REV -->|ספק חדש ← קטגוריה| TV

    %% ===== דיווח =====
    TI --> DSH[📊 דשבורד<br/>Looker Studio]
    TI -->|T3: ה-1 בחודש| S2[⚙️ S2: סגירת חודש]
    S2 --> RPT[📑 קובץ Excel + סיכום]
    S2 --> TM
    RPT -->|מייל| CPA[🧾 רו״ח]
    TI -->|T4: יומי| S3[⚙️ S3: תזכורות]
    S3 --> NOT
```

### 3.1 מקרא
| סמל | משמעות |
|---|---|
| 📧 📁 | מקור מידע (כניסה) |
| ⚙️ | תרחיש Make |
| 🤖 | הסוכן: מודל ה-AI שמחליט אילו כלים להפעיל |
| 🔧 | כלי שהסוכן רשאי להפעיל |
| 📋 | Google Sheets: בסיס הנתונים |
| 📊 📑 🔔 | יעדי פלט |
| 👩‍💼 | נקודת בקרה אנושית |
| קו מקווקו | קריאה מבסיס הנתונים / לוג |

---

## 4. רכיבי המערכת

| # | רכיב | טכנולוגיה | תפקיד | הרשאות |
|---|---|---|---|---|
| 1 | תיבת דואר | Gmail | מקור המיילים והקבצים | חיבור OAuth של Make |
| 2 | תיקיית העלאה | Google Drive | כניסה ידנית | עובדי הכספים |
| 3 | מנוע תהליכים | **Make** | הרצת התרחישים, החיבורים והלוגיקה | מנהל/ת המערכת |
| 4 | הסוכן | **Make AI Agent** ומודל **Anthropic Claude** | החלטה, בחירת כלים, סיווג וחילוץ | מפתח API ב-Connection של Make |
| 5 | **בסיס נתונים** | **Google Sheets**: גיליון `Invoices DB` עם 4 לשוניות (סעיף 7) | זיכרון מצב, כפילויות, ספקים, פרמטרים ומקור לדשבורד | כספים: עריכה. הנהלה: צפייה דרך הדשבורד בלבד |
| 6 | ארכיון | Google Drive | שמירת הקבצים המקוריים **7 שנים** (D12) | קריאה בלבד לרוב המשתמשים |
| 7 | דשבורד | **Looker Studio** (מחובר ל-Sheets) | ויזואליזציה | כספים והנהלה, צפייה בלבד (D9) |
| 8 | התראות | Gmail | הודעות לבודק/ת (D6) | — |
| 9 | לוגים | Make Execution History | איתור תקלות | מנהל/ת המערכת |

### 4.1 למה Google Sheets בלבד בשלב 1 (החלטה D8)
| שיקול | Google Sheets בלבד ✅ | Sheets + Make Data Store |
|---|---|---|
| פשטות | מקור נתונים אחד, בלי סנכרון | שני מקורות שצריך לסנכרן |
| שקיפות | מנהל/ת החשבונות רואה ומתקנת ישירות | Data Store אינו נוח לעריכה ידנית |
| דשבורד | חיבור ישיר ל-Looker Studio | דורש העתקה ל-Sheets |
| ביצועים | מספיק להיקף של מאות חשבוניות בחודש | מהיר יותר בהיקפים גדולים |
| מגבלה | עדכונים במקביל עלולים להתנגש. **פתרון:** הגדרת S1 לעיבוד סדרתי (Sequential processing) | — |

> **שלב 2 (אם הנפח יגדל):** העברת זיכרון המצב (`email_id`) ל-Make Data Store. Sheets יישאר שכבת התצוגה. Data Store `269399` מהאב-טיפוס אינו בשימוש בשלב 1.

---

## 5. תרחישי Make

המערכת מחולקת ל-**3 תרחישים ראשיים** ול-**6 תרחישי-כלים**:

| תרחיש | טריגר | מטרה | מודולים עיקריים |
|---|---|---|---|
| **S1: עיבוד חשבוניות** | T1, T2 | הסוכן עצמו | Gmail ← **Make AI Agent** (+6 כלים) ← Gmail: תווית |
| **S2: סגירת חודש** | T3 (חודשי) | דוח לרו״ח | Sheets: Search Rows ← Aggregator ← Excel ← Gmail ← Sheets: Add Row (`monthly_reports`) |
| **S3: תזכורות** | T4 (יומי) | רשומות `needs_review` שממתינות | Sheets: Search Rows ← Filter ← Gmail |
| **כלים (×6)** | לפי דרישה, כשהסוכן קורא להם | פעולה אחת לכל כלי | `Start scenario` ← פעולה ← `Return output` |

### 5.1 שלב מעבר: S1 כתהליך אוטומטי (לפני הסוכן)
זהו שלב ביניים. הרצף קבוע, ומודל ה-AI הוא שלב אחד בתוכו.

```mermaid
flowchart LR
    M1["① Gmail<br/>Watch Emails<br/>label:Invoices"] --> M2["② Sheets<br/>Search Rows<br/>email_id"]
    M2 --> F1{{"סינון:<br/>לא קיים"}}
    F1 --> M3["③ Gmail<br/>Iterator קבצים"]
    M3 --> M4["④ Sheets<br/>Search Rows<br/>vendors"]
    M4 --> M5["⑤ 🤖 AI Model<br/>Claude"]
    M5 --> M6["⑥ JSON<br/>Parse"]
    M6 --> R{"⑦ Router"}
    R -->|"is_invoice=false"| M7["Sheets Add Row<br/>ignored"]
    R -->|"true + תקין"| M8["Drive Upload<br/>+ Sheets Add Row"]
    R -->|"true + חריג"| M9["Drive Upload<br/>+ Sheets Add Row<br/>+ 🔔 מייל"]
    M7 --> M10["Gmail<br/>Add Label:<br/>Processed"]
    M8 --> M10
    M9 --> M10
```

| # | מודול | קיים היום? |
|---|---|---|
| ① | Gmail: Watch Emails | ✅ (`label:Invoices-Test`, עד 5 מיילים להרצה, כל 15 דקות) |
| ② | Google Sheets: Search Rows (בדיקה לפי `email_id`) | ➕ |
| ③ | Gmail Attachments / Iterator | ➕ |
| ④ | Google Sheets: Search Rows בלשונית `vendors` | ➕ |
| ⑤ | מודל AI | 🔄 קיים כ-`ai-tools:Categorize` (סיווג בלבד). לשדרוג |
| ⑥ | JSON Parse | ➕ |
| ⑦ | Router ומסננים | ➕ |
| — | Google Sheets: Add Row | ➕ מחליף את Data Store: Add Record |
| — | Drive, מייל, תווית | ➕ |

### 5.2 מצב יעד: S1 כסוכן AI (Make AI Agent עם כלים)

במצב היעד מודולים ②–⑦ **אינם רצף קבוע**. הם הופכים ל**כלים** שהסוכן בוחר מתי להפעיל. התרחיש הראשי מצטמצם לשלושה חלקים: טריגר, סוכן וסגירה. **כל הכלים קוראים וכותבים ל-Google Sheets.**

```mermaid
flowchart TB
    subgraph MAIN[⚙️ תרחיש ראשי S1]
        direction LR
        G["① Gmail<br/>Watch Emails"] --> AG["② 🤖 Make AI Agent<br/>מודל: Claude<br/>+ הנחיית מערכת<br/>+ 6 כלים"]
        AG --> L["③ Gmail<br/>Add Label: Processed"]
    end

    subgraph TOOLS[🔧 כלים: תרחישי Make לפי דרישה]
        direction TB
        T1["read_attachment<br/>Gmail ← טקסט הקובץ"]
        T2["lookup_vendor<br/>Sheets: Search Rows ב-vendors"]
        T3["check_duplicate<br/>Sheets: Search Rows ב-invoices"]
        T4["find_previous_invoices<br/>Sheets: Search Rows ב-invoices"]
        T5["save_invoice<br/>בקרות ← Sheets: Add Row<br/>+ Drive Upload"]
        T6["request_human_review<br/>Sheets: Update Row + 🔔 מייל"]
    end

    AG <-->|"הסוכן בוחר<br/>ומפעיל"| T1
    AG <--> T2
    AG <--> T3
    AG <--> T4
    AG <--> T5
    AG <--> T6

    subgraph SHEETS[📋 Google Sheets: Invoices DB]
        direction LR
        SV[(vendors)]
        SI[(invoices)]
        SS[(settings)]
    end

    T2 --- SV
    T3 --- SI
    T4 --- SI
    T5 --- SI
    T5 --- SS
    T5 --- DR[📁 Drive]
    T6 --- SI
```

#### 5.2.1 רצף לדוגמה: הסוכן מזהה סכום חריג
```mermaid
sequenceDiagram
    autonumber
    participant M as ⚙️ S1
    participant A as 🤖 הסוכן
    participant T as 🔧 כלים
    participant S as 📋 Sheets
    M->>A: מייל: "מצורפת חשבונית לחודש נובמבר"
    Note over A: אין פרטים בגוף המייל. צריך את הקובץ
    A->>T: read_attachment(email_id)
    T-->>A: טקסט: ספק X, סה"כ 4,900 ₪, מס׳ 1187
    A->>T: lookup_vendor("X")
    T->>S: Search Rows ב-vendors
    S-->>T: נמצא
    T-->>A: תקשורת
    A->>T: check_duplicate("X", "1187")
    T->>S: Search Rows ב-invoices
    T-->>A: לא קיים
    Note over A: הסכום נראה גבוה. אשווה לעבר
    A->>T: find_previous_invoices("X")
    T->>S: Search Rows ב-invoices
    T-->>A: 6 חשבוניות, ממוצע 490 ₪
    Note over A: חריגה פי 10, מעל הסף (פי 3)
    A->>T: request_human_review(נימוק)
    T->>S: status = needs_review
    T-->>A: נשלחה התראה במייל
    A-->>M: סיום + JSON
```

#### 5.2.2 מה נשאר קבוע ומה הפך לגמיש
| רכיב | תהליך אוטומטי (5.1) | סוכן (5.2) |
|---|---|---|
| טריגר | קבוע | קבוע |
| קריאת קובץ | תמיד | **רק כשצריך** |
| בדיקת ספק / כפילות / היסטוריה | תמיד, באותו סדר | **לפי שיקול הסוכן** |
| בקרות אימות (SPEC סעיף 10) | ב-Router | **בתוך הכלי `save_invoice`**. הן רצות תמיד, והסוכן לא יכול לדלג עליהן |
| שמירה וארכיון | קבוע | דרך כלי |
| תווית "Processed" | קבוע | קבוע |

> **עיקרון תכנון:** את מה שחייב לקרות **תמיד**, כמו בקרות, תיעוד ותווית, משאירים בקוד הקבוע. גמישות ניתנת לסוכן רק במקום שבו שיקול דעת מוסיף ערך.

---

## 6. רצף הרצה: מקרה בודד

דוגמה: ספק מוכר שולח חשבונית PDF תקינה על מנוי תוכנה.

```mermaid
sequenceDiagram
    autonumber
    participant V as 🏢 ספק
    participant G as 📧 Gmail
    participant M as ⚙️ Make (S1)
    participant A as 🤖 סוכן
    participant S as 📋 Sheets
    participant D as 📁 Drive
    participant R as 👩‍💼 בודק/ת

    V->>G: מייל + חשבונית.pdf
    G->>G: מסנן ← תווית Invoices
    M->>G: (כל 15 דק׳) יש מיילים חדשים?
    G-->>M: מייל חדש + קובץ
    M->>A: הפעלת הסוכן
    A->>S: check_duplicate (email_id, ספק, מספר)
    S-->>A: לא קיים
    A->>S: lookup_vendor
    S-->>A: "תוכנה וענן"
    A->>A: חילוץ JSON
    A->>S: save_invoice ← קריאת VAT_RATE מ-settings
    alt בקרות עברו ו-confidence=high
        S-->>A: נשמר: approved_auto
        A->>D: שמירת PDF ← 2026/11/ספק
    else חריגה
        S-->>A: נשמר: needs_review
        A->>D: שמירת PDF
        A->>R: 🔔 מייל: "חשבונית לבדיקה" + קישור
        R->>S: תיקון ואישור: approved_manual
    end
    M->>G: תווית Processed
```

---

## 7. בסיס הנתונים (Google Sheets)

### 7.1 מבנה הגיליון `Invoices DB`

```mermaid
erDiagram
    INVOICES {
        string email_id PK "מזהה המייל (מפתח)"
        string source "gmail / drive_upload"
        string subject
        string sender
        datetime received_date
        boolean is_invoice
        string vendor_name
        date invoice_date
        string invoice_number
        number subtotal
        number vat_amount
        number total_amount
        string currency "ILS/USD/EUR"
        number total_ils "המרה לפי שער יציג"
        string category
        string confidence "high/medium/low"
        string reason
        string status
        string validation_errors
        string file_url "קישור ל-Drive"
        datetime processed_at
        string reviewed_by
        datetime reviewed_at
        date retain_until "invoice_date + 7 שנים"
    }
    VENDORS {
        string sender_email PK
        string vendor_name
        string default_category
        string added_by
        date added_at
    }
    SETTINGS {
        string key PK
        string value
        string type "מחייב / החלטה / הנחת עבודה"
        date updated_at
        string updated_by
    }
    MONTHLY_REPORTS {
        string month PK "YYYY-MM"
        number invoice_count
        number total_ils
        string report_file_url
        datetime sent_at
    }
    VENDORS ||--o{ INVOICES : "מספק קטגוריה ל"
    INVOICES }o--|| MONTHLY_REPORTS : "מסוכמות ב"
    SETTINGS ||--o{ INVOICES : "פרמטרים לבקרות"
```

### 7.2 לשונית `settings`: פרמטרים שניתנים לעדכון
פרמטרים נשמרים בגיליון ולא בתוך התרחיש. כך אפשר לעדכן ערך, למשל שיעור מע"מ, **בלי לשנות את הסוכן**.

| key | value | סוג | מקור |
|---|---|---|---|
| `VAT_RATE` | `0.18` | **מחייב** | שיעור המע"מ לפי חוק (D11) |
| `VAT_TOLERANCE_ILS` | `1` | החלטה | סטייה מותרת לעיגול |
| `RETENTION_YEARS` | `7` | **מחייב** | חובת שמירת מסמכים (D12) |
| `ANOMALY_ABS_ILS` | `5000` | החלטה | סף סכום חריג (D3) |
| `ANOMALY_FACTOR` | `3` | החלטה | פי כמה מממוצע הספק נחשב חריג (D3) |
| `REVIEW_SLA_DAYS` | `3` | החלטה | ימי עבודה לבדיקה (D4) |
| `FX_SOURCE` | `בנק ישראל: שער יציג לתאריך החשבונית` | הנחת עבודה | המרת מטבע (D13) |

> **עדכון פרמטר:** מנהל/ת החשבונות משנה את התא ומעדכן/ת את `updated_at` ואת `updated_by`. השינוי חל מההרצה הבאה.

### 7.3 מעבר מהאב-טיפוס
האב-טיפוס שומר ב-Make Data Store את השדות `subject`, `sender`, `received_date`, `is_invoice`, `supplier`, `amount` ו-`reason`.

| פעולה | פירוט |
|---|---|
| 🔄 יעד חדש | Google Sheets: Add Row במקום Data Store: Add Record |
| 🔄 שינוי שם | `supplier` ← `vendor_name`; `amount` ← `total_amount` |
| ➕ להוסיף | שאר העמודות שבסעיף 7.1 |
| ⚠️ לתקן | `is_invoice` נשמר היום כטקסט ("חשבונית" / "לא חשבונית"). יש להמיר ל-`TRUE/FALSE` |
| 📦 העברת נתונים | ייצוא חד-פעמי של הרשומות הקיימות מ-Data Store ללשונית `invoices` |

---

## 8. מחזור החיים של רשומה (סטטוסים)

```mermaid
stateDiagram-v2
    [*] --> received: מייל נקלט
    received --> ignored: is_invoice = false
    received --> approved_auto: תקין + high
    received --> needs_review: חריגה / medium / low
    received --> duplicate: ספק + מספר קיימים
    received --> error: כשל טכני
    needs_review --> approved_manual: בודק/ת אישר/ה (עם תיקון)
    needs_review --> rejected: לא חשבונית / שגוי
    ignored --> needs_review: נמצא בבדיקה מדגמית
    error --> received: הרצה חוזרת
    approved_auto --> exported: סגירת חודש
    approved_manual --> exported: סגירת חודש
    exported --> archived: שמירה 7 שנים
    archived --> [*]
    rejected --> [*]
    duplicate --> [*]
```

---

## 9. מה עושים עם הפלט

ה-JSON שהסוכן מחזיר הוא **חומר גלם**. כך הוא מנוצל:

| # | יעד | מה נשלח | למי | מתי | ערך עסקי |
|---|---|---|---|---|---|
| 1 | **Google Sheets** (`invoices`) | שורה לכל מייל | מנהל/ת החשבונות והמערכת | מיד | בסיס נתונים, זיכרון, מניעת כפילויות וטבלת עבודה |
| 2 | **Google Drive** | הקובץ המקורי, בשם אחיד:<br/>`2026-11-15_ספק_INV-004512.pdf` | כולם (קריאה) | מיד | ארכיון מוכן לביקורת, נשמר **7 שנים** |
| 3 | **התראה במייל** | "חשבונית לבדיקה: [ספק], [סכום], [סיבה], [קישור]" | בודק/ת | מיד, רק בחריגה | טיפול מהיר בחריגים |
| 4 | **דשבורד** | נתונים מצטברים | הנהלה וכספים | בזמן אמת | שליטה בהוצאות |
| 5 | **דוח חודשי** | Excel עם כל החשבוניות המאושרות, סיכום לפי קטגוריה וקישורים לקבצים | רו״ח, במייל | ה-1 בחודש | סגירת חודש מהירה. בשלב 1 הקליטה לתוכנת הנהלת החשבונות ידנית (D10) |
| 6 | **תווית Gmail** | `Invoices-Processed` | — | מיד | ברור בתיבה מה כבר טופל |

> **שלב 2:** העברה אוטומטית לתוכנת הנהלת החשבונות דרך API, **רק** לרשומות `approved_*` (D10).

---

## 10. הדשבורד

### 10.1 מבנה המסך

```mermaid
flowchart TB
    subgraph ROW1[שורה 1: מדדים מרכזיים KPI]
        K1[💰 סך הוצאות החודש<br/>ILS]
        K2[🧾 מס׳ חשבוניות<br/>החודש]
        K3[⏳ ממתינות לבדיקה]
        K4[🎯 % אוטומטי<br/>approved_auto]
    end
    subgraph ROW2[שורה 2: ניתוחים]
        C1[📊 הוצאות לפי קטגוריה<br/>עמודות]
        C2[📈 מגמה חודשית<br/>12 חודשים]
    end
    subgraph ROW3[שורה 3: פירוט]
        C3[🏢 10 הספקים המובילים]
        C4[📋 טבלת חשבוניות לבדיקה<br/>עם קישור לקובץ]
    end
    subgraph ROW4[שורה 4: איכות הסוכן]
        Q1[confidence: התפלגות]
        Q2[% תיקונים ידניים לפי ספק]
    end
    ROW1 --> ROW2 --> ROW3 --> ROW4
```

### 10.2 פירוט רכיבים
| רכיב | חישוב | למי זה חשוב |
|---|---|---|
| סך הוצאות החודש | סכום `total_ils`, רק רשומות `approved_*` | הנהלה |
| מס׳ חשבוניות | ספירת `is_invoice = TRUE` | כספים |
| ממתינות לבדיקה | ספירת `status = needs_review` | בודק/ת |
| % אוטומטי | `approved_auto` חלקי כל החשבוניות | מנהל/ת המערכת (איכות הסוכן) |
| לפי קטגוריה | סכום לפי `category` | הנהלה, תקציב |
| מגמה | סכום לפי חודש של `invoice_date` | הנהלה |
| ספקים מובילים | סכום לפי `vendor_name` | רכש |
| איכות הסוכן | התפלגות `confidence` ושיעור תיקונים | שיפור ההנחיה |

**מטבעות (D13, הנחת עבודה):** סכומים ב-USD/EUR מומרים ל-`total_ils` לפי השער היציג של בנק ישראל לתאריך החשבונית. הסכום המקורי והמטבע המקורי נשמרים תמיד.

**הרשאות (D9):** הדשבורד משותף לצוות הכספים ולהנהלה, בצפייה בלבד. עריכת הנתונים מתבצעת רק בגיליון, על ידי צוות הכספים.

---

## 11. טיפול בשגיאות

| תקלה | זיהוי | טיפול אוטומטי | בסוף |
|---|---|---|---|
| המודל החזיר טקסט שאינו JSON | הפענוח נכשל | ניסיון חוזר אחד (Error Handler: Retry) | `status = error` והתראה במייל |
| שירות ה-AI לא זמין / חריגה ממכסה | שגיאת API | Break: Make מנסה שוב מאוחר יותר | התראה למנהל/ת המערכת |
| הסוכן הגיע ל-6 הפעלות כלים | מונה בהנחיה | `request_human_review` | `needs_review` |
| PDF מוצפן או לא קריא | אין טקסט | ממשיכים עם גוף המייל בלבד | `confidence: low` ו-`needs_review` |
| Gmail / Drive / Sheets נכשל | שגיאת חיבור | Retry | התראה |
| כתיבה במקביל ל-Sheets | עלולה ליצור התנגשות | S1 מוגדר לעיבוד סדרתי | — |
| מייל עם כמה חשבוניות | יותר מקובץ אחד | רשומה לכל קובץ (המפתח `email_id` + מס׳ קובץ) | — |
| תרחיש נעצר | Make משבית תרחיש אחרי שגיאות חוזרות | — | התראת מערכת של Make לבעלים |

---

## 12. Make לעומת Anthropic: השוואת פלטפורמות

המטלה מאפשרת להריץ את הסוכן ב-Make או ב-Anthropic. **הארכיטקטורה הנבחרת משלבת את שתיהן:** Make הוא "מערכת העצבים" (טריגרים, חיבורים וכלים), ו-Claude הוא "המוח" (הבנת המסמך והחלטה איזה כלי להפעיל).

| היבט | Make בלבד (AI Tools) | **Make AI Agent + Claude** | Anthropic בלבד (קוד / Agent SDK) |
|---|---|---|---|
| טריגרים וחיבורים ל-Gmail, Drive ו-Sheets | ✅ מובנה | ✅ מובנה | ❌ דורש פיתוח |
| סוכן שבוחר כלים | ❌ | ✅ | ✅ |
| קריאת PDF | מוגבל | ✅ Claude קורא PDF ותמונות | ✅ |
| שליטה בהנחיה ובפורמט JSON | בינונית | גבוהה | מלאה |
| נדרש ידע בתכנות | לא | לא | כן |
| תחזוקה | קלה | קלה | דורשת מפתח/ת |
| **בחירה** | אב-טיפוס (קיים) | ⭐ **נבחר** | לשלב מתקדם |

---

## 13. מצב קיים מול מצב יעד

```mermaid
flowchart LR
    subgraph NOW[✅ קיים היום: אב-טיפוס]
        direction TB
        n1[Gmail<br/>label:Invoices-Test] --> n2[AI Categorize<br/>חשבונית / לא] --> n3[(Make Data Store<br/>7 שדות)]
    end
    subgraph TARGET[🎯 מצב יעד: שלב 1]
        direction TB
        t1[Gmail + Drive] --> t2[🤖 Make AI Agent<br/>Claude]
        t2 <--> t3[🔧 6 כלים]
        t3 --> t5[(📋 Google Sheets<br/>Invoices DB)]
        t3 --> t6[📁 Drive ארכיון<br/>7 שנים]
        t3 --> t7[🔔 התראות במייל]
        t5 --> t8[📊 דשבורד]
        t5 --> t9[📑 דוח חודשי]
    end
    NOW ==>|שדרוג בשלבים| TARGET
```

### 13.1 סדר העבודה
1. **בסיס נתונים:** הקמת הגיליון `Invoices DB` עם 4 לשוניות, הזנת `settings` והעברת הרשומות מהאב-טיפוס.
2. **חילוץ:** שדרוג ההנחיה ל-JSON מלא, עם כתיבה ל-Sheets.
3. **כלים:** בניית 6 תרחישי-כלים.
4. **סוכן:** החלפת מודול ה-AI ב-Make AI Agent וחיבור Anthropic.
5. **תצוגה ואוטומציה:** דשבורד Looker Studio, S2 (סגירת חודש) ו-S3 (תזכורות).

---

## 14. החלטות ארכיטקטורה

הרשימה המלאה, כולל סוג כל החלטה, מופיעה ב-[SPEC.md, סעיף 16](SPEC.md#16-החלטות-ופרמטרים). ההחלטות שמשפיעות על הארכיטקטורה:

| # | נושא | החלטה | סוג |
|---|---|---|---|
| D5 | תדירות הטריגר | כל 15 דקות | החלטה |
| D6 | ערוץ התראות | מייל (Gmail) | החלטה |
| D7 | דוח חודשי | Excel במייל לרו״ח, ב-1 לחודש | החלטה |
| D8 | בסיס נתונים | **Google Sheets בלבד** בשלב 1 | החלטה |
| D9 | גישה לדשבורד | כספים והנהלה, צפייה בלבד | החלטה |
| D11 | שיעור מע"מ | 18%, כפרמטר `VAT_RATE` | **דרישה מחייבת** |
| D12 | שמירת מסמכים | 7 שנים | **דרישה מחייבת** |
| D13 | המרת מטבע | שער יציג של בנק ישראל לתאריך החשבונית | הנחת עבודה |

---

## 15. המערכת כפי שנבנתה (As-Built)

התרשים מתאר את מה שרץ בפועל ב-Make. תוצאות הבדיקה מפורטות ב-[SPEC.md, סעיף 18](SPEC.md#18-יישום-בפועל-ותוצאות-בדיקה).

```mermaid
flowchart LR
    G["Gmail<br/>Watch emails<br/>label:Invoices-Test"] --> A["Gmail<br/>List attachments"]
    A --> AG["Array aggregator<br/>קבצי PDF"]
    AG --> AI["🤖 Make AI Agent<br/>Claude Haiku 5.5"]
    AI <-->|"לפי שיקול דעת"| T1["🔧 search_sheet"]
    AI <-->|"פעם אחת לכל מייל"| T2["🔧 save_invoice"]
    T1 --- SH[("📋 Google Sheets<br/>Invoices DB")]
    T2 --- SH
    T2 -->|"needs_review בלבד"| M["🔔 מייל התראה"]
```

### 15.1 מה מבוצע בתוך `save_invoice` (קוד קבוע)
| שלב | פעולה |
|---|---|
| 1 | חילוץ כתובת המייל של השולח |
| 2 | חיפוש השולח בלשונית `vendors`, ואם נמצא: שם ספק וקטגוריה מהטבלה |
| 3 | חיפוש חשבוניות קודמות מאותו שולח: אם מספר החשבונית קיים, הסטטוס הוא `duplicate` |
| 4 | קריאת `settings`: `VAT_RATE`, `VAT_TOLERANCE_ILS`, `ANOMALY_ABS_ILS`, `RETENTION_YEARS` |
| 5 | בקרת מע"מ ובקרת סכום חריג |
| 6 | קביעת סטטוס סופי ושמירת שורה, כולל `retain_until` (7 שנים) |
| 7 | שליחת מייל התראה, רק כשהסטטוס הוא `needs_review` |

**חלוקת האחריות:** הסוכן מחליט אם מדובר בחשבונית, קורא את ה-PDF, מחלץ שדות, מנמק ובוחר מתי לחפש בגיליון. הכלי אוכף את הכללים שחייבים לקרות תמיד.
