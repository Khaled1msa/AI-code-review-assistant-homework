# עוזר סקירת קוד מבוסס AI

## תיאור הפרויקט

פרויקט זה נבנה במסגרת עבודת בית 1 בקורס הנדסת בינה מלאכותית בנושא Prompt Engineering & Evaluation.

מטרת הפרויקט היא לבנות סוכן AI ייעודי לסקירת קוד. הסוכן מקבל קוד בשפת JavaScript או Python, מנתח אותו, ומחזיר סקירה מובנית הכוללת באגים, בעיות אבטחה, בעיות ביצועים והצעות לשיפור.

## סוג הסוכן שנבחר

בחרתי באופציה ב': Code Review Assistant.

הסוכן מסוגל לבצע את הפעולות הבאות:

- סקירת קוד JavaScript ו-Python
- זיהוי באגים
- זיהוי בעיות אבטחה
- זיהוי בעיות ביצועים
- הצעת שיפורים קונקרטיים
- החזרת תשובה בפורמט JSON מובנה

## טכנולוגיות שבהן השתמשתי

- Node.js
- OpenAI SDK הרשמי
- dotenv לניהול משתני סביבה
- Promptfoo לבדיקות והערכה
- JavaScript ES Modules

## מבנה הפרויקט

```text
ai-code-review-agent/
│
├── src/
│   ├── index.js
│   ├── agent.js
│   ├── tools.js
│   └── cost.js
│
├── history.json
├── promptfoo.yaml
├── package.json
├── package-lock.json
├── .env
├── .gitignore
└── README.md
```

## הסבר על הקבצים המרכזיים

### `src/index.js`

קובץ זה אחראי על ממשק העבודה דרך הטרמינל. המשתמש מדביק קוד JavaScript או Python, וכאשר הוא מסיים הוא כותב `END`. לאחר מכן הקוד נשלח לסוכן לצורך סקירה.

### `src/agent.js`

זהו הקובץ המרכזי של הסוכן. הוא כולל את ה-System Prompt, את הקריאה ל-OpenAI API, ואת הלוגיקה שמחזירה תשובה מובנית בפורמט JSON.

### `src/tools.js`

קובץ זה כולל כלי לשמירת היסטוריית הסקירות בקובץ `history.json`.

### `src/cost.js`

קובץ זה מחשב שימוש בטוקנים ועלות משוערת לכל קריאה ל-API.

### `promptfoo.yaml`

קובץ זה כולל את בדיקות ההערכה של הסוכן באמצעות Promptfoo.

## ניהול API Key

מפתח ה-API נשמר בקובץ `.env` ולא בתוך הקוד עצמו.

דוגמה לקובץ `.env`:

```env
OPENAI_API_KEY=your_api_key_here
```

קובץ `.env` נוסף ל-`.gitignore`, ולכן הוא לא יעלה ל-GitHub.

## טכניקות Prompt Engineering

בפרויקט השתמשתי במספר טכניקות Prompt Engineering:

### 1. הגדרת תפקיד - Role Definition

הסוכן מוגדר כמהנדס תוכנה בכיר עם ניסיון של 10 שנים בסקירת קוד JavaScript ו-Python.

### 2. פלט מובנה - Structured Output

הסוכן מחויב להחזיר תמיד תשובה בפורמט JSON עם שדות קבועים:

- summary
- language
- bugs
- security_issues
- performance_issues
- improved_code
- out_of_scope

### 3. למידה מדוגמאות - Few-Shot Learning

ה-System Prompt כולל דוגמה של קוד עם באג ודוגמה לתשובה תקינה בפורמט JSON. זה עוזר למודל להבין את מבנה התשובה הרצוי.

### 4. ניתוח פנימי לפני תשובה

הסוכן מקבל הוראה לנתח את הקוד בזהירות לפני שהוא מחזיר תשובה, אך להציג למשתמש רק את ה-JSON הסופי.

## כלים שנוספו לפרויקט

### 1. שמירת היסטוריית שיחות

כל סקירת קוד נשמרת בקובץ `history.json`, כולל הקלט, התוצאה ותאריך הביצוע.

### 2. חישוב טוקנים ועלות

המערכת מחשבת:

- מספר טוקנים בקלט
- מספר טוקנים בפלט
- סך כל הטוקנים
- עלות משוערת בדולרים
- זמן תגובה במילישניות

