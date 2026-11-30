# Architecture: מערכת סוכן החשבוניות

| שדה | ערך |
|---|---|
| מסמך | ארכיטקטורת מערכת, טריגרים וזרימת מידע |
| מסמך משלים | [SPEC.md](SPEC.md): אפיון הסוכן, ההנחיות וסכמת ה-JSON |
| פלטפורמה מרכזית | Make (תרחיש קיים: `Invoice Classifier.blueprint.json`) |
| מודל AI | **Make AI Agent** עם Anthropic Claude: סוכן שבוחר כלים (סעיף 5.2). אב-טיפוס: Make AI Tools |
| גרסה | 0.1 (טיוטה לימודית) |

---

## תוכן עניינים
1. [תמונת על](#1-תמונת-על)
2. [מה מפעיל את הסוכן (טריגרים)](#2-מה-מפעיל-את-הסוכן-טריגרים)
3. [תרשים זרימת המידע המלא](#3-תרשים-זרימת-המידע-המלא)
4. [רכיבי המערכת](#4-רכיבי-המערכת)
5. [תרחישי Make](#5-תרחישי-make)
6. [רצף הרצה: מקרה בודד](#6-רצף-הרצה-מקרה-בודד)
7. [בסיס הנתונים](#7-בסיס-הנתונים)
8. [מחזור החיים של רשומה (סטטוסים)](#8-מחזור-החיים-של-רשומה-סטטוסים)
9. [מה עושים עם הפלט](#9-מה-עושים-עם-הפלט)
10. [הדשבורד](#10-הדשבורד)
11. [טיפול בשגיאות](#11-טיפול-בשגיאות)
12. [Make לעומת Anthropic: השוואת פלטפורמות](#12-make-לעומת-anthropic-השוואת-פלטפורמות)
13. [מצב קיים מול מצב יעד](#13-מצב-קיים-מול-מצב-יעד)
14. [החלטות פתוחות](#14-החלטות-פתוחות)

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
        P1[🤖 סוכן AI<br/>סיווג + חילוץ]
        P2[✔️ בקרות אימות]
    end
    subgraph OUT[📤 יציאה: לאן המידע נשלח]
        O1[(בסיס נתונים)]
        O2[📁 ארכיון קבצים]
        O3[📊 דשבורד]
        O4[🔔 התראות]
        O5[📑 דוח חודשי<br/>לרו״ח]
    end
    IN --> PROC --> OUT
```

---

## 2. מה מפעיל את הסוכן (טריגרים)

**טריגר** הוא האירוע שגורם לסוכן להתחיל לעבוד. במערכת יש ארבעה טריגרים:

| # | טריגר | סוג | מה קורה | תרחיש |
|---|---|---|---|---|
| T1 | **מייל חדש עם תווית `Invoices`** | תזמון (Polling): Make בודק את התיבה כל 15 דקות | הסוכן מעבד כל מייל חדש | S1: עיבוד חשבוניות |
| T2 | **קובץ חדש בתיקיית Drive "העלאה ידנית"** | תזמון (Polling) | חשבונית שהגיעה בנייר או בוואטסאפ נסרקת ומועלית ידנית | S1 (אותו סוכן, כניסה שונה) |
| T3 | **תזמון חודשי:** ה-1 בכל חודש בשעה 08:00 | תזמון קבוע (Schedule) | הפקת דוח חודשי ושליחתו לרו"ח | S3: סגירת חודש |
| T4 | **תזמון יומי:** כל יום בשעה 09:00 | תזמון קבוע | תזכורת לבודק/ת על רשומות שממתינות לבדיקה | S4: תזכורות |

### 2.1 איך המייל מקבל את התווית (לפני הטריגר)
הטריגר מגיב רק למיילים עם תווית. התווית נוספת בשלוש דרכים:
1. **מסנן אוטומטי ב-Gmail:** לפי שולח מוכר או מילים בנושא, כמו "חשבונית", "קבלה", "Invoice" ו-"Receipt".
2. **כתובת ייעודית:** ספקים שולחים ל-`invoices+...@` או לכתובת חשבוניות ייעודית, וכל מייל שמגיע אליה מתויג.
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
    LBL -->|T1: כל 15 דק׳| S1
    UPL -->|T2| S1

    subgraph S1[⚙️ תרחיש S1: עיבוד חשבוניות ב-Make]
        direction TB
        A1[שלב 1: קבלת מייל / קובץ] --> A2[שלב 2: בדיקת זיכרון מצב:<br/>האם email_id כבר עובד?]
        A2 -->|כבר עובד| STOP[⏹️ דילוג]
        A2 -->|חדש| A3[שלב 3: שליפת קובץ מצורף]
        A3 --> A4[שלב 4: שליפת ספק מוכר<br/>מטבלת vendors]
        A4 --> A5[🤖 שלב 5: סוכן AI<br/>הנחיה + מייל + קובץ]
        A5 --> A6[שלב 6: Parse JSON]
        A6 --> A7{שלב 7: is_invoice?}
        A7 -->|false| A8[status = ignored]
        A7 -->|true| A9[שלב 8: בקרות אימות<br/>חשבון, תאריך, כפילות]
        A9 --> A10{שלב 9: עבר הכול +<br/>confidence high?}
        A10 -->|כן| A11[status = approved_auto]
        A10 -->|לא| A12[status = needs_review]
    end

    %% ===== יציאה =====
    A8 --> DS[(🗄️ Make Data Store<br/>invoices)]
    A11 --> DS
    A12 --> DS
    A11 --> DRV[📁 Drive: ארכיון<br/>שנה/חודש/ספק]
    A12 --> DRV
    DS --> SH[📋 Google Sheets<br/>טבלת חשבוניות]
    A12 -->|התראה מיידית| NOT[🔔 מייל / Slack<br/>לבודק/ת]
    A5 -.->|לוג הרצה| LOG[📜 Make Execution History]
    S1 -->|תווית Processed| MAIL

    %% ===== בקרה אנושית =====
    NOT --> REV[👩‍💼 מנהל/ת חשבונות<br/>בדיקה ותיקון]
    REV -->|מאשר/ת ומתקן/ת| SH
    REV -->|ספק חדש ← קטגוריה| VEN[(🗄️ Data Store<br/>vendors)]
    VEN -.->|זיכרון ידע| A4

    %% ===== דיווח =====
    SH --> DB[📊 דשבורד<br/>Looker Studio]
    SH -->|T3: ה-1 בחודש| S3[⚙️ S3: סגירת חודש]
    S3 --> RPT[📑 קובץ Excel + סיכום]
    RPT --> CPA[🧾 רו״ח / הנהלת חשבונות]
    SH -->|T4: יומי| S4[⚙️ S4: תזכורות]
    S4 --> NOT
```

### 3.1 מקרא
| סמל | משמעות |
|---|---|
| 📧 📁 | מקור מידע (כניסה) |
| ⚙️ | תרחיש Make |
| 🤖 | הקריאה למודל ה-AI, "המוח" של הסוכן |
| 🗄️ | בסיס נתונים |
| 📊 📑 🔔 | יעדי פלט |
| 👩‍💼 | נקודת בקרה אנושית |
| קו מקווקו | זרימת זיכרון / לוג |

---

## 4. רכיבי המערכת

| # | רכיב | טכנולוגיה | תפקיד | סוג מידע | הרשאות |
|---|---|---|---|---|---|
| 1 | תיבת דואר | Gmail | מקור המיילים והקבצים | מיילים, PDF | חיבור OAuth של Make |
| 2 | תיקיית העלאה | Google Drive | כניסה ידנית | PDF / תמונות | עובדי הכספים |
| 3 | מנוע תהליכים | **Make** | הרצת התרחישים, החיבורים והלוגיקה | — | מנהל/ת המערכת |
| 4 | מודל AI | Make AI Tools / **Anthropic Claude** | סיווג וחילוץ | טקסט ← JSON | מפתח API ב-Connection |
| 5 | בסיס נתונים תפעולי | **Make Data Store** `invoices` | זיכרון מצב, כפילויות, רשומה מלאה | רשומות | Make בלבד |
| 6 | טבלת ספקים | Make Data Store `vendors` | זיכרון ידע: ספק ← קטגוריה | רשומות | Make, עדכון ידני |
| 7 | טבלת עבודה | **Google Sheets** | תצוגה, תיקון ידני ומקור לדשבורד | שורות | עובדי הכספים |
| 8 | ארכיון | Google Drive | שמירת הקבצים המקוריים | PDF | קריאה בלבד לרוב המשתמשים |
| 9 | דשבורד | **Looker Studio** (מחובר ל-Sheets) | ויזואליזציה | גרפים | הנהלה וכספים |
| 10 | התראות | Gmail / Slack | הודעות לבודק/ת | טקסט | — |
| 11 | לוגים | Make Execution History | איתור תקלות וביקורת | קלט ופלט | מנהל/ת המערכת |

### 4.1 למה גם Data Store וגם Google Sheets?
| | Make Data Store | Google Sheets |
|---|---|---|
| תפקיד | "הזיכרון של הסוכן": מהיר, מתאים לבדיקות כפילות ומצב | "חלון התצוגה" לבני אדם |
| עריכה ידנית | לא נוחה | נוחה מאוד |
| חיבור לדשבורד | מוגבל | ישיר ל-Looker Studio |
| מקור אמת | ✅ לנתוני הסוכן | ✅ לנתונים לאחר אישור אנושי |

> **פשרה אפשרית לשלב ראשון:** להשתמש רק ב-Google Sheets, כולל בדיקת כפילויות דרך "Search Rows". זה פשוט יותר אבל איטי יותר בהיקפים גדולים.

---

## 5. תרחישי Make

המערכת מחולקת ל-**4 תרחישים** קטנים במקום תרחיש אחד ענק. כך קל יותר לתחזק, לבדוק ולאתר תקלות.

| תרחיש | טריגר | מטרה | מודולים עיקריים |
|---|---|---|---|
| **S1: עיבוד חשבוניות** | T1, T2 | הסוכן עצמו | שלב מעבר: Gmail ← AI ← Router (5.1). מצב יעד: Gmail ← **Make AI Agent** + 6 תרחישי-כלים (5.2) |
| **S2: סנכרון תיקונים** | שינוי בשורה ב-Sheets | כשבודק/ת מאשר/ת או מתקן/ת, מעדכן את Data Store ואת טבלת הספקים | Sheets Watch ← Data Store Update ← vendors |
| **S3: סגירת חודש** | T3 (חודשי) | דוח לרו"ח | Data Store Search ← Aggregator ← Excel/CSV ← Gmail |
| **S4: תזכורות** | T4 (יומי) | רשומות `needs_review` שממתינות | Data Store Search ← Filter ← Gmail / Slack |

### 5.1 מבנה תרחיש S1 (מודול אחר מודול)

```mermaid
flowchart LR
    M1["① Gmail<br/>Watch Emails<br/>label:Invoices"] --> M2["② Data Store<br/>Get Record<br/>key=email_id"]
    M2 --> F1{{"סינון:<br/>לא קיים"}}
    F1 --> M3["③ Gmail<br/>Iterator קבצים"]
    M3 --> M4["④ Data Store<br/>vendors<br/>Get Record"]
    M4 --> M5["⑤ 🤖 AI Model<br/>Claude / AI Tools"]
    M5 --> M6["⑥ JSON<br/>Parse"]
    M6 --> R{"⑦ Router"}
    R -->|"is_invoice=false"| M7["Data Store<br/>Add: ignored"]
    R -->|"true + תקין"| M8["Drive Upload<br/>+ Data Store<br/>+ Sheets"]
    R -->|"true + חריג"| M9["Drive Upload<br/>+ Data Store<br/>+ Sheets<br/>+ 🔔 התראה"]
    M7 --> M10["Gmail<br/>Add Label:<br/>Processed"]
    M8 --> M10
    M9 --> M10
```

| # | מודול | קיים היום? |
|---|---|---|
| ① | Gmail: Watch Emails | ✅ (`label:Invoices-Test`, עד 5 מיילים להרצה) |
| ② | Data Store: Get Record (בדיקת כפילות לפי `email_id`) | ➕ |
| ③ | Gmail Attachments / Iterator | ➕ |
| ④ | Data Store `vendors` | ➕ |
| ⑤ | מודל AI | 🔄 קיים כ-`ai-tools:Categorize` (סיווג בלבד). לשדרוג לחילוץ JSON |
| ⑥ | JSON Parse | ➕ |
| ⑦ | Router ומסננים | ➕ |
| — | Data Store: Add Record | ✅ קיים (Data Store 269399). לשדרוג השדות |
| — | Drive, Sheets, התראה, תווית | ➕ |

> התרשים שלמעלה מתאר את **שלב המעבר** (תהליך אוטומטי). מצב היעד, שבו מודל ה-AI הופך לסוכן שבוחר כלים, מתואר בסעיף 5.2.

### 5.2 מצב יעד: S1 כסוכן AI (Make AI Agent עם כלים)

במצב היעד מודולים ②–⑦ **אינם רצף קבוע**. הם הופכים ל**כלים** שהסוכן בוחר מתי להפעיל. התרחיש הראשי מצטמצם לשלושה חלקים: טריגר, סוכן וסגירה.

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
        T2["lookup_vendor<br/>Data Store: vendors"]
        T3["check_duplicate<br/>Data Store: invoices"]
        T4["find_previous_invoices<br/>Data Store: invoices"]
        T5["save_invoice<br/>בקרות ← Data Store<br/>+ Sheets + Drive"]
        T6["request_human_review<br/>Data Store + 🔔 התראה"]
    end

    AG <-->|"הסוכן בוחר<br/>ומפעיל"| T1
    AG <--> T2
    AG <--> T3
    AG <--> T4
    AG <--> T5
    AG <--> T6

    T2 --- DSV[(vendors)]
    T3 --- DSI[(invoices)]
    T4 --- DSI
    T5 --- DSI
    T5 --- SH[📋 Sheets]
    T5 --- DR[📁 Drive]
    T6 --- DSI
```

#### 5.2.1 רצף לדוגמה: הסוכן מזהה סכום חריג
```mermaid
sequenceDiagram
    autonumber
    participant M as ⚙️ S1
    participant A as 🤖 הסוכן
    participant T as 🔧 כלים
    M->>A: מייל: "מצורפת חשבונית לחודש נובמבר"
    Note over A: אין פרטים בגוף המייל. צריך את הקובץ
    A->>T: read_attachment(email_id)
    T-->>A: טקסט: ספק X, סה"כ 4,900 ₪, מס׳ 1187
    Note over A: לא בטוח בקטגוריה
    A->>T: lookup_vendor("X")
    T-->>A: תקשורת
    A->>T: check_duplicate("X", "1187")
    T-->>A: לא קיים
    Note over A: הסכום נראה גבוה. אשווה לעבר
    A->>T: find_previous_invoices("X")
    T-->>A: 6 חשבוניות, ממוצע 490 ₪
    Note over A: חריגה פי 10. לא אשמור כמאושר
    A->>T: request_human_review(נימוק)
    T-->>A: נשלחה התראה
    A-->>M: סיום + JSON + status=needs_review
```

#### 5.2.2 מה נשאר קבוע ומה הפך לגמיש
| רכיב | תהליך אוטומטי (5.1) | סוכן (5.2) |
|---|---|---|
| טריגר | קבוע | קבוע |
| קריאת קובץ | תמיד | **רק כשצריך** |
| בדיקת ספק / כפילות / היסטוריה | תמיד, באותו סדר | **לפי שיקול הסוכן** |
| בקרות אימות (סעיף 10 ב-SPEC) | ב-Router | **בתוך הכלי `save_invoice`**. הן רצות תמיד, והסוכן לא יכול לדלג עליהן |
| שמירה וארכיון | קבוע | דרך כלי |
| תווית "Processed" | קבוע | קבוע |

> **עיקרון תכנון:** את מה שחייב לקרות **תמיד**, כמו בקרות, תיעוד ותווית, משאירים בקוד הקבוע. גמישות ניתנת לסוכן רק במקום שבו שיקול דעת מוסיף ערך.

---

## 6. רצף הרצה: מקרה בודד

דוגמה: ספק שולח חשבונית PDF על מנוי תוכנה.

```mermaid
sequenceDiagram
    autonumber
    participant V as 🏢 ספק
    participant G as 📧 Gmail
    participant M as ⚙️ Make (S1)
    participant DS as 🗄️ Data Store
    participant AI as 🤖 מודל AI
    participant D as 📁 Drive
    participant S as 📋 Sheets
    participant R as 👩‍💼 בודק/ת

    V->>G: מייל + חשבונית.pdf
    G->>G: מסנן ← תווית Invoices
    M->>G: (כל 15 דק׳) יש מיילים חדשים?
    G-->>M: מייל חדש + קובץ
    M->>DS: האם email_id קיים?
    DS-->>M: לא
    M->>DS: ספק מוכר? (vendors)
    DS-->>M: כן ← "תוכנה וענן"
    M->>AI: הנחיה + מייל + PDF
    AI-->>M: JSON (is_invoice=true, ...)
    M->>M: Parse + בקרות (חשבון, תאריך, כפילות)
    alt הכול תקין ו-confidence=high
        M->>D: שמירת PDF ← 2026/11/ספק
        M->>DS: רשומה: approved_auto
        M->>S: שורה חדשה
    else חריגה
        M->>D: שמירת PDF
        M->>DS: רשומה: needs_review
        M->>S: שורה חדשה (מסומנת)
        M->>R: 🔔 "חשבונית לבדיקה" + קישור
        R->>S: תיקון ואישור
    end
    M->>G: תווית Processed
```

---

## 7. בסיס הנתונים

### 7.1 מודל נתונים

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
        string category
        string confidence "high/medium/low"
        string reason
        string status
        string validation_errors
        string file_url "קישור ל-Drive"
        datetime processed_at
        string reviewed_by
        datetime reviewed_at
    }
    VENDORS {
        string sender_email PK
        string vendor_name
        string default_category
        string added_by
        date added_at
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
```

### 7.2 שינויים נדרשים ב-Data Store הקיים
בתרחיש הקיים נשמרים השדות: `subject`, `sender`, `received_date`, `is_invoice`, `supplier`, `amount`, `reason`.

| פעולה | שדות |
|---|---|
| ✅ להשאיר | `subject`, `sender`, `received_date`, `is_invoice`, `reason` |
| 🔄 להחליף | `supplier` ← `vendor_name`; `amount` ← `total_amount` |
| ➕ להוסיף | `invoice_date`, `invoice_number`, `subtotal`, `vat_amount`, `currency`, `category`, `confidence`, `status`, `validation_errors`, `file_url`, `processed_at`, `reviewed_by`, `reviewed_at`, `source` |
| ⚠️ לתקן | `is_invoice` נשמר היום כטקסט של קטגוריה ("חשבונית" / "לא חשבונית"). יש להמיר לערך בוליאני `true/false` |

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
    exported --> [*]
    rejected --> [*]
    duplicate --> [*]
```

---

## 9. מה עושים עם הפלט

ה-JSON שהסוכן מחזיר הוא **חומר גלם**. כך הוא מנוצל:

| # | יעד | מה נשלח | למי | מתי | ערך עסקי |
|---|---|---|---|---|---|
| 1 | **Data Store** | הרשומה המלאה | המערכת | מיד | זיכרון, מניעת כפילויות |
| 2 | **Google Sheets** | שורה לכל חשבונית | מנהל/ת החשבונות | מיד | טבלת עבודה אחת במקום תיבת דואר |
| 3 | **Google Drive** | הקובץ המקורי, בשם אחיד:<br/>`2026-11-15_ספק_INV-004512.pdf` | כולם (קריאה) | מיד | ארכיון מסודר ומוכן לביקורת |
| 4 | **התראה** | "חשבונית לבדיקה: [ספק], [סכום], [סיבה], [קישור]" | בודק/ת | מיד, רק בחריגה | טיפול מהיר בחריגים |
| 5 | **דשבורד** | נתונים מצטברים | הנהלה וכספים | בזמן אמת | שליטה בהוצאות |
| 6 | **דוח חודשי** | Excel עם כל החשבוניות המאושרות, סיכום לפי קטגוריה וקישורים לקבצים | רו"ח | ה-1 בחודש | סגירת חודש מהירה |
| 7 | **תווית Gmail** | `Invoices-Processed` | — | מיד | ברור בתיבה מה כבר טופל |

> **שלב עתידי:** העברה אוטומטית לתוכנת הנהלת החשבונות דרך API, **רק** לרשומות `approved_*`. [דורש בדיקה אם התוכנה תומכת]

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
| סך הוצאות החודש | סכום `total_amount` (ILS), רק רשומות `approved_*` | הנהלה |
| מס׳ חשבוניות | ספירת `is_invoice = true` | כספים |
| ממתינות לבדיקה | ספירת `status = needs_review` | בודק/ת |
| % אוטומטי | `approved_auto` חלקי כל החשבוניות | מנהל/ת המערכת (איכות הסוכן) |
| לפי קטגוריה | סכום לפי `category` | הנהלה, תקציב |
| מגמה | סכום לפי חודש של `invoice_date` | הנהלה |
| ספקים מובילים | סכום לפי `vendor_name` | רכש |
| איכות הסוכן | התפלגות `confidence` ושיעור תיקונים | שיפור ההנחיה |

> **הערה על מטבעות:** סכומים ב-USD/EUR מוצגים בנפרד, או מומרים לפי שער יציג. מקור השער ותאריך ההמרה דורשים החלטה של מנהל/ת החשבונות.

---

## 11. טיפול בשגיאות

| תקלה | זיהוי | טיפול אוטומטי | בסוף |
|---|---|---|---|
| המודל החזיר טקסט שאינו JSON | Parse JSON נכשל | ניסיון חוזר אחד (Error Handler: Retry) | `status = error` והתראה |
| שירות ה-AI לא זמין / חריגה ממכסה | שגיאת API | Break: Make מנסה שוב מאוחר יותר | התראה למנהל/ת המערכת |
| PDF מוצפן או לא קריא | אין טקסט | ממשיכים עם גוף המייל בלבד | `confidence: low` ו-`needs_review` |
| Gmail / Drive / Sheets נכשל | שגיאת חיבור | Retry | התראה |
| מייל עם כמה חשבוניות | יותר מקובץ אחד | Iterator: רשומה לכל קובץ (המפתח `email_id` + מס׳ קובץ) | — |
| תרחיש נעצר | Make משבית תרחיש אחרי שגיאות חוזרות | — | התראת מערכת של Make לבעלים |

---

## 12. Make לעומת Anthropic: השוואת פלטפורמות

המטלה מאפשרת להריץ את הסוכן ב-Make או ב-Anthropic. **הארכיטקטורה המומלצת משלבת את שתיהן:** Make הוא "מערכת העצבים" (טריגרים, חיבורים, זרימה), ו-Claude הוא "המוח" (הבנת המסמך).

| היבט | Make בלבד (AI Tools) | Make + Anthropic Claude | Anthropic בלבד (קוד / Agent SDK) |
|---|---|---|---|
| טריגרים וחיבורים ל-Gmail, Drive ו-Sheets | ✅ מובנה | ✅ מובנה | ❌ דורש פיתוח |
| קריאת PDF | מוגבל | ✅ Claude קורא PDF ותמונות | ✅ |
| איכות חילוץ בעברית | טובה | גבוהה | גבוהה |
| שליטה בהנחיה ובפורמט JSON | בינונית | גבוהה | מלאה |
| נדרש ידע בתכנות | לא | לא | כן |
| תחזוקה | קלה | קלה | דורשת מפתח/ת |
| **התאמה לשלב הנוכחי** | ✅ אב-טיפוס (קיים) | ⭐ **מומלץ** | לשלב מתקדם |

---

## 13. מצב קיים מול מצב יעד

```mermaid
flowchart LR
    subgraph NOW[✅ קיים היום]
        direction TB
        n1[Gmail<br/>label:Invoices-Test] --> n2[AI Categorize<br/>חשבונית / לא] --> n3[(Data Store<br/>7 שדות)]
    end
    subgraph TARGET[🎯 מצב יעד]
        direction TB
        t1[Gmail + Drive] --> t2[בדיקת כפילות<br/>+ vendors] --> t3[🤖 Claude<br/>סיווג + חילוץ JSON] --> t4[בקרות + Router] --> t5[(Data Store + Sheets)]
        t4 --> t6[Drive ארכיון]
        t4 --> t7[🔔 התראות]
        t5 --> t8[📊 דשבורד]
        t5 --> t9[📑 דוח חודשי]
    end
    NOW ==>|שדרוג בשלבים| TARGET
```

### 13.1 סדר העבודה המומלץ
1. **חילוץ:** החלפת ההנחיה והוספת Parse JSON. עדכון שדות Data Store.
2. **קבצים:** קריאת PDF ושמירה ב-Drive.
3. **בקרות:** Router, בדיקות וסטטוסים.
4. **תצוגה:** Sheets ודשבורד Looker Studio.
5. **אוטומציה מלאה:** התראות (S4), סגירת חודש (S3) וסנכרון תיקונים (S2).

---

## 14. החלטות פתוחות
1. תדירות הבדיקה של הטריגר (15 דקות?) לעומת עלות פעולות Make. [דורש החלטה לפי התוכנית]
2. ערוץ ההתראות: מייל או Slack?
3. מי מקבל את הדוח החודשי ובאיזה פורמט?
4. האם להשתמש ב-Data Store וגם ב-Sheets, או רק ב-Sheets בשלב הראשון?
5. מקור שער החליפין להמרת מטבע בדשבורד.
6. גישה לדשבורד: מי רשאי לצפות?