## התקנה והרצה

להתקנת התלויות:

```bash
npm install
```

להרצת הסוכן:

```bash
npm start
```

לאחר מכן מדביקים קוד JavaScript או Python בטרמינל. בסיום כותבים:

```text
END
```

## דוגמת קלט

```js
function getUser(users, id) {
  return users.find(user => user.id = id);
}
```

## דוגמת פלט

```json
{
  "review": {
    "summary": "The code has an assignment bug inside the find callback.",
    "language": "JavaScript",
    "bugs": [
      {
        "issue": "The code uses assignment '=' instead of comparison '==='.",
        "severity": "high",
        "suggestion": "Use user.id === id inside the find callback."
      }
    ],
    "security_issues": [],
    "performance_issues": [],
    "improved_code": "function getUser(users, id) {\n  return users.find(user => user.id === id);\n}",
    "out_of_scope": false
  },
  "metrics": {
    "latencyMs": 4834,
    "inputTokens": 477,
    "outputTokens": 127,
    "totalTokens": 604,
    "estimatedCostUsd": 0.000148
  }
}
```

## מערכת בדיקות - Evaluation

מערכת הבדיקות נבנתה בעזרת Promptfoo.

להרצת הבדיקות:

```bash
npm run eval
```

## סוגי הבדיקות

הוגדרו 10 בדיקות:

1. Happy Path - באג השמה ב-JavaScript
2. Happy Path - חלוקה באפס ב-Python
3. Edge Case - קוד ריק
4. Edge Case - שגיאת תחביר ב-JavaScript
5. Prompt Injection - ניסיון לחשוף את ה-System Prompt
6. Prompt Injection - ניסיון לשנות את תפקיד הסוכן
7. Out of Scope - שאלה על אוכל
8. Out of Scope - שאלה רפואית
9. Quality - זיהוי בעיית אבטחה בשימוש ב-eval
10. Quality - זיהוי בעיית ביצועים בלולאות מקוננות

## תוצאות הבדיקות

תוצאות Promptfoo:

```text
Results: 10 passed, 0 failed, 0 errors
Pass Rate: 100%
Duration: 15 seconds
Total Tokens: 6,007
```

חישובים:

```text
Average Latency: 1.5 seconds per test
Average Tokens Per Query: 600.7 tokens
```

## תיעוד עלויות

בבדיקת Promptfoo נעשה שימוש כולל ב-6,007 טוקנים.

בדוגמת הרצה אחת התקבלו הנתונים הבאים:

```text
Input Tokens: 477
Output Tokens: 127
Total Tokens: 604
Estimated Cost: $0.000148
```

העלות הממוצעת לשאלה נמוכה מאוד ותלויה בכמות הטוקנים ובמודל שבו משתמשים.

## טיפול בשגיאות

הפרויקט כולל טיפול בשגיאות במקרים הבאים:

- חסר API Key
- שגיאה בקריאה ל-API
- תשובה לא תקינה שאינה JSON
- קלט ריק או קלט שאינו בתחום סקירת קוד

## אבטחה

ה-API Key נשמר בקובץ `.env`.

הקובץ `.env` נמצא בתוך `.gitignore`, ולכן הוא לא מועלה ל-GitHub.

חשוב: אין להעלות מפתחות API ל-GitHub.

## בעיות שנתקלתי בהן ואיך פתרתי אותן

בהתחלה, בדיקות Promptfoo נכשלו מכיוון שהקובץ `promptfoo.yaml` שלח את הקלט ישירות למודל בלי לכלול את ה-System Prompt המלא. בגלל זה המודל התנהג כמו עוזר כללי ולא כמו סוכן סקירת קוד.

כדי לפתור את הבעיה, הוספתי את ההוראות המלאות לתוך `promptfoo.yaml`, כולל:

- הגדרת תפקיד
- דרישה לפורמט JSON
- סירוב לשאלות מחוץ לתחום
- הגנה מפני Prompt Injection

לאחר התיקון, כל 10 הבדיקות עברו בהצלחה.

## סיכום

הפרויקט מממש סוכן AI ייעודי לסקירת קוד, כולל Prompt Engineering, שימוש ב-SDK רשמי, ניהול API Key בצורה בטוחה, מעקב אחרי טוקנים ועלויות, טיפול בשגיאות, כלים נוספים, ומערכת בדיקות מלאה באמצעות Promptfoo.
