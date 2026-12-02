**<span dir="rtl">אפיון פרונטאנד</span>**

**<span dir="rtl">מודול קריאות שירות</span>**

<span dir="rtl">המסמך מגדיר את כל מה שמפתח פרונטאנד צריך כדי לבנות את מודול קריאות השירות: כל מסך, רכיב, שדה, מצב, חוק תצוגה, אינטראקציה, קיצור מקלדת והנתונים שהממשק מקבל מהשרת. הוא נכתב על בסיס הדמו הלחיץ, ובכל מקום שיש סתירה בין הדמו למסמך, המסמך קובע.</span>

| **<span dir="rtl">פרט</span>**  | **<span dir="rtl">ערך</span>**                                                              |
|---------------------------------|---------------------------------------------------------------------------------------------|
| <span dir="rtl">גרסה</span>     | <span dir="rtl">3.0 (מחליפה את גרסה 2.0 ואת האפיון המקורי)</span>                           |
| <span dir="rtl">תאריך</span>    | <span dir="rtl">26/11/2026</span>                                                           |
| <span dir="rtl">כותב</span>     | <span dir="rtl">Liel, SolarSys</span>                                                       |
| <span dir="rtl">קהל</span>      | <span dir="rtl">מפתחי פרונטאנד</span>                                                       |
| <span dir="rtl">היקף</span>     | <span dir="rtl">פרונטאנד בלבד. הבק מופיע רק כחוזה הנתונים שהממשק מצפה לקבל (פרק 17).</span> |
| <span dir="rtl">דמו לחיץ</span> | <span dir="rtl">מצורף כקישור בפרק 2. כל צילומי המסך במסמך לקוחים ממנו.</span>               |
| <span dir="rtl">סטטוס</span>    | <span dir="rtl">טיוטה לאישור. כל הנחה שלא אושרה מסומנת ⚑ ומרוכזת בפרק 3.</span>             |

# <span dir="rtl">1. רקע, מטרות והיקף</span>

<span dir="rtl">המודול מחליף את שני המסכים במערכת הלגאסי (Magic xpa): **Service Calls Input** (רשימה עם פאנל צהוב) ו-**Service Call Insert** (טופס ירוק). המטרה איננה להעביר את המסכים לטכנולוגיה חדשה כמו שהם, אלא לבנות כלי עבודה נוח, מהיר ועמוק יותר, שמשתמש בכל הטכניקות המקובלות היום במערכות שירות מובילות.</span>

### <span dir="rtl">הבעיות במערכת הקיימת</span>

- <span dir="rtl">עיצוב צפוף בלי היררכיה, וכל השדות באותו משקל.</span>

- <span dir="rtl">אין תשובה מהירה לשאלות יומיומיות: מה פתוח, מה בחריגת SLA, מה לא משויך, מה מחכה לסגירה.</span>

- <span dir="rtl">בחירת אתר וטכנאי מרשימות ארוכות, בלי חיפוש חכם ובלי המלצה.</span>

- <span dir="rtl">מידע קריטי לא מוצג בזמן הפתיחה: הנחיות מיוחדות, חוזה, חסימה, היסטוריה, קריאה פתוחה קיימת לאותו אתר.</span>

- <span dir="rtl">טקסט חופשי שמערבב עברית ואנגלית מתהפך.</span>

- <span dir="rtl">אנשי קשר מוסתרים מאחורי כפתור "...", ותהליך חיוב הוא צ'קבוקס אחד בלי שלבים.</span>

- <span dir="rtl">Log, Mail, תמונות והערות נפתחים כחלונות נפרדים, בלי תמונה אחת של מה קרה בקריאה.</span>

### <span dir="rtl">מטרות</span>

1.  <span dir="rtl">פתיחת קריאה מהירה ונכונה, עם כל המידע על האתר מול העיניים.</span>

2.  <span dir="rtl">מסך בית שעונה במבט אחד על "מה בוער", ומאפשר לפעול על כמה קריאות בבת אחת.</span>

3.  <span dir="rtl">חיפוש אחד מהיר שמוצא כל דבר: קריאה, אתר, לקוח, איש קשר, טלפון, מספר סידורי של ממיר.</span>

4.  <span dir="rtl">כרטיס קריאה אחד שמרכז פרטים, צעד הבא, אנשי קשר, תמונות, חיוב והיסטוריית פעולות.</span>

5.  <span dir="rtl">חיוב כחריג: רוב הלקוחות בחוזה ומחויבים אוטומטית, והממשק מציף רק קריאות שדורשות חיוב נפרד.</span>

### <span dir="rtl">משתמשים</span>

| **<span dir="rtl">תפקיד</span>**          | **<span dir="rtl">מה עושה במודול</span>**                                                                               |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| <span dir="rtl">תמיכה (Support)</span>    | <span dir="rtl">פותחת ומעדכנת קריאות, משייכת ומתזמנת טכנאים, שולחת מיילים, סוגרת קריאות, מקדמת שלבי חיוב 1 עד 3.</span> |
| <span dir="rtl">טכנאי (Technician)</span> | <span dir="rtl">צופה בקריאות שלו, ממלא תיאור תיקון, מעלה תמונות ומסמן Done. מסך מובייל ייעודי מתוכנן לשלב הבא.</span>   |
| <span dir="rtl">חיוב (Billing)</span>     | <span dir="rtl">ממלא סכום, PO ומספר חשבונית לקריאות מחוץ לחוזה, ומקדם ל-Invoiced.</span>                                |
| <span dir="rtl">מנהל (Admin)</span>       | <span dir="rtl">כל הפעולות, ובנוסף מחיקה, פתיחה מחדש של קריאה סגורה וניהול רשימות.</span>                               |

### <span dir="rtl">היקף השלב הזה</span>

| **<span dir="rtl">בפנים</span>**                                             | **<span dir="rtl">בחוץ (שלב הבא)</span>**                                  |
|------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| <span dir="rtl">מסך בית: KPI, לשוניות סטטוס, סינון, טבלה, בחירה מרובה</span> | <span dir="rtl">אפליקציית טכנאי במובייל</span>                             |
| <span dir="rtl">חיפוש גלובלי בבר העליון</span>                               | <span dir="rtl">יומן תזמון טכנאים (לוח זמנים חזותי)</span>                 |
| <span dir="rtl">כרטיס קריאה כחלון גדול מעל הרשימה</span>                     | <span dir="rtl">הפקת חשבונית מתוך המודול</span>                            |
| <span dir="rtl">פתיחת קריאה (שני שלבים) ועדכון קריאה</span>                  | <span dir="rtl">פתיחת קריאה אוטומטית מהתראות ניטור</span>                  |
| <span dir="rtl">אנשי קשר וכרטיס איש קשר</span>                               | <span dir="rtl">עריכת אנשי קשר והנחיות מיוחדות (נעשית בהגדרות האתר)</span> |
| <span dir="rtl">שליחת מייל מתוך המערכת</span>                                | <span dir="rtl">שיחות טלפון מתוך המערכת (לא יהיו בכלל)</span>              |
| <span dir="rtl">תמונות: צפייה, העלאה, תיוג</span>                            | <span dir="rtl">ניהול רשימות (סוגים, אבחנות) – ראו פרק 19</span>           |
| <span dir="rtl">תהליך חיוב לקריאות מחוץ לחוזה</span>                         |                                                                            |
| <span dir="rtl">ייצוא לאקסל</span>                                           |                                                                            |

# <span dir="rtl">2. איך לעבוד עם המסמך והדמו</span>

<span dir="rtl">הדמו הוא אב טיפוס לחיץ עם נתוני דוגמה. הוא מראה את העיצוב, הזרימות וההתנהגויות. המסמך מגדיר את הכללים, הנתונים ומצבי הקצה שהדמו לא מראה.</span>

[<u>פתיחת הדמו: SolarSys Service Calls Demo</u>](https://claude.ai/artifact/A5SVnAwCfv2W7iFnMLRNCH)

> <span dir="rtl">הקישור פרטי עד שמשתפים אותו. לפני שליחת המסמך למפתחים יש לשתף את הדמו מתוך claude.ai.</span>

### <span dir="rtl">מה בדמו אמיתי ומה מזויף</span>

| **<span dir="rtl">בדמו</span>**                                      | **<span dir="rtl">בפיתוח</span>**                                           |
|----------------------------------------------------------------------|-----------------------------------------------------------------------------|
| <span dir="rtl">הנתונים יושבים בזיכרון הדפדפן ומתאפסים ברענון</span> | <span dir="rtl">הנתונים מגיעים מהשרת לפי חוזה הנתונים (פרק 17)</span>       |
| <span dir="rtl">סינון, מיון וחיפוש נעשים בדפדפן על 22 קריאות</span>  | <span dir="rtl">סינון, מיון, עימוד וחיפוש נעשים בשרת</span>                 |
| <span dir="rtl">שליחת מייל רק נרשמת ב-Activity</span>                | <span dir="rtl">השרת שולח את המייל ומחזיר הצלחה או כישלון</span>            |
| <span dir="rtl">תמונות נשמרות כ-data URL בזיכרון</span>              | <span dir="rtl">העלאה לשרת עם התקדמות, ותמונות ממוזערות מהשרת</span>        |
| <span dir="rtl">ייצוא מעתיק את הנתונים ללוח</span>                   | <span dir="rtl">השרת מייצר קובץ xlsx להורדה</span>                          |
| <span dir="rtl">חישובי SLA, עדיפות והמלצת חיוב בדפדפן</span>         | <span dir="rtl">השרת מחשב. הפרונט מציג ומחשב תצוגה מקדימה בטופס בלבד</span> |
| <span dir="rtl">סוגי קריאה, אבחנות ואנשי קשר – נתוני דוגמה</span>    | <span dir="rtl">הרשימות האמיתיות מגיעות מטבלאות lookup</span>               |
| <span dir="rtl">התאריך והשעה בשדות מוצגים לפי שפת הדפדפן</span>      | <span dir="rtl">תמיד dd/mm/yy ו-24 שעות (סעיף 4.2)</span>                   |

### <span dir="rtl">מוסכמות</span>

- <span dir="rtl">שמות של מסכים, כפתורים ושדות כתובים באנגלית, בדיוק כפי שיופיעו בממשק.</span>

- <span dir="rtl">⚑ מסמן הנחה שעוד לא אושרה. ההנחות מרוכזות בפרק 3.</span>

- <span dir="rtl">טקסט בגופן</span> קוד <span dir="rtl">הוא שם טכני: פרמטר, שדה, רכיב או endpoint.</span>

# <span dir="rtl">3. הנחות לאישור ⚑</span>

<span dir="rtl">אלה ההחלטות שהמסמך והדמו נשענים עליהן ועוד לא אושרו. שינוי בכל אחת מהן משפיע על הסעיפים שמצוינים לידה.</span>

| **<span dir="rtl">\#</span>** | **<span dir="rtl">נושא</span>**               | **<span dir="rtl">הנחה</span>**                                                                                                                                        | **<span dir="rtl">משפיע על</span>**     |
|-------------------------------|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| <span dir="rtl">A1</span>     | <span dir="rtl">שפת הממשק</span>              | <span dir="rtl">תוויות באנגלית, כיוון LTR (כמו בלגאסי). התוכן בעברית.</span>                                                                                           | <span dir="rtl">הכל</span>              |
| <span dir="rtl">A2</span>     | <span dir="rtl">סטטוסים</span>                | <span dir="rtl">Open (בתהליך), Price quote (הצעת מחיר), Scheduled (לביצוע), Done (הטכנאי סיים), Closed (סגורה).</span>                                                 | <span dir="rtl">15.5</span>             |
| <span dir="rtl">A3</span>     | <span dir="rtl">מעברי סטטוס</span>            | <span dir="rtl">לפי הטבלה בסעיף 15.5.</span>                                                                                                                           | <span dir="rtl">8, 13, 14</span>        |
| <span dir="rtl">A4</span>     | <span dir="rtl">סוגי קריאה</span>             | <span dir="rtl">17 סוגים בדמו הם דוגמה. 4 הנפוצים: Breakdown, Periodic maintenance, Work, Annual inspection.</span>                                                    | <span dir="rtl">12.4</span>             |
| <span dir="rtl">A5</span>     | <span dir="rtl">אבחנות מנטר</span>            | <span dir="rtl">Inverter fault, String fault, No production, Low production, Communication issue, Grid / AC breaker, Meter issue, Physical damage, None, Other.</span> | <span dir="rtl">12.5</span>             |
| <span dir="rtl">A6</span>     | <span dir="rtl">Reported by customer</span>   | <span dir="rtl">השדה "אבחנת לקוח" מהלגאסי נשמר, כרשימה סגורה ולא חובה.</span>                                                                                          | <span dir="rtl">12.5</span>             |
| <span dir="rtl">A7</span>     | <span dir="rtl">חיוב</span>                   | <span dir="rtl">רוב הקריאות בחוזה ומחויבות אוטומטית. חיוב נפרד מומלץ רק בשלושה מצבים (סעיף 15.3).</span>                                                               | <span dir="rtl">6.3, 12.10, 15.3</span> |
| <span dir="rtl">A8</span>     | <span dir="rtl">SLA</span>                    | <span dir="rtl">השרת מחשב מועד יעד. ההנחה: שעות שעון מרגע הפתיחה.</span>                                                                                               | <span dir="rtl">15.1</span>             |
| <span dir="rtl">A9</span>     | <span dir="rtl">אנשי קשר</span>               | <span dir="rtl">שתי רמות: אתר ולקוח. אנשי קשר של לקוח משותפים לכל האתרים שלו.</span>                                                                                   | <span dir="rtl">9</span>                |
| <span dir="rtl">A10</span>    | <span dir="rtl">שיחות</span>                  | <span dir="rtl">אין חיוג מתוך המערכת. מציגים מספר עם העתקה, ושולחים מייל.</span>                                                                                       | <span dir="rtl">9, 10</span>            |
| <span dir="rtl">A11</span>    | <span dir="rtl">מייל</span>                   | <span dir="rtl">נשלח בפתיחה ובשינוי מועד, לאנשי הקשר שמסומנים "Updates". ברירת מחדל: איש הקשר הראשי.</span>                                                            | <span dir="rtl">10, 12, 13</span>       |
| <span dir="rtl">A12</span>    | <span dir="rtl">אתר חסום</span>               | <span dir="rtl">חסימה מוחלטת. אי אפשר לפתוח קריאה, גם לא באישור מנהל.</span>                                                                                           | <span dir="rtl">12.3</span>             |
| <span dir="rtl">A13</span>    | <span dir="rtl">תמונות</span>                 | <span dir="rtl">JPG, PNG, HEIC, עד 20MB לתמונה, עד 30 תמונות לקריאה. דחיסה בדפדפן לצלע ארוכה של 2560px.</span>                                                         | <span dir="rtl">11</span>               |
| <span dir="rtl">A14</span>    | <span dir="rtl">מספר קריאה</span>             | <span dir="rtl">S + שנה (2 ספרות) + 5 ספרות רצות, למשל S2608413. מוקצה בשרת.</span>                                                                                    | <span dir="rtl">6, 12</span>            |
| <span dir="rtl">A15</span>    | <span dir="rtl">מועד ברירת מחדל</span>        | <span dir="rtl">יום העבודה הבא 08:00–12:00. שישי ושבת מדולגים.</span>                                                                                                  | <span dir="rtl">12.8</span>             |
| <span dir="rtl">A16</span>    | <span dir="rtl">עריכה אחרי Done/Closed</span> | <span dir="rtl">Done ניתן לעריכה. Closed נעול, חוץ משדות החיוב (לחיוב) ופתיחה מחדש (למנהל).</span>                                                                     | <span dir="rtl">13</span>               |
| <span dir="rtl">A17</span>    | <span dir="rtl">תפקידים</span>                | <span dir="rtl">Support, Technician, Billing, Admin. ההרשאות מגיעות מהשרת.</span>                                                                                      | <span dir="rtl">4.7</span>              |

# <span dir="rtl">4. עקרונות כלליים</span>

## <span dir="rtl">4.1 שפה, כיוון וטקסט מעורב</span>

- <span dir="rtl">הממשק LTR. כל המחרוזות בקובץ i18n אחד, כדי לאפשר תרגום בהמשך.</span>

- <span dir="rtl">כל ערך שמגיע מהנתונים (שם אתר, לקוח, טכנאי, איש קשר, כתובת, תיאור, כיתוב תמונה) מוצג דרך רכיב</span> BidiText <span dir="rtl">עם</span> dir="auto" <span dir="rtl">ו-</span>unicode-bidi: plaintext<span dir="rtl">.</span>

- <span dir="rtl">ערך של שורה אחת מיושר לשמאל (</span>text-align: left<span dir="rtl">), כדי שעמודות ייראו ישרות גם בעברית.</span>

- <span dir="rtl">טקסט מרובה שורות מיושר לפי כיוון כל פסקה (</span>text-align: start<span dir="rtl">).</span>

- <span dir="rtl">כל</span> input <span dir="rtl">ו-</span>textarea <span dir="rtl">של טקסט חופשי:</span> dir="auto"<span dir="rtl">.</span>

- <span dir="rtl">בתוך טקסט עברי שנוצר אוטומטית (למשל תבנית מייל), טווחי תאריך ושעה עטופים ב-LRI/PDI (U+2066, U+2069) כדי שלא יתהפכו.</span>

> <span dir="rtl">בדיקת חובה: "ממיר SMA STP 110 קוד 3501 לא מייצר מאז 06:30." מוצג בסדר הנכון בטופס, בכרטיס, בהיסטוריה, בחיפוש ובקובץ האקסל.</span>

## <span dir="rtl">4.2 תאריכים, שעות ומספרים</span>

| **<span dir="rtl">סוג</span>**          | **<span dir="rtl">פורמט</span>**               | **<span dir="rtl">דוגמה</span>**            |
|-----------------------------------------|------------------------------------------------|---------------------------------------------|
| <span dir="rtl">תאריך</span>            | <span dir="rtl">dd/mm/yy</span>                | <span dir="rtl">26/11/26</span>             |
| <span dir="rtl">תאריך קצר (טבלה)</span> | <span dir="rtl">dd/mm</span>                   | <span dir="rtl">26/11</span>                |
| <span dir="rtl">תאריך ושעה</span>       | <span dir="rtl">dd/mm/yy HH:mm</span>          | <span dir="rtl">26/11/26 17:12</span>       |
| <span dir="rtl">חלון שעות</span>        | <span dir="rtl">HH:mm–HH:mm</span>             | <span dir="rtl">08:00–12:00</span>          |
| <span dir="rtl">משך (SLA)</span>        | <span dir="rtl">Xm / Xh Ym / Xd Yh</span>      | <span dir="rtl">45m · 7h 40m · 1d 4h</span> |
| <span dir="rtl">גודל מערכת</span>       | <span dir="rtl">מספר + kWp, מפריד אלפים</span> | <span dir="rtl">1,250 kWp</span>            |
| <span dir="rtl">סכום</span>             | <span dir="rtl">₪ + 2 ספרות עשרוניות</span>    | <span dir="rtl">₪1,450.00</span>            |

<span dir="rtl">אזור הזמן תמיד Asia/Jerusalem. בוררי תאריך ושעה הם רכיבים של מערכת העיצוב ולא ה-input של הדפדפן, כדי שהפורמט לא יהיה תלוי בשפת הדפדפן. שעה נבחרת בקפיצות של 30 דקות.</span>

## <span dir="rtl">4.3 מערכת עיצוב</span>

<span dir="rtl">הצבעים לקוחים מהמותג של SolarSys. רקע בהיר בלבד: המערכת לא עוברת למצב כהה גם כשהדפדפן או מערכת ההפעלה מוגדרים כך (</span>color-scheme: light only<span dir="rtl">), ושדות הקלט ופסי הגלילה מעוצבים במפורש.</span>

| **<span dir="rtl">Token</span>**                  | **<span dir="rtl">ערך</span>**                                                                               | **<span dir="rtl">שימוש</span>**                                     |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| <span dir="rtl">--primary</span>                  | <span dir="rtl">\#2D52A0</span>                                                                              | <span dir="rtl">כפתור ראשי, קישורים, פוקוס, לשונית פעילה</span>      |
| <span dir="rtl">--primary-dark</span>             | <span dir="rtl">\#1F3B78</span>                                                                              | <span dir="rtl">כותרות, hover על כפתור ראשי, סרגל בחירה מרובה</span> |
| <span dir="rtl">--primary-50 / 100 / 200</span>   | <span dir="rtl">\#EEF2FA / \#D6DEEF / \#C9D3E8</span>                                                        | <span dir="rtl">רקע נבחר, פוקוס, מסגרות</span>                       |
| <span dir="rtl">--text / --muted / --faint</span> | <span dir="rtl">\#333333 / \#6B6B6B / \#8C9BB8</span>                                                        | <span dir="rtl">טקסט ראשי, משני, placeholder</span>                  |
| <span dir="rtl">--line / --bg / --bg2</span>      | <span dir="rtl">\#E1E7F2 / \#F3F6FB / \#F6F8FC</span>                                                        | <span dir="rtl">קווים, רקע עמוד, רקע משני</span>                     |
| <span dir="rtl">פס מותג</span>                    | <span dir="rtl">\#FAB719 · \#E61B7A · \#2DA948 · \#2D52A0</span>                                             | <span dir="rtl">פס דק של 3px בראש העמוד</span>                       |
| <span dir="rtl">סטטוסים</span>                    | <span dir="rtl">Open כחול · Price quote מג'נטה · Scheduled ענבר · Done ירוק · Closed אפור</span>             | <span dir="rtl">StatusBadge</span>                                   |
| <span dir="rtl">SLA</span>                        | <span dir="rtl">ok ירוק · risk ענבר · overdue אדום · none אפור · Met/Missed מסגרת</span>                     | <span dir="rtl">SlaTag</span>                                        |
| <span dir="rtl">גופנים</span>                     | <span dir="rtl">Roboto (לטינית) + Heebo (עברית) באותו font-family</span>                                     |                                                                      |
| <span dir="rtl">טיפוגרפיה</span>                  | <span dir="rtl">כותרת עמוד 20/600 · כותרת כרטיס 22/600 · כותרת קופסה 13/600 · גוף 13/400 · כיתוב 11.5</span> |                                                                      |
| <span dir="rtl">רדיוס</span>                      | <span dir="rtl">8px שדות וכפתורים · 12px קופסאות · 14px חלונות</span>                                        |                                                                      |
| <span dir="rtl">גובה</span>                       | <span dir="rtl">שדה וכפתור 36px · כפתור קטן 30px · שורת טבלה כ-54px</span>                                   |                                                                      |
| <span dir="rtl">אייקונים</span>                   | <span dir="rtl">סט קווי אחיד (למשל Lucide), 15px, קו 2px</span>                                              | <span dir="rtl">אין אימוג'י בממשק</span>                             |

## <span dir="rtl">4.4 טעינה, ריק, שגיאה והודעות</span>

- <span dir="rtl">**טעינה ראשונה** של אזור: skeleton בצורת התוכן.</span>

- <span dir="rtl">**טעינה חוזרת** (סינון, עמוד): התוכן הקודם נשאר באטימות 60% ופס התקדמות דק מעל הטבלה.</span>

- <span dir="rtl">**ריק:** הודעה במרכז והצעת פעולה, למשל "No service calls match these filters" עם Clear all filters.</span>

- <span dir="rtl">**שגיאה באזור:** באנר אדום בתוך האזור עם Retry. שגיאה באזור אחד לא מפילה את המסך.</span>

- <span dir="rtl">**פעולה שנשלחת לשרת:** הכפתור עובר למצב טעינה ("Saving…") ונחסם ללחיצה כפולה.</span>

- <span dir="rtl">**Toast:** בפינה הימנית התחתונה, נעלם אחרי 4 שניות. Toast עם Undo נשאר 8 שניות. שגיאה לא נעלמת לבד.</span>

- <span dir="rtl">**אין חיבור:** פס עליון "You are offline. Changes will be sent when you reconnect" (⚑ לשלב הזה מספיק לחסום שמירה ולהציג הודעה).</span>

- <span dir="rtl">**התנגשות:** אם הקריאה השתנתה בשרת מאז שנפתחה לעריכה, השרת מחזיר 409. מוצג חלון "This call was changed by X at HH:mm" עם Reload ו-Overwrite (Overwrite רק למנהל).</span>

## <span dir="rtl">4.5 נגישות</span>

- <span dir="rtl">רכיבי button אמיתיים ו-label לכל שדה.</span>

- <span dir="rtl">אזור לחיצה מינימלי 36px.</span>

- <span dir="rtl">פוקוס נראה לעין: טבעת 3px בצבע --primary-100 ומסגרת --primary.</span>

- <span dir="rtl">חלונות: focus trap, Esc סוגר, הפוקוס חוזר לרכיב שפתח.</span>

- <span dir="rtl">Combobox ורשימות לפי תבנית ARIA, כולל aria-activedescendant.</span>

- <span dir="rtl">צבע אף פעם לא נושא מידע לבד: לכל תג יש טקסט.</span>

- <span dir="rtl">ניגודיות טקסט 4.5:1 לפחות.</span>

## <span dir="rtl">4.6 רספונסיביות</span>

| **<span dir="rtl">רוחב</span>**     | **<span dir="rtl">מסך בית</span>**                                           | **<span dir="rtl">כרטיס וטופס</span>**                              |
|-------------------------------------|------------------------------------------------------------------------------|---------------------------------------------------------------------|
| <span dir="rtl">1280px ומעלה</span> | <span dir="rtl">כל העמודות</span>                                            | <span dir="rtl">שתי עמודות: תוכן משמאל, צד 380–400px מימין</span>   |
| <span dir="rtl">900–1279px</span>   | <span dir="rtl">כרטיסי KPI נגללים לרוחב בשורה אחת. הטבלה נגללת לרוחב.</span> | <span dir="rtl">עמודה אחת. הצד יורד מתחת לתוכן.</span>              |
| <span dir="rtl">מתחת ל-900px</span> | <span dir="rtl">התפריט העליון מוסתר. הלשוניות נגללות לרוחב.</span>           | <span dir="rtl">כמו למעלה. כפתורי הכותרת עוברים לשורה שנייה.</span> |
| <span dir="rtl">מתחת ל-700px</span> | <span dir="rtl">מחוץ להיקף (מובייל בשלב הבא), אבל המסך לא נשבר</span>        | <span dir="rtl">שדות זוגיים נערמים</span>                           |

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/55b7f3a14158c628a916a79c7838510a75ebf31e.png" title="איור 1: מסך הבית ברוחב 768px" style="width:3.75in;height:6.34375in" alt="איור 1: מסך הבית ברוחב 768px" />

*<span dir="rtl">איור 1: מסך הבית ברוחב 768px</span>*

## <span dir="rtl">4.7 הרשאות</span>

<span dir="rtl">השרת מחזיר עם המשתמש רשימת הרשאות. פעולה בלי הרשאה **לא מוצגת**. פעולה מותרת שלא אפשרית כרגע **מוצגת נעולה עם tooltip** שמסביר למה. השרת אוכף בכל מקרה.</span>

| **<span dir="rtl">הרשאה</span>**                                  | **<span dir="rtl">Support</span>** | **<span dir="rtl">Technician</span>** | **<span dir="rtl">Billing</span>** | **<span dir="rtl">Admin</span>** |
|-------------------------------------------------------------------|------------------------------------|---------------------------------------|------------------------------------|----------------------------------|
| <span dir="rtl">call.create</span>                                | <span dir="rtl">✓</span>           |                                       |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.update</span>                                | <span dir="rtl">✓</span>           | <span dir="rtl">רק שלו</span>         |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.changeStatus</span>                          | <span dir="rtl">✓</span>           | <span dir="rtl">Done בלבד</span>      |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.close</span>                                 | <span dir="rtl">✓</span>           |                                       |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.reopen</span>                                |                                    |                                       |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.delete</span>                                |                                    |                                       |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.assign (כולל מרוכז)</span>                   | <span dir="rtl">✓</span>           |                                       |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.email</span>                                 | <span dir="rtl">✓</span>           | <span dir="rtl">✓</span>              | <span dir="rtl">✓</span>           | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.photos.add</span>                            | <span dir="rtl">✓</span>           | <span dir="rtl">✓</span>              |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">call.photos.delete</span>                         | <span dir="rtl">שלו</span>         | <span dir="rtl">שלו</span>            |                                    | <span dir="rtl">✓</span>         |
| <span dir="rtl">billing.advance (שלבים 1–3)</span>                | <span dir="rtl">✓</span>           |                                       | <span dir="rtl">✓</span>           | <span dir="rtl">✓</span>         |
| <span dir="rtl">billing.invoice (סכום, PO, חשבונית, שלב 4)</span> |                                    |                                       | <span dir="rtl">✓</span>           | <span dir="rtl">✓</span>         |
| <span dir="rtl">calls.export</span>                               | <span dir="rtl">✓</span>           |                                       | <span dir="rtl">✓</span>           | <span dir="rtl">✓</span>         |

## <span dir="rtl">4.8 ניתובים ומצב ב-URL</span>

| **<span dir="rtl">Route</span>**                          | **<span dir="rtl">מה מוצג</span>**                   | **<span dir="rtl">הערות</span>**                                                         |
|-----------------------------------------------------------|------------------------------------------------------|------------------------------------------------------------------------------------------|
| <span dir="rtl">/service-calls</span>                     | <span dir="rtl">מסך הבית</span>                      | <span dir="rtl">כל מצב הסינון ב-query string (סעיף 6.8)</span>                           |
| <span dir="rtl">/service-calls/S2608412</span>            | <span dir="rtl">מסך הבית + כרטיס הקריאה מעליו</span> | <span dir="rtl">קישור לשיתוף. Esc או סגירה חוזרים ל-/service-calls עם הסינון שהיה</span> |
| <span dir="rtl">/service-calls/S2608412?tab=photos</span> | <span dir="rtl">כרטיס בלשונית מסוימת</span>          | <span dir="rtl">tab: overview \| activity \| photos \| history</span>                    |
| <span dir="rtl">/service-calls/S2608412/edit</span>       | <span dir="rtl">טופס עדכון</span>                    |                                                                                          |
| <span dir="rtl">/service-calls/new</span>                 | <span dir="rtl">פתיחת קריאה, שלב 1</span>            |                                                                                          |
| <span dir="rtl">/service-calls/new?site=1001042</span>    | <span dir="rtl">פתיחת קריאה, שלב 2 לאתר מסוים</span> | <span dir="rtl">לשימוש מדף האתר ומכרטיס איש קשר</span>                                   |
| <span dir="rtl">/service-calls/S2608413/created</span>    | <span dir="rtl">מסך אישור</span>                     | <span dir="rtl">נגיש רק מיד אחרי שמירה. בכניסה ישירה מפנה לכרטיס</span>                  |

<span dir="rtl">פתיחת כרטיס או טופס משתמשת ב-</span>pushState<span dir="rtl">, כך שכפתור Back בדפדפן סוגר אותם. שינויי סינון משתמשים ב-</span>replaceState<span dir="rtl">.</span>

## <span dir="rtl">4.9 קיצורי מקלדת</span>

| **<span dir="rtl">מקש</span>**     | **<span dir="rtl">פעולה</span>**                                                                             | **<span dir="rtl">איפה</span>**          |
|------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------|
| <span dir="rtl">Ctrl+K או /</span> | <span dir="rtl">פוקוס לבר החיפוש</span>                                                                      | <span dir="rtl">כל מקום</span>           |
| <span dir="rtl">N</span>           | <span dir="rtl">קריאה חדשה</span>                                                                            | <span dir="rtl">מסך הבית</span>          |
| <span dir="rtl">↑ / ↓</span>       | <span dir="rtl">מעבר בין שורות בטבלה</span>                                                                  | <span dir="rtl">מסך הבית</span>          |
| <span dir="rtl">Space</span>       | <span dir="rtl">סימון השורה המסומנת</span>                                                                   | <span dir="rtl">מסך הבית</span>          |
| <span dir="rtl">Enter</span>       | <span dir="rtl">פתיחת כרטיס הקריאה</span>                                                                    | <span dir="rtl">מסך הבית</span>          |
| <span dir="rtl">J / K</span>       | <span dir="rtl">קריאה קודמת / הבאה ברשימה המסוננת</span>                                                     | <span dir="rtl">כרטיס קריאה</span>       |
| <span dir="rtl">E</span>           | <span dir="rtl">עדכון הקריאה</span>                                                                          | <span dir="rtl">כרטיס קריאה</span>       |
| <span dir="rtl">Ctrl+Enter</span>  | <span dir="rtl">שמירה</span>                                                                                 | <span dir="rtl">טופס New ו-Update</span> |
| <span dir="rtl">← / →</span>       | <span dir="rtl">תמונה קודמת / הבאה</span>                                                                    | <span dir="rtl">צפייה בתמונה</span>      |
| <span dir="rtl">Esc</span>         | <span dir="rtl">סגירת התפריט, החלון, הכרטיס או הטופס (עם אישור אם יש שינויים). בסוף מנקה בחירה מרובה.</span> | <span dir="rtl">כל מקום</span>           |
| <span dir="rtl">?</span>           | <span dir="rtl">רשימת הקיצורים</span>                                                                        | <span dir="rtl">כל מקום</span>           |

<span dir="rtl">הקיצורים לא פעילים כשהפוקוס בשדה טקסט, חוץ מ-Esc, Ctrl+K ו-Ctrl+Enter.</span>

# <span dir="rtl">5. מעטפת המערכת</span>

- <span dir="rtl">פס מותג של 3px בראש העמוד, ומתחתיו סרגל עליון לבן בגובה 56px, נעוץ בגלילה.</span>

- <span dir="rtl">משמאל לימין: לוגו SolarSys, תפריט ראשי (Sites, Contracts, Service calls, Inventory, Reports) עם קו תחתון בפריט הפעיל, בר חיפוש (פרק 7), אווטאר המשתמש.</span>

- <span dir="rtl">לחיצה על האווטאר: שם, תפקיד, Keyboard shortcuts, Sign out.</span>

> <span dir="rtl">אם למערכת כבר יש מעטפת (תפריט צד, לוגו), המודול נכנס לתוכה, ובר החיפוש עובר לשם. ⚑</span>

# <span dir="rtl">6. מסך הבית</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/000b495c8e9047884c788122e8d5dfba476a5fd4.png" title="איור 2: מסך הבית" style="width:6.25in;height:4.34375in" alt="איור 2: מסך הבית" />

*<span dir="rtl">איור 2: מסך הבית</span>*

## <span dir="rtl">6.1 מבנה</span>

1.  <span dir="rtl">כותרת: "Service calls", התאריך של היום, כפתור Export ו-New service call (עם רמז למקש N).</span>

2.  <span dir="rtl">שורת 5 כרטיסי KPI (סעיף 6.2).</span>

3.  <span dir="rtl">שורת התראת חיוב, רק כשיש קריאות מחוץ לחוזה שמחכות לפעולה (סעיף 6.3).</span>

4.  <span dir="rtl">קופסת הטבלה: שורת Status (לשוניות), שורת Filter by (צ'יפים), מונה תוצאות, טבלה, עימוד.</span>

<span dir="rtl">**מצב פתיחה:** לשונית All open, מיון לפי Priority ואז זמן SLA שנותר, בלי סינון נוסף.</span>

## <span dir="rtl">6.2 כרטיסי KPI</span>

<span dir="rtl">כל כרטיס הוא כפתור. לחיצה מסננת את הטבלה לפי התנאי שלו, ולחיצה נוספת מבטלת. רק כרטיס אחד פעיל בכל רגע. כרטיס פעיל מקבל מסגרת בצבע ראשי וטבעת. כרטיס KPI פעיל מצטרף בתנאי AND לשאר הסינונים.</span>

| **<span dir="rtl">כרטיס</span>**              | **<span dir="rtl">מספר ראשי</span>**                             | **<span dir="rtl">שורת משנה</span>**              | **<span dir="rtl">תנאי סינון</span>**                   | **<span dir="rtl">פס צבע</span>** |
|-----------------------------------------------|------------------------------------------------------------------|---------------------------------------------------|---------------------------------------------------------|-----------------------------------|
| <span dir="rtl">Open calls</span>             | <span dir="rtl">קריאות שאינן Done/Closed</span>                  | <span dir="rtl">Click to filter the list</span>   | <span dir="rtl">status ∉ {done, closed}</span>          | <span dir="rtl">כחול</span>       |
| <span dir="rtl">SLA breached / at risk</span> | <span dir="rtl">שני מספרים: breached באדום, at risk בענבר</span> | <span dir="rtl">Oldest overdue Xh</span>          | <span dir="rtl">פתוחה ו-SLA במצב overdue או risk</span> | <span dir="rtl">אדום</span>       |
| <span dir="rtl">Unassigned</span>             | <span dir="rtl">פתוחות בלי טכנאי ראשי</span>                     | <span dir="rtl">X are Breakdown</span>            | <span dir="rtl">פתוחה ואין mainTechnician</span>        | <span dir="rtl">צהוב</span>       |
| <span dir="rtl">Scheduled today</span>        | <span dir="rtl">פתוחות שמועד הביצוע היום</span>                  | <span dir="rtl">X technicians in the field</span> | <span dir="rtl">פתוחה ו-scheduledDate = היום</span>     | <span dir="rtl">תכלת</span>       |
| <span dir="rtl">Done – to close</span>        | <span dir="rtl">קריאות ב-Done</span>                             | <span dir="rtl">Oldest done Xd ago</span>         | <span dir="rtl">status = done</span>                    | <span dir="rtl">ירוק</span>       |

- <span dir="rtl">המספרים מגיעים מ-</span>GET /service-calls/counts<span dir="rtl">, ומחושבים על כל הקריאות ולא על התוצאה המסוננת.</span>

- <span dir="rtl">רענון: בכניסה, אחרי כל פעולה שמשנה קריאה, בחזרה ללשונית הדפדפן (</span>visibilitychange<span dir="rtl">), וכל 60 שניות.</span>

- <span dir="rtl">כרטיס SLA או Done עם 0: המספר באפור והשורה "Nothing overdue" / "Nothing waiting".</span>

## <span dir="rtl">6.3 התראת חיוב</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/6b8ecee320f6b1d00dd15833fa23e4b68a809f9c.png" title="איור 3: התראת החיוב, והטבלה אחרי &quot;Show them&quot;" style="width:6.25in;height:2.42708in" alt="איור 3: התראת החיוב, והטבלה אחרי &quot;Show them&quot;" />

*<span dir="rtl">איור 3: התראת החיוב, והטבלה אחרי "Show them"</span>*

- <span dir="rtl">מוצגת רק כשיש קריאות עם חיוב נפרד שלא הגיעו ל-Invoiced. אין קריאות כאלה, אין שורה.</span>

- <span dir="rtl">טקסט: "X out-of-contract calls need billing action · N awaiting customer approval · N approved · N with billing. All other calls are billed automatically with their contract." חלקים עם 0 לא מוצגים.</span>

- <span dir="rtl">כפתור Show them: מעביר ללשונית All ומפעיל את הסינון Billing: Billable. כשהסינון פעיל, הכפתור הופך ל-Show all calls.</span>

## <span dir="rtl">6.4 לשוניות Status</span>

<span dir="rtl">השורה מתחילה בתווית "Status". כל לשונית מציגה את מספר הקריאות בה, ו-tooltip "N calls".</span>

| **<span dir="rtl">לשונית</span>**            | **<span dir="rtl">תנאי</span>**                |
|----------------------------------------------|------------------------------------------------|
| <span dir="rtl">All open (ברירת מחדל)</span> | <span dir="rtl">status ∉ {done, closed}</span> |
| <span dir="rtl">Open</span>                  | <span dir="rtl">open</span>                    |
| <span dir="rtl">Price quote</span>           | <span dir="rtl">quote</span>                   |
| <span dir="rtl">Scheduled</span>             | <span dir="rtl">scheduled</span>               |
| <span dir="rtl">Done – to close</span>       | <span dir="rtl">done</span>                    |
| <span dir="rtl">Closed</span>                | <span dir="rtl">closed</span>                  |
| <span dir="rtl">All</span>                   | <span dir="rtl">הכל</span>                     |

## <span dir="rtl">6.5 סינון (Filter by)</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/fb7292b9fc8841595a92c14462f149e687a75556.png" title="איור 4: תפריט סינון לפי סוג" style="width:5in;height:2in" alt="איור 4: תפריט סינון לפי סוג" />

*<span dir="rtl">איור 4: תפריט סינון לפי סוג</span>*

- <span dir="rtl">השורה מתחילה בתווית "Filter by". כל סינון לא פעיל הוא צ'יפ מקווקו "+ Region", "+ Type", "+ Technician", "+ Billing".</span>

- <span dir="rtl">לחיצה פותחת תפריט. כל אפשרות מציגה את מספר הקריאות שיתאימו **בלשונית הנוכחית**. אפשרויות עם 0 מוסתרות, והרשימה ממוינת לפי כמות. בתחתית: "N more with no calls in this tab".</span>

- <span dir="rtl">בחירה הופכת את הצ'יפ למלא: "Type: Breakdown ×". לחיצה על × מסירה.</span>

- <span dir="rtl">כשיש סינון פעיל מופיע Clear (n), שמנקה סינונים, חיפוש בטבלה וכרטיס KPI. הלשונית נשארת.</span>

- <span dir="rtl">מימין: "15 of 22 calls" (אחרי סינון מתוך הסך הכל).</span>

| **<span dir="rtl">סינון</span>**  | **<span dir="rtl">אפשרויות</span>**                           | **<span dir="rtl">הערות</span>**                                       |
|-----------------------------------|---------------------------------------------------------------|------------------------------------------------------------------------|
| <span dir="rtl">Region</span>     | <span dir="rtl">North, South, General, Not maintained</span>  | <span dir="rtl">לפי מנהל האתר</span>                                   |
| <span dir="rtl">Type</span>       | <span dir="rtl">כל סוגי הקריאה</span>                         | <span dir="rtl">כמו בטופס (A4)</span>                                  |
| <span dir="rtl">Technician</span> | <span dir="rtl">כל הטכנאים + Unassigned</span>                | <span dir="rtl">ממוין א-ת בעברית. מעל 10: שדה חיפוש בראש התפריט</span> |
| <span dir="rtl">Billing</span>    | <span dir="rtl">Billable, Not billable, ו-4 שלבי החיוב</span> |                                                                        |

> <span dir="rtl">⚑ הצעה לשלב הבא: Opened (טווח תאריכים) ו-Customer. בדמו הם לא קיימים.</span>

## <span dir="rtl">6.6 הטבלה</span>

| **<span dir="rtl">עמודה</span>**        | **<span dir="rtl">תוכן</span>**                                                                                                | **<span dir="rtl">מיון</span>**        |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| <span dir="rtl">☐</span>                | <span dir="rtl">צ'קבוקס בחירה. בכותרת: בחר הכל בעמוד (מצב חלקי "–")</span>                                                     |                                        |
| <span dir="rtl">Call</span>             | <span dir="rtl">מספר קריאה בצבע ראשי. מתחת: תאריך פתיחה dd/mm, ואם יש תמונות: אייקון מצלמה ומספר</span>                        | <span dir="rtl">✓</span>               |
| <span dir="rtl">Priority</span>         | <span dir="rtl">פס צבע ותווית: Critical אדום, High צהוב, Normal אפור</span>                                                    | <span dir="rtl">✓ (ברירת מחדל)</span>  |
| <span dir="rtl">SLA</span>              | <span dir="rtl">SlaTag (סעיף 15.2)</span>                                                                                      | <span dir="rtl">✓ לפי זמן שנותר</span> |
| <span dir="rtl">Status</span>           | <span dir="rtl">StatusBadge</span>                                                                                             | <span dir="rtl">✓</span>               |
| <span dir="rtl">Site</span>             | <span dir="rtl">שם האתר (BidiText, מודגש), מתחת קוד · אזור</span>                                                              | <span dir="rtl">✓</span>               |
| <span dir="rtl">Customer</span>         | <span dir="rtl">שם הלקוח</span>                                                                                                |                                        |
| <span dir="rtl">Type · Diagnosis</span> | <span dir="rtl">סוג, ומתחת אבחנת מנטר. קריאה לחיוב: תג "₪ Billable" (או "₪ Invoiced") ליד הסוג, עם tooltip של שלב החיוב</span> |                                        |
| <span dir="rtl">Technician</span>       | <span dir="rtl">אווטאר (שתי אותיות, צבע קבוע לטכנאי) ושם. בלי טכנאי: "?" ו-Unassigned באפור נטוי</span>                        |                                        |
| <span dir="rtl">Scheduled</span>        | <span dir="rtl">dd/mm HH:mm או "—"</span>                                                                                      | <span dir="rtl">✓</span>               |
| <span dir="rtl">(פעולות)</span>         | <span dir="rtl">מופיעות ב-hover: Assign technician, Email the site contact</span>                                              |                                        |

### <span dir="rtl">התנהגות</span>

- <span dir="rtl">**לחיצה בכל מקום בשורה** פותחת את כרטיס הקריאה (פרק 8). חריגים: הצ'קבוקס ואייקוני הפעולה.</span>

- <span dir="rtl">Ctrl/Cmd+לחיצה פותחת את הכרטיס בלשונית חדשה.</span>

- <span dir="rtl">שורה מסומנת: רקע --primary-50. שורה בפוקוס מקלדת: פס שמאלי בצבע ראשי.</span>

- <span dir="rtl">לחיצה על כותרת ממיינת. לחיצה שנייה הופכת כיוון. חץ רק בעמודה הממוינת.</span>

- <span dir="rtl">מיון, סינון ועימוד בשרת. עימוד 50 שורות (25/50/100). כותרת הטבלה נעוצה בגלילה.</span>

- <span dir="rtl">אחרי שינוי בקריאה, רק השורה שלה מתעדכנת.</span>

- <span dir="rtl">בחירת עמודות: ⚙ Columns בסוף שורת הסינון, נשמר למשתמש ⚑ (לא בדמו).</span>

## <span dir="rtl">6.7 בחירה מרובה ופעולות מרוכזות</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/4a57e4527940d12c28459c591715878c16856941.png" title="איור 5: שתי קריאות מסומנות וסרגל הפעולות" style="width:6.25in;height:4.34375in" alt="איור 5: שתי קריאות מסומנות וסרגל הפעולות" />

*<span dir="rtl">איור 5: שתי קריאות מסומנות וסרגל הפעולות</span>*

<span dir="rtl">כשמסומנת לפחות שורה אחת, מופיע בתחתית המסך סרגל צף בצבע --primary-dark: "N selected" ופעולות. Esc או × מנקים את הבחירה. הבחירה נשמרת במעבר עמוד ומתנקה בשינוי לשונית או סינון.</span>

| **<span dir="rtl">פעולה</span>**     | **<span dir="rtl">מה קורה</span>**                                                                       | **<span dir="rtl">תנאים</span>**                                             |
|--------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| <span dir="rtl">Assign</span>        | <span dir="rtl">חלון שיוך (סעיף 14.1)</span>                                                             | <span dir="rtl">call.assign</span>                                           |
| <span dir="rtl">Status</span>        | <span dir="rtl">חלון שינוי סטטוס. מוצגים רק מעברים שמותרים לכל הקריאות המסומנות (סעיף 14.2)</span>       | <span dir="rtl">אם אין מעבר משותף: Toast "no status change in common"</span> |
| <span dir="rtl">Reschedule</span>    | <span dir="rtl">חלון תזמון בלי בחירת טכנאי</span>                                                        |                                                                              |
| <span dir="rtl">Billing</span>       | <span dir="rtl">מקדם בשלב אחד כל קריאה מסומנת שיש לה חיוב נפרד. אחרים מדולגים. Toast עם הכמות</span>     | <span dir="rtl">billing.advance</span>                                       |
| <span dir="rtl">Mail</span>          | <span dir="rtl">חלון מייל עם איש הקשר הראשי של כל אתר כנמען, ותבנית שמפרטת את כל הקריאות (פרק 10)</span> |                                                                              |
| <span dir="rtl">Copy / Export</span> | <span dir="rtl">מייצא את השורות המסומנות לאקסל</span>                                                    | <span dir="rtl">calls.export</span>                                          |

## <span dir="rtl">6.8 מצב ב-URL</span>

| **<span dir="rtl">פרמטר</span>**                   | **<span dir="rtl">ערכים</span>**                                                                       |
|----------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| <span dir="rtl">tab</span>                         | <span dir="rtl">allopen \| open \| quote \| scheduled \| done \| closed \| all</span>                  |
| <span dir="rtl">kpi</span>                         | <span dir="rtl">open \| sla \| unassigned \| today \| done</span>                                      |
| <span dir="rtl">region, type, tech, billing</span> | <span dir="rtl">ערך אחד לכל סינון</span>                                                               |
| <span dir="rtl">q</span>                           | <span dir="rtl">חיפוש שהופעל מ-"Show all calls matching"</span>                                        |
| <span dir="rtl">sort, dir</span>                   | <span dir="rtl">priority (ברירת מחדל) \| no \| sla \| status \| site \| scheduled · asc \| desc</span> |
| <span dir="rtl">page, size</span>                  | <span dir="rtl">מספר · 25 \| 50 \| 100</span>                                                          |

## <span dir="rtl">6.9 ייצוא</span>

- <span dir="rtl">Export בכותרת מייצא את כל השורות שתואמות לסינון הנוכחי, בכל העמודים. מהסרגל הצף: רק המסומנות.</span>

- <span dir="rtl">הקובץ נבנה בשרת. הכפתור מציג "Preparing…" ונחסם. שם הקובץ</span> service-calls_YYYY-MM-DD.xlsx<span dir="rtl">.</span>

- <span dir="rtl">עמודות נוספות בקובץ: תיאור תקלה, תיאור תיקון, טכנאי נוסף, Reported by customer, מתקשר, שלב חיוב, PO, מספר תמונות.</span>

- <span dir="rtl">מעל 10,000 שורות: חלון אישור לפני הייצוא.</span>

# <span dir="rtl">7. חיפוש גלובלי</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/ec03324687d6512734631a4cd2f445731ca2427c.png" title="איור 6: חיפוש &quot;גבע&quot; בבר העליון" style="width:4.79167in;height:3.70833in" alt="איור 6: חיפוש &quot;גבע&quot; בבר העליון" />

*<span dir="rtl">איור 6: חיפוש "גבע" בבר העליון</span>*

<span dir="rtl">החיפוש עובד **מתוך הבר העליון עצמו**, בלי חלון נפרד. כשהבר בפוקוס הוא מתרחב מ-360px ל-480px והתוצאות נפתחות מתחתיו ברוחב 640px.</span>

## <span dir="rtl">7.1 מה מחפשים</span>

| **<span dir="rtl">ישות</span>** | **<span dir="rtl">שדות</span>**                                                | **<span dir="rtl">התאמה</span>** |
|---------------------------------|--------------------------------------------------------------------------------|----------------------------------|
| <span dir="rtl">קריאות</span>   | <span dir="rtl">מספר קריאה (מלא או 4 ספרות אחרונות), שם אתר, שם לקוח</span>    | <span dir="rtl">חלקית</span>     |
| <span dir="rtl">אתרים</span>    | <span dir="rtl">שם, קוד, כתובת, שם לקוח, מספר סידורי של ממיר (6+ ספרות)</span> | <span dir="rtl">חלקית</span>     |
| <span dir="rtl">אנשי קשר</span> | <span dir="rtl">שם, טלפון (4+ ספרות, בלי תלות במקפים)</span>                   | <span dir="rtl">חלקית</span>     |
| <span dir="rtl">פעולות</span>   | <span dir="rtl">New service call (לאתר שנמצא), Show all calls matching</span>  | <span dir="rtl">תמיד</span>      |

## <span dir="rtl">7.2 התנהגות</span>

- <span dir="rtl">לפני הקלדה: 4 קריאות פתוחות אחרונות, 3 אתרים אחרונים, ו-New service call.</span>

- <span dir="rtl">debounce של 200ms. בקשה קודמת מבוטלת. עד 5 קריאות, 4 אתרים, 4 אנשי קשר.</span>

- <span dir="rtl">התוצאות מקובצות עם כותרות: Calls, Sites, Contacts, Actions. החלק התואם מודגש ברקע צהוב.</span>

- <span dir="rtl">**קריאה:** מספר, אתר, סוג, StatusBadge ו-SlaTag. **אתר:** שם, קוד, אזור, מספר קריאות פתוחות. **איש קשר:** שם, טלפון, אתר.</span>

- <span dir="rtl">**תיקון שפת מקלדת:** אם אין תוצאות והטקסט כולו באותיות לטיניות, מחפשים שוב אחרי המרה לפי פריסת המקלדת העברית (dcg ← גבע). מעל התוצאות: "Showing results for גבע (typed with English keyboard layout)".</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/63a917e2e42ddfea125593e85eb8c9612f9fdec6.png" title="איור 7: תיקון שפת מקלדת" style="width:4.79167in;height:2.30208in" alt="איור 7: תיקון שפת מקלדת" />

*<span dir="rtl">איור 7: תיקון שפת מקלדת</span>*

### <span dir="rtl">מקלדת ופעולות</span>

| **<span dir="rtl">פעולה</span>**                   | **<span dir="rtl">תוצאה</span>**                                      |
|----------------------------------------------------|-----------------------------------------------------------------------|
| <span dir="rtl">↑ / ↓</span>                       | <span dir="rtl">מעבר בין תוצאות</span>                                |
| <span dir="rtl">Enter על קריאה</span>              | <span dir="rtl">פותח את כרטיס הקריאה</span>                           |
| <span dir="rtl">Enter על אתר</span>                | <span dir="rtl">מסנן את הטבלה לקריאות של האתר (לשונית All)</span>     |
| <span dir="rtl">Enter על איש קשר</span>            | <span dir="rtl">פותח את כרטיס איש הקשר</span>                         |
| <span dir="rtl">Tab על אתר או איש קשר</span>       | <span dir="rtl">פותח קריאה חדשה לאתר (שלב 2)</span>                   |
| <span dir="rtl">Show all calls matching "…"</span> | <span dir="rtl">מסנן את הטבלה לפי הטקסט, עם צ'יפ "Search: … ×"</span> |
| <span dir="rtl">Esc או לחיצה בחוץ</span>           | <span dir="rtl">סוגר את התוצאות ומוריד את הפוקוס</span>               |

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/b04de5fd19acbcc12bca3b7c167887921a2a359d.png" title="איור 8: חיפוש לפי טלפון" style="width:4.79167in;height:2.6875in" alt="איור 8: חיפוש לפי טלפון" />

*<span dir="rtl">איור 8: חיפוש לפי טלפון</span>*

# <span dir="rtl">8. כרטיס קריאה</span>

<span dir="rtl">כרטיס הקריאה נפתח **כחלון גדול מעל הרשימה** (רוחב עד 1260px), כך שהסינון והמיקום ברשימה נשמרים. רקע מאחוריו כחול-כהה שקוף.</span>

## <span dir="rtl">8.1 דרכי פתיחה</span>

- <span dir="rtl">לחיצה על שורה בטבלה, או Enter על שורה בפוקוס.</span>

- <span dir="rtl">בחירת קריאה בחיפוש.</span>

- <span dir="rtl">קישור ישיר /service-calls/S2608412 (מייל, וואטסאפ, התראה).</span>

- <span dir="rtl">מתוך היסטוריית אתר, כרטיס איש קשר, או מסך האישור ("Open call card").</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/d5f935eaff1981cf5cba19bf3a5685bf45e48988.png" title="איור 9: כרטיס קריאה פתוחה, לא משויכת, עם חיוב נפרד" style="width:5.83333in;height:6.41667in" alt="איור 9: כרטיס קריאה פתוחה, לא משויכת, עם חיוב נפרד" />

*<span dir="rtl">איור 9: כרטיס קריאה פתוחה, לא משויכת, עם חיוב נפרד</span>*

## <span dir="rtl">8.2 סרגל עליון</span>

- <span dir="rtl">‹ › למעבר לקריאה הקודמת/הבאה ברשימה המסוננת, ו-"3 of 15 in the list". קריאה שלא ברשימה הנוכחית: "Not in the current list", והחצים נעולים.</span>

- <span dir="rtl">רמזי מקלדת (J, K, E, Esc) וכפתור ✕.</span>

## <span dir="rtl">8.3 כותרת</span>

- <span dir="rtl">מספר הקריאה (22/600), StatusBadge, עדיפות, SlaTag, ותג "₪ Billable" אם יש חיוב נפרד.</span>

- <span dir="rtl">כפתורים מימין: Mail (פרק 10), Edit (פרק 13), New call for site (פרק 12, שלב 2 לאותו אתר).</span>

- <span dir="rtl">שורה שנייה: שם האתר (מודגש), קוד, לקוח, אזור, גודל DC.</span>

- <span dir="rtl">שורה שלישית: תג טלפון של **המתקשר** (שם ומספר) עם כפתור העתקה. אין חיוג.</span>

- <span dir="rtl">שורה רביעית: סוג · אבחנה · "Opened dd/mm/yy HH:mm by X".</span>

## <span dir="rtl">8.4 פס סטטוסים</span>

- <span dir="rtl">חמישה שלבים: Open, Price quote, Scheduled, Done, Closed. הנוכחי מלא בצבע ראשי. שלבים שהקריאה **באמת עברה בהם** (לפי ה-Activity) בצבע בהיר. שלב שלא עברה בו, למשל Price quote, לבן.</span>

- <span dir="rtl">שלב שמותר לעבור אליו לחיץ, עם tooltip "Move to X". שלב אסור לא לחיץ.</span>

- <span dir="rtl">מעבר ל-Done פותח את חלון סימון Done (14.3). מעבר ל-Scheduled בלי טכנאי או מועד פותח את חלון השיוך. מעבר ל-Closed פותח אישור.</span>

## <span dir="rtl">8.5 הצעד הבא</span>

<span dir="rtl">קופסה בולטת מתחת לפס הסטטוסים, שמשתנה לפי מצב הקריאה ומציעה את הפעולה הבאה.</span>

| **<span dir="rtl">מצב</span>**            | **<span dir="rtl">כותרת</span>**                                   | **<span dir="rtl">תוכן</span>**                                                                                        | **<span dir="rtl">פעולות</span>**                               |
|-------------------------------------------|--------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| <span dir="rtl">פתוחה בלי טכנאי</span>    | <span dir="rtl">Next step: assign a technician</span>              | <span dir="rtl">3 טכנאים מומלצים (אזור + סוג) עם עומס היום, הראשון מסומן. מועד מוצע: יום העבודה הבא 08:00–12:00</span> | <span dir="rtl">בחירת טכנאי · Other… · Assign & schedule</span> |
| <span dir="rtl">Price quote</span>        | <span dir="rtl">Next step: price quote approved?</span>            | <span dir="rtl">Schedule the work once the customer approves</span>                                                    | <span dir="rtl">Schedule</span>                                 |
| <span dir="rtl">יש טכנאי, אין מועד</span> | <span dir="rtl">Next step: schedule the visit</span>               | <span dir="rtl">שם הטכנאי</span>                                                                                       | <span dir="rtl">Schedule</span>                                 |
| <span dir="rtl">יש טכנאי ומועד</span>     | <span dir="rtl">Next step: field visit dd/mm/yy HH:mm–HH:mm</span> | <span dir="rtl">שם הטכנאי · mark as Done when finished</span>                                                          | <span dir="rtl">Reschedule · Mark as Done</span>                |
| <span dir="rtl">Done</span>               | <span dir="rtl">Next step: close the call</span>                   | <span dir="rtl">Technician finished (· separate billing still in progress)</span>                                      | <span dir="rtl">Close call</span>                               |
| <span dir="rtl">Closed</span>             | <span dir="rtl">Call closed</span>                                 | <span dir="rtl">Reopen to make changes</span>                                                                          | <span dir="rtl">Reopen (מנהל)</span>                            |

<span dir="rtl">Assign & schedule משייך את הטכנאי המסומן, קובע את המועד המוצע, מעביר ל-Scheduled ושולח מייל לנמעני העדכונים. Toast: "Assigned to X · dd/mm/yy · email sent".</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/9a97cf1148d570bed6a31c79b5f1e6ea76d32745.png" title="איור 10: קריאה מתוזמנת – הצעד הבא הוא ביקור" style="width:5.83333in;height:6.16667in" alt="איור 10: קריאה מתוזמנת – הצעד הבא הוא ביקור" />

*<span dir="rtl">איור 10: קריאה מתוזמנת – הצעד הבא הוא ביקור</span>*

## <span dir="rtl">8.6 לשוניות</span>

| **<span dir="rtl">לשונית</span>**            | **<span dir="rtl">תוכן</span>**                                         |
|----------------------------------------------|-------------------------------------------------------------------------|
| <span dir="rtl">Overview (ברירת מחדל)</span> | <span dir="rtl">קופסאות התוכן (8.7) והעמודה הצדדית (8.8)</span>         |
| <span dir="rtl">Activity (n)</span>          | <span dir="rtl">כל האירועים מהחדש לישן: פעולה, תאריך ושעה, משתמש</span> |
| <span dir="rtl">Photos (n)</span>            | <span dir="rtl">כל התמונות ואזור העלאה (פרק 11)</span>                  |
| <span dir="rtl">Site history (n)</span>      | <span dir="rtl">כל הקריאות של האתר</span>                               |

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/c7fcc3c312a6c86ce7709983beec81b6c01a5982.png" title="איור 11: לשונית Activity" style="width:5.41667in;height:4.11458in" alt="איור 11: לשונית Activity" />

*<span dir="rtl">איור 11: לשונית Activity</span>*

## <span dir="rtl">8.7 קופסאות ב-Overview</span>

| **<span dir="rtl">קופסה</span>**              | **<span dir="rtl">תוכן</span>**                                                                                                                                                                                                 | **<span dir="rtl">מתי</span>**                    |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| <span dir="rtl">Problem</span>                | <span dir="rtl">Type, Monitor diagnosis, Reported by customer · Service description · Repair description (ריק: "Filled by the technician when closing the call") · Faulty inverters כתגיות (מזהה · דגם · SN). קישור Edit</span> | <span dir="rtl">תמיד</span>                       |
| <span dir="rtl">Photos</span>                 | <span dir="rtl">עד 4 תמונות ממוזערות + "+N", קישור View all. בלי תמונות: "No photos yet" ו-Add photos</span>                                                                                                                    | <span dir="rtl">תמיד</span>                       |
| <span dir="rtl">Schedule & technicians</span> | <span dir="rtl">Main technician (אווטאר), Extra technician, Scheduled. קישור Edit</span>                                                                                                                                        | <span dir="rtl">תמיד</span>                       |
| <span dir="rtl">Billing</span>                | <span dir="rtl">הסיבה לחיוב, stepper אופקי של 4 שלבים, "Charges · PO · Invoice: filled by billing", כפתור לשלב הבא</span>                                                                                                       | **<span dir="rtl">רק לקריאה עם חיוב נפרד</span>** |
| <span dir="rtl">Recent activity</span>        | <span dir="rtl">3 אירועים אחרונים, View all n</span>                                                                                                                                                                            | <span dir="rtl">תמיד</span>                       |

## <span dir="rtl">8.8 עמודה צדדית</span>

- <span dir="rtl">**Special instructions** (באנר כחול) – אם קיימות.</span>

- <span dir="rtl">**Contacts** – פרק 9.</span>

- <span dir="rtl">**Site & contract** – Address, Site manager, DC size, Contract (סוג ותוקף), SLA, **Billing** ("Covered · billed automatically", או "Billed separately · שלב" בענבר), Last inspection (עם תג "due" אם עברו 12 חודשים).</span>

- <span dir="rtl">**Site history** – 3 קריאות. קריאות עם אותה אבחנה ראשונות ומודגשות ברקע צהוב. לחיצה פותחת את הקריאה.</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/36ac0a19ebf13f892efa5ebf5d34d65024790b3e.png" title="איור 12: קריאה ב-Done – הצעד הבא הוא סגירה" style="width:5.83333in;height:6.16667in" alt="איור 12: קריאה ב-Done – הצעד הבא הוא סגירה" />

*<span dir="rtl">איור 12: קריאה ב-Done – הצעד הבא הוא סגירה</span>*

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/1679976c0ac2071da6c62ae3a03edab504e6b7e7.png" title="איור 13: קריאה סגורה – שלבים שלא נעברו נשארים לבנים" style="width:5.83333in;height:0.86458in" alt="איור 13: קריאה סגורה – שלבים שלא נעברו נשארים לבנים" />

*<span dir="rtl">איור 13: קריאה סגורה – שלבים שלא נעברו נשארים לבנים</span>*

# <span dir="rtl">9. אנשי קשר</span>

## <span dir="rtl">9.1 שתי רמות ⚑</span>

- <span dir="rtl">**Site contacts** – אנשי קשר של האתר (רכז משק, חשמלאי באתר).</span>

- <span dir="rtl">**Customer contacts** – אנשי קשר של הלקוח (הנהלת חשבונות, מנהל אחזקה אזורי), משותפים לכל האתרים שלו. אווטאר בצבע שונה.</span>

## <span dir="rtl">9.2 בקופסת Contacts בכרטיס</span>

- <span dir="rtl">שתי קבוצות עם כותרות: "Site contacts" ו-"Customer contacts · שם הלקוח · shared by all its sites".</span>

- <span dir="rtl">בכל שורה: אווטאר, שם (קישור לכרטיס איש הקשר), תגיות, תפקיד · שעות זמינות, טלפון · מייל.</span>

| **<span dir="rtl">תגית</span>**     | **<span dir="rtl">משמעות</span>**                    |
|-------------------------------------|------------------------------------------------------|
| <span dir="rtl">Primary</span>      | <span dir="rtl">איש הקשר הראשי של האתר</span>        |
| <span dir="rtl">Caller</span>       | <span dir="rtl">מי שדיווח על התקלה בקריאה הזו</span> |
| <span dir="rtl">Gets updates</span> | <span dir="rtl">מקבל מיילים על הקריאה הזו</span>     |

- <span dir="rtl">כפתורים: העתקת מספר, ושליחת מייל (פותח את חלון המייל עם איש הקשר כנמען). בלי מייל, אין כפתור מייל.</span>

## <span dir="rtl">9.3 כרטיס איש קשר</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/7147ede8a2b7620d9ae69c8993540329b4f6bfe5.png" title="איור 14: כרטיס איש קשר" style="width:3.95833in;height:4.71875in" alt="איור 14: כרטיס איש קשר" />

*<span dir="rtl">איור 14: כרטיס איש קשר</span>*

- <span dir="rtl">נפתח בלחיצה על שם איש קשר בכל מקום, או ב-Enter על איש קשר בחיפוש.</span>

- <span dir="rtl">כותרת: אווטאר, שם, תפקיד, רמה (Site / Customer), primary.</span>

- <span dir="rtl">Phone (גדול) + Copy. Email + Copy + Send email. Hours.</span>

- <span dir="rtl">הערה (באנר כחול), למשל "Prefers WhatsApp".</span>

- <span dir="rtl">האתרים שהוא איש קשר בהם, עם New call לכל אתר.</span>

- <span dir="rtl">איש קשר של אתר: "Calls reported by this contact". איש קשר של לקוח: "Recent calls on these sites". עד 5, לחיצה פותחת.</span>

- <span dir="rtl">בתחתית: "Contacts are edited in the site / customer settings". אין עריכה מהמודול, חוץ מהוספה מהירה בטופס (12.7).</span>

> <span dir="rtl">אין שיחות טלפון מתוך המערכת: אין קישורי tel:, אין כפתור חיוג. רק הצגת מספר והעתקה.</span>

# <span dir="rtl">10. שליחת מייל</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/d8e525d00a8b2c299ca106ba060f178aea47cedd.png" title="איור 15: חלון שליחת מייל" style="width:3.95833in;height:4.04167in" alt="איור 15: חלון שליחת מייל" />

*<span dir="rtl">איור 15: חלון שליחת מייל</span>*

## <span dir="rtl">10.1 נקודות כניסה</span>

- <span dir="rtl">כפתור Mail בכותרת הכרטיס.</span>

- <span dir="rtl">אייקון מייל בשורה בטבלה (hover).</span>

- <span dir="rtl">אייקון מייל ליד איש קשר, ו-Send email בכרטיס איש קשר.</span>

- <span dir="rtl">Mail בסרגל הבחירה המרובה.</span>

## <span dir="rtl">10.2 החלון</span>

- <span dir="rtl">**To:** צ'יפים עם שם ומייל ו-×. "+ Add recipient" מציע את כל אנשי הקשר עם מייל של האתר והלקוח. בלי נמען: הודעה ו-Send נעול.</span>

- <span dir="rtl">**ברירת מחדל לנמענים:** מכרטיס קריאה – מי שמסומן Gets updates. מאיש קשר – איש הקשר. מבחירה מרובה – איש הקשר הראשי של כל אתר, בלי כפילויות.</span>

- <span dir="rtl">**Subject:** "Service call S2608412 – שם אתר", או "Update on N service calls".</span>

- <span dir="rtl">**Message:** תבנית בעברית, ניתנת לעריכה: פנייה בשם הפרטי, מספר קריאה ואתר, סוג ואבחנה, מועד ביקור (או "יתואם בהמשך"), טכנאי, חתימה. בבחירה מרובה: רשימה של הקריאות.</span>

- <span dir="rtl">שורת הסבר: "Sent from service@solarsys.co.il · logged in the call's activity" ⚑.</span>

- <span dir="rtl">Send: נשלח בשרת. הצלחה: Toast "Email sent to …" ואירוע ב-Activity של כל קריאה. כישלון: החלון נשאר פתוח עם באנר שגיאה ו-Retry.</span>

## <span dir="rtl">10.3 מיילים אוטומטיים</span>

| **<span dir="rtl">אירוע</span>**       | **<span dir="rtl">למי</span>**                        | **<span dir="rtl">הערות</span>**                                         |
|----------------------------------------|-------------------------------------------------------|--------------------------------------------------------------------------|
| <span dir="rtl">פתיחת קריאה</span>     | <span dir="rtl">אנשי הקשר שסומנו Updates בטופס</span> | <span dir="rtl">אם אף אחד לא סומן – לא נשלח, ומסך האישור אומר זאת</span> |
| <span dir="rtl">שינוי מועד</span>      | <span dir="rtl">אנשי הקשר עם Gets updates</span>      | <span dir="rtl">פאנל "Changes in this edit" מודיע מראש</span>            |
| <span dir="rtl">שיוך טכנאי</span>      | <span dir="rtl">הטכנאי (התראה)</span>                 |                                                                          |
| <span dir="rtl">Sent to billing</span> | <span dir="rtl">גורם החיוב (התראה)</span>             | <span dir="rtl">⚑ תפקיד או משתמש</span>                                  |

# <span dir="rtl">11. תמונות</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/e0c08b0808574d663c99636b546e6dd6f47c4c86.png" title="איור 16: לשונית Photos" style="width:5.83333in;height:4.95833in" alt="איור 16: לשונית Photos" />

*<span dir="rtl">איור 16: לשונית Photos</span>*

## <span dir="rtl">11.1 איפה מופיעות</span>

- <span dir="rtl">בטבלה: אייקון מצלמה ומספר מתחת למספר הקריאה.</span>

- <span dir="rtl">ב-Overview: קופסת Photos עם עד 4 תמונות ממוזערות.</span>

- <span dir="rtl">בלשונית Photos: כל התמונות, עם כיתוב, מי העלה ומתי.</span>

- <span dir="rtl">בטופס New ו-Update: אזור Photos מתחת לממירים.</span>

## <span dir="rtl">11.2 סוג תמונה (תגית)</span>

| **<span dir="rtl">תגית</span>** | **<span dir="rtl">מקור</span>**                                | **<span dir="rtl">צבע</span>** |
|---------------------------------|----------------------------------------------------------------|--------------------------------|
| <span dir="rtl">Customer</span> | <span dir="rtl">הלקוח שלח (וואטסאפ, מייל) והתמיכה העלתה</span> | <span dir="rtl">מג'נטה</span>  |
| <span dir="rtl">Support</span>  | <span dir="rtl">התמיכה העלתה</span>                            | <span dir="rtl">כחול</span>    |
| <span dir="rtl">Before</span>   | <span dir="rtl">טכנאי לפני העבודה (מאפליקציית הטכנאי)</span>   | <span dir="rtl">ענבר</span>    |
| <span dir="rtl">After</span>    | <span dir="rtl">טכנאי אחרי העבודה</span>                       | <span dir="rtl">ירוק</span>    |

<span dir="rtl">ברירת מחדל בהעלאה מהמודול: Support. אפשר לשנות בחלון הצפייה.</span>

## <span dir="rtl">11.3 העלאה</span>

- <span dir="rtl">אזור גרירה מקווקו: "Drop photos here or browse · JPG/PNG, several at once". גרירה לכל מקום בכרטיס או בטופס עובדת גם.</span>

- <span dir="rtl">בחירה מרובה. דחיסה בדפדפן לפני העלאה (A13). לכל תמונה: תמונה ממוזערת עם פס התקדמות, ואפשרות לבטל.</span>

- <span dir="rtl">קובץ לא נתמך או גדול מדי: Toast שגיאה עם שם הקובץ, והשאר ממשיכים.</span>

- <span dir="rtl">בכרטיס: נשמר מיד, נרשם ב-Activity ("N photos added"). בטופס: נשמר עם הקריאה, ומופיע ב-"Changes in this edit".</span>

## <span dir="rtl">11.4 צפייה</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/007990dc5687e89883e000255ef9330abc3d12c4.png" title="איור 17: צפייה בתמונה" style="width:5.41667in;height:2.85417in" alt="איור 17: צפייה בתמונה" />

*<span dir="rtl">איור 17: צפייה בתמונה</span>*

- <span dir="rtl">לחיצה על תמונה פותחת חלון כהה: התמונה בגדול משמאל, פאנל מימין.</span>

- <span dir="rtl">חצים ‹ › ומקשי ← →, ומונה "2 / 3".</span>

- <span dir="rtl">Caption – עריכה (נשמר ביציאה מהשדה). Type – Before / After / Customer / Support.</span>

- <span dir="rtl">"Uploaded by X · תאריך ושעה". Delete photo – עם אישור, נרשם ב-Activity.</span>

- <span dir="rtl">Esc סוגר. ⚑ הורדת התמונה המקורית: כפתור Download (לא בדמו).</span>

# <span dir="rtl">12. פתיחת קריאה (New)</span>

<span dir="rtl">נפתח כחלון גדול, בשני שלבים: בחירת אתר, ואז פרטי הקריאה.</span>

## <span dir="rtl">12.1 נקודות כניסה</span>

| **<span dir="rtl">מאיפה</span>**                      | **<span dir="rtl">שלב שנפתח</span>** |
|-------------------------------------------------------|--------------------------------------|
| <span dir="rtl">New service call או N</span>          | <span dir="rtl">שלב 1</span>         |
| <span dir="rtl">Tab על אתר או איש קשר בחיפוש</span>   | <span dir="rtl">שלב 2 לאתר</span>    |
| <span dir="rtl">New call for site בכרטיס קריאה</span> | <span dir="rtl">שלב 2 לאתר</span>    |
| <span dir="rtl">New call בכרטיס איש קשר</span>        | <span dir="rtl">שלב 2 לאתר</span>    |
| <span dir="rtl">Open another call במסך האישור</span>  | <span dir="rtl">שלב 1</span>         |
| <span dir="rtl">/service-calls/new?site=…</span>      | <span dir="rtl">שלב 2 לאתר</span>    |

## <span dir="rtl">12.2 שלב 1: בחירת אתר</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/48f9ec2cfa173e08ef03a81207d4a2a286785069.png" title="איור 18: שלב 1 לפני הקלדה – אתרים אחרונים" style="width:5.83333in;height:2.64583in" alt="איור 18: שלב 1 לפני הקלדה – אתרים אחרונים" />

*<span dir="rtl">איור 18: שלב 1 לפני הקלדה – אתרים אחרונים</span>*

- <span dir="rtl">שדה חיפוש גדול (48px) בפוקוס מיד. placeholder: "Site name, code, address, customer, contact phone, inverter serial…".</span>

- <span dir="rtl">לפני הקלדה: "Recent sites" – האתרים האחרונים שהמשתמש פתח להם קריאה.</span>

- <span dir="rtl">debounce של 250ms. עד 8 תוצאות. החלק התואם מודגש.</span>

- <span dir="rtl">עמודות: Code, Site / Address, Customer, Region, Contract (סוג · SLA, או "No contract" בענבר), Flags, Select.</span>

| **<span dir="rtl">Flag</span>**                | **<span dir="rtl">מתי</span>**                     |
|------------------------------------------------|----------------------------------------------------|
| <span dir="rtl">Calls blocked (אדום)</span>    | <span dir="rtl">calls_blocked</span>               |
| <span dir="rtl">Instructions (כחול)</span>     | <span dir="rtl">יש הנחיות מיוחדות</span>           |
| <span dir="rtl">Inspection due (מג'נטה)</span> | <span dir="rtl">אין בדיקה שנתית ב-12 חודשים</span> |
| <span dir="rtl">N open (ענבר)</span>           | <span dir="rtl">יש קריאות פתוחות לאתר</span>       |

- <span dir="rtl">↑ ↓ להזזת השורה הפעילה, Enter לבחירה, Esc לסגירה.</span>

- <span dir="rtl">**חיפוש לפי טלפון:** כשהטקסט נראה כמו טלפון ונמצא איש קשר, מעל התוצאות: "Phone matches contact X · תפקיד · טלפון", והתוצאות הן האתרים שלו.</span>

- <span dir="rtl">**תיקון שפת מקלדת:** כמו בחיפוש הגלובלי.</span>

- <span dir="rtl">אין תוצאות: "No sites match '…'".</span>

- <span dir="rtl">אפשר לבחור אתר חסום, כדי שהמשתמש יראה למה אי אפשר לשמור.</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/5d5fd6509fd84278e8058e7b8bcbda2c11866d15.png" title="איור 19: חיפוש לפי שם" style="width:5.83333in;height:2.64583in" alt="איור 19: חיפוש לפי שם" />

*<span dir="rtl">איור 19: חיפוש לפי שם</span>*

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/bc8cb296fd0d6815e102acc340bac27c4893f1b9.png" title="איור 20: חיפוש לפי טלפון של איש קשר" style="width:5.83333in;height:2.32292in" alt="איור 20: חיפוש לפי טלפון של איש קשר" />

*<span dir="rtl">איור 20: חיפוש לפי טלפון של איש קשר</span>*

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/8bcfe863f25b7d3cf457566946a878129bb12b56.png" title="איור 21: תיקון שפת מקלדת" style="width:5.83333in;height:2.32292in" alt="איור 21: תיקון שפת מקלדת" />

*<span dir="rtl">איור 21: תיקון שפת מקלדת</span>*

## <span dir="rtl">12.3 שלב 2: מבנה הטופס</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/634f547fd5512bfef1963a137de59854dc176aab.png" title="איור 22: שלב 2 – טופס קריאה חדשה" style="width:5.83333in;height:6.15625in" alt="איור 22: שלב 2 – טופס קריאה חדשה" />

*<span dir="rtl">איור 22: שלב 2 – טופס קריאה חדשה</span>*

- <span dir="rtl">סרגל עליון: "New service call · Step 2 of 2 · details", "● Draft kept", ✕.</span>

- <span dir="rtl">**עמודה שמאלית:** Call details (Call number "Assigned on save", Opened, Status Open 🔒, Entered by) · Problem · Schedule & technicians · Billing.</span>

- <span dir="rtl">**עמודה ימנית:** Site (עם Change site) · Contacts · התראות · Site history.</span>

- <span dir="rtl">סרגל תחתון נעוץ: שורת מצב ("✓ All required fields completed" / "N required fields left" / שגיאות), Cancel, Save service call (Ctrl+Enter).</span>

## <span dir="rtl">12.4 סוג קריאה</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/83ce2478b91faf1aefbf0cec055700ac2a426db5.png" title="איור 23: סוג קריאה – 4 נפוצים וחיפוש בכל הרשימה" style="width:5.41667in;height:5.19792in" alt="איור 23: סוג קריאה – 4 נפוצים וחיפוש בכל הרשימה" />

*<span dir="rtl">איור 23: סוג קריאה – 4 נפוצים וחיפוש בכל הרשימה</span>*

- <span dir="rtl">4 הסוגים הנפוצים ככפתורים (segmented). ברירת מחדל: Breakdown.</span>

- <span dir="rtl">לידם combobox "All types… (type to search)" עם כל הרשימה. כל אפשרות מסומנת "frequent" אם היא מהנפוצים, ו-✓ אם נבחרה.</span>

- <span dir="rtl">סוג שנבחר מהרשימה ואינו נפוץ מתווסף כחמישי לשורת הכפתורים, מסומן.</span>

- <span dir="rtl">כותרת: "Service call type \* · 17 types · most used first". הנפוצים נקבעים בהגדרות ⚑.</span>

- <span dir="rtl">שינוי סוג מחשב מחדש SLA, עדיפות, המלצת חיוב וסדר הטכנאים המומלצים. הטכנאי שנבחר **לא** מתאפס. אם הוא לא מומלץ לסוג החדש: "Not a suggested technician for North + Work".</span>

## <span dir="rtl">12.5 אבחנות ותיאור</span>

- <span dir="rtl">**Monitor diagnosis** – select מרשימה סגורה (A5). חובה ב-Breakdown בלבד. שינוי מחשב מחדש המלצת חיוב וממיין את ההיסטוריה.</span>

- <span dir="rtl">**Reported by customer** – select, לא חובה. hint: "What the customer told us (legacy: אבחנת לקוח). Monitor diagnosis is what our monitoring found."</span>

- <span dir="rtl">**Service description** – textarea, dir=auto, חובה, 4–12 שורות, עד 4,000 תווים (מונה מ-3,500).</span>

## <span dir="rtl">12.6 ממירים תקולים</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/df4f545dfb489a9b9faa126639d40033dd06ea35.png" title="איור 24: אתר עם 48 ממירים – תקולים מהניטור, תגיות וחיפוש" style="width:5.41667in;height:5.60417in" alt="איור 24: אתר עם 48 ממירים – תקולים מהניטור, תגיות וחיפוש" />

*<span dir="rtl">איור 24: אתר עם 48 ממירים – תקולים מהניטור, תגיות וחיפוש</span>*

- <span dir="rtl">כותרת: "Faulty inverters · X of Y selected".</span>

- <span dir="rtl">**ממירים שהניטור סימן:** באנר "Monitoring flagged INV-17, INV-31, INV-32" עם Add / Add all. נעלם כשכולם נבחרו. בשורה עצמה: תג "flagged".</span>

- <span dir="rtl">**נבחרים:** תגיות עם × ו-Clear.</span>

- <span dir="rtl">**מעל 8 ממירים:** שדה חיפוש לפי מספר ("17"), SN או מיקום ("roof B").</span>

- <span dir="rtl">**הרשימה:** נגללת בתוך מסגרת בגובה מקסימלי 232px. בכל שורה: צ'קבוקס, מזהה, דגם, SN, מיקום. לחיצה בכל השורה מסמנת. מיקום הגלילה והחיפוש נשמרים אחרי סימון.</span>

- <span dir="rtl">אתר בלי ממירים: "No inverters registered for this site".</span>

## <span dir="rtl">12.7 אנשי קשר בטופס</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/adef903c637b04a2f6831e20f2ab8cb581f3697e.png" title="איור 25: מתקשר, מקבלי עדכונים והוספת איש קשר" style="width:3.95833in;height:3.52083in" alt="איור 25: מתקשר, מקבלי עדכונים והוספת איש קשר" />

*<span dir="rtl">איור 25: מתקשר, מקבלי עדכונים והוספת איש קשר</span>*

- <span dir="rtl">כותרת: "Contacts · who called · who gets updates". כל אנשי הקשר של האתר והלקוח.</span>

- <span dir="rtl">לכל איש קשר שני צ'יפים: **Caller** (בחירה יחידה – מי דיווח) ו-**Updates** (בחירה מרובה – מי מקבל מייל). איש קשר בלי מייל: Updates נעול עם tooltip "No email address".</span>

- <span dir="rtl">ברירת מחדל: איש הקשר הראשי בשניהם.</span>

- <span dir="rtl">**+ Add contact (caller not listed):** שורה עם Name \*, Role, Phone \*, Email. "Add to site & set as caller" מוסיף את איש הקשר לאתר, מסמן Caller, ואם יש מייל גם Updates.</span>

## <span dir="rtl">12.8 מועד וטכנאים</span>

- <span dir="rtl">Date \* (ברירת מחדל: יום העבודה הבא), Start 08:00, End 12:00. End חייב להיות אחרי Start. תאריך שישי/שבת: hint ענבר "This is a Friday/Saturday".</span>

- <span dir="rtl">**Main technician** \* – select עם שתי קבוצות: "Suggested · North + Breakdown" (אזור האתר או General, שההתמחות כוללת את הסוג), ו-"All technicians". שתיהן ממוינות א-ת (</span>localeCompare(…, 'he')<span dir="rtl">). כל אפשרות: שם · אזור · "N today". אם אין מומלצים לסוג – כל טכנאי האזור.</span>

- <span dir="rtl">**Extra technician** – אותה רשימה, הטכנאי הראשי נעול בה. בחירת אותו טכנאי כראשי מאפסת את הנוסף.</span>

## <span dir="rtl">12.9 תמונות בטופס</span>

- <span dir="rtl">כותרת "Photos · N · e.g. what the customer sent on WhatsApp", תמונות ממוזערות (לחיצה פותחת צפייה), ואזור גרירה. ראו פרק 11.</span>

## <span dir="rtl">12.10 חיוב</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/524037d80dc0c91e22360e972b9d725404910602.png" title="איור 26: חיוב מומלץ – אתר בלי חוזה" style="width:5.41667in;height:1.13542in" alt="איור 26: חיוב מומלץ – אתר בלי חוזה" />

*<span dir="rtl">איור 26: חיוב מומלץ – אתר בלי חוזה</span>*

- <span dir="rtl">**קריאה מכוסה (רוב המקרים):** שורה אחת: "₪ Covered by the Full O&M contract – billed automatically with the contract." וקישור "Charge this call separately".</span>

- <span dir="rtl">**כשמומלץ חיוב או לחצו על הקישור:** קופסה "Billing · Out of contract" עם צ'קבוקס "Charge the customer for this call", הסיבה בענבר, ו-Service charges / PO / Invoice number "Filled by billing".</span>

- <span dir="rtl">שינוי ידני גובר על ההמלצה עד שמשנים אתר, סוג או אבחנה. אז: "Changed manually. Suggested: … Reset".</span>

- <span dir="rtl">קריאה בחיוב נשמרת בשלב Awaiting customer approval.</span>

## <span dir="rtl">12.11 התראות בעמודה הימנית</span>

<span dir="rtl">מוצגות מתחת ל-Contacts, בסדר קבוע:</span>

| **<span dir="rtl">\#</span>** | **<span dir="rtl">התראה</span>**                                                  | **<span dir="rtl">מתי</span>**                                             | **<span dir="rtl">צבע</span>**     | **<span dir="rtl">השפעה</span>**                                                                   |
|-------------------------------|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------|------------------------------------|----------------------------------------------------------------------------------------------------|
| <span dir="rtl">1</span>      | <span dir="rtl">Calls blocked for this site + הסיבה</span>                        | <span dir="rtl">calls_blocked</span>                                       | <span dir="rtl">אדום</span>        | <span dir="rtl">Save נעול. שורת המצב: "Saving is disabled: calls are blocked for this site"</span> |
| <span dir="rtl">2</span>      | <span dir="rtl">Open call already exists for this site (או "N open calls")</span> | <span dir="rtl">יש קריאות פתוחות</span>                                    | <span dir="rtl">ענבר</span>        | <span dir="rtl">מספר (קישור, נפתח בלשונית חדשה) · סוג · מועד</span>                                |
| <span dir="rtl">3</span>      | <span dir="rtl">Special instructions</span>                                       | <span dir="rtl">יש הנחיות</span>                                           | <span dir="rtl">כחול</span>        | <span dir="rtl">מידע</span>                                                                        |
| <span dir="rtl">4</span>      | <span dir="rtl">Service contract: X / No service contract</span>                  | <span dir="rtl">תמיד</span>                                                | <span dir="rtl">כחול / ענבר</span> | <span dir="rtl">SLA ותוקף. חוזה שפג תוך 30 יום: "Expires dd/mm/yy" ⚑</span>                        |
| <span dir="rtl">5</span>      | <span dir="rtl">Annual inspection overdue</span>                                  | <span dir="rtl">אין בדיקה ב-12 חודשים, והסוג אינו Annual inspection</span> | <span dir="rtl">מג'נטה</span>      | <span dir="rtl">כפתור Set type מעביר את הסוג ל-Annual inspection</span>                            |

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/c328695169cb962f8a542f8b5fae6514b0a87c72.png" title="איור 27: אתר חסום" style="width:2.86458in;height:6.66667in" alt="איור 27: אתר חסום" />

*<span dir="rtl">איור 27: אתר חסום</span>*

## <span dir="rtl">12.12 קופסת Site</span>

- <span dir="rtl">שם, קוד, כתובת. Customer, DC size, Site manager, Contract, SLA · Priority (מתעדכן חי לפי סוג וחיוב).</span>

- <span dir="rtl">Change site – ראו 12.14.</span>

## <span dir="rtl">12.13 היסטוריית האתר</span>

- <span dir="rtl">כותרת: "Site history · N calls · M same diagnosis".</span>

- <span dir="rtl">צ'יפים: All, וכל אבחנה שמופיעה בהיסטוריה עם מספר.</span>

- <span dir="rtl">עד 5 קריאות. אותה אבחנה ראשונות ומודגשות. כל פריט: מספר, סטטוס, תאריך, סוג · אבחנה, שורה מהתיקון או מהתיאור. לחיצה פותחת בלשונית חדשה.</span>

- <span dir="rtl">ברירת מחדל: 24 חודשים אחרונים ⚑. בלי היסטוריה: "No previous calls".</span>

## <span dir="rtl">12.14 החלפת אתר</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/f47a83f8f8dfd23563bb86a9216e95020101604c.png" title="איור 28: אישור לפני החלפת אתר" style="width:3.95833in;height:1.91667in" alt="איור 28: אישור לפני החלפת אתר" />

*<span dir="rtl">איור 28: אישור לפני החלפת אתר</span>*

1.  <span dir="rtl">Change site. אם יש נתונים שיתאפסו, חלון אישור שמפרט: "Kept: type, diagnoses, description, schedule and technicians." ו-"Reset:" עם רשימה (ממירים שנבחרו עם המזהים, בחירת חיוב ידנית). אם אין מה לאבד, אין חלון.</span>

2.  <span dir="rtl">חלון בחירת האתר נפתח עם "Change site · current: X · Esc returns to the form". Esc חוזר לטופס בלי שינוי. בחירת אותו אתר חוזרת בלי שינוי.</span>

3.  <span dir="rtl">אחרי בחירה: נשמרים סוג, אבחנות, תיאור, מועד, טכנאים ותמונות. מתאפסים ממירים, אנשי קשר (Caller ו-Updates חוזרים לראשי של האתר החדש), והמלצת חיוב מחושבת מחדש.</span>

4.  <span dir="rtl">Toast: "Site changed to X · N inverters cleared · billing → billable" עם **Undo**, שמחזיר את הטופס בדיוק למצב שלפני.</span>

## <span dir="rtl">12.15 ולידציה ושמירה</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/f4092f67f27a7c591a4161f88c539f9ec8f0200d.png" title="איור 29: שמירה עם שדות חסרים" style="width:5.83333in;height:6.21875in" alt="איור 29: שמירה עם שדות חסרים" />

*<span dir="rtl">איור 29: שמירה עם שדות חסרים</span>*

| **<span dir="rtl">שדה</span>**             | **<span dir="rtl">כלל</span>**            | **<span dir="rtl">הודעה</span>**               |
|--------------------------------------------|-------------------------------------------|------------------------------------------------|
| <span dir="rtl">Service call type</span>   | <span dir="rtl">חובה</span>               | <span dir="rtl">Required</span>                |
| <span dir="rtl">Monitor diagnosis</span>   | <span dir="rtl">חובה ב-Breakdown</span>   | <span dir="rtl">Required for Breakdown</span>  |
| <span dir="rtl">Service description</span> | <span dir="rtl">חובה, לא רק רווחים</span> | <span dir="rtl">Required</span>                |
| <span dir="rtl">Main technician</span>     | <span dir="rtl">חובה</span>               | <span dir="rtl">Required</span>                |
| <span dir="rtl">Date</span>                | <span dir="rtl">חובה</span>               | <span dir="rtl">Required</span>                |
| <span dir="rtl">End</span>                 | <span dir="rtl">אחרי Start</span>         | <span dir="rtl">End must be after start</span> |
| <span dir="rtl">Add contact</span>         | <span dir="rtl">Name ו-Phone חובה</span>  | <span dir="rtl">מסגרת אדומה</span>             |

1.  <span dir="rtl">לחיצה על Save: כל שדה חסר מקבל מסגרת אדומה והודעה. שורת המצב: "3 fields need attention: Monitor diagnosis · Service description · Main technician" – כל שם קישור שמעביר פוקוס לשדה. הפוקוס עובר לשדה השגוי הראשון.</span>

2.  <span dir="rtl">אחרי הניסיון הראשון הולידציה רצה על כל שינוי.</span>

3.  <span dir="rtl">שליחה: "Saving…", הטופס נעול.</span>

4.  <span dir="rtl">201 – מסך אישור. 409 SITE_BLOCKED – התראת חסימה ו-Save נעול. 422 – שגיאות לשדות לפי field. 5xx או רשת – באנר מעל הכפתורים, הנתונים נשמרים, Save זמין שוב.</span>

## <span dir="rtl">12.16 טיוטה וביטול</span>

- <span dir="rtl">הטופס נשמר ב-sessionStorage על כל שינוי (debounce של שנייה). "● Draft kept" בסרגל העליון.</span>

- <span dir="rtl">כניסה חוזרת לטופס חדש עם טיוטה: באנר "Restore unsaved call for X?" עם Restore / Discard ⚑ (לא בדמו).</span>

- <span dir="rtl">Cancel, ✕, Esc או לחיצה על הרקע: אם הוזנו נתונים – "Discard this service call?" עם Keep editing / Discard. אותו דבר ב-beforeunload.</span>

## <span dir="rtl">12.17 מסך אישור</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/c7979dc70f962e257ab907587b8c8605f5f699ff.png" title="איור 30: מסך אישור אחרי שמירה" style="width:5in;height:2.80208in" alt="איור 30: מסך אישור אחרי שמירה" />

*<span dir="rtl">איור 30: מסך אישור אחרי שמירה</span>*

- <span dir="rtl">"S2608413 opened", ומתחת: סוג · אתר · מועד · טכנאי.</span>

- <span dir="rtl">שורות: Email sent to … (או "No email sent – no contact selected for updates"), Caller, חיוב (מכוסה / נכנס לתור החיוב), "X was notified".</span>

- <span dir="rtl">כישלון מייל: "Email could not be sent" בענבר עם Retry.</span>

- <span dir="rtl">כפתורים: Open call card, Back to list, Open another call. הרשימה מאחור מתאפסת ל-All open, ממוינת לפי פתיחה, והקריאה החדשה ראשונה.</span>

# <span dir="rtl">13. עדכון קריאה (Update)</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/361494ec78ce55facd1fe4999cfbddc3af6fc54e.png" title="איור 31: עדכון קריאה – מעבר ל-Done בלי תיאור תיקון" style="width:5.83333in;height:5.91667in" alt="איור 31: עדכון קריאה – מעבר ל-Done בלי תיאור תיקון" />

*<span dir="rtl">איור 31: עדכון קריאה – מעבר ל-Done בלי תיאור תיקון</span>*

<span dir="rtl">אותו טופס כמו New, עם ההבדלים הבאים:</span>

| **<span dir="rtl">נושא</span>**             | **<span dir="rtl">ב-Update</span>**                                                                                                                                                                                                        |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <span dir="rtl">כניסה</span>                | <span dir="rtl">Edit בכרטיס, E, או Edit בקופסה. בסגירה חוזרים לכרטיס</span>                                                                                                                                                                |
| <span dir="rtl">סרגל עליון</span>           | <span dir="rtl">"Edit S2608411", ו-"● Unsaved changes" כשיש שינויים</span>                                                                                                                                                                 |
| <span dir="rtl">Status</span>               | <span dir="rtl">select עם הסטטוס הנוכחי ("(current)") והמעברים המותרים בלבד</span>                                                                                                                                                         |
| <span dir="rtl">Repair description</span>   | <span dir="rtl">מופיע. חובה כשהסטטוס הנבחר הוא Done</span>                                                                                                                                                                                 |
| <span dir="rtl">Site</span>                 | <span dir="rtl">נעול: "🔒 Locked", tooltip "Site can't be changed after opening"</span>                                                                                                                                                    |
| <span dir="rtl">התראות</span>               | <span dir="rtl">רק Calls blocked ו-Special instructions. אין "Open call exists"</span>                                                                                                                                                     |
| <span dir="rtl">Changes in this edit</span> | <span dir="rtl">קופסה בעמודה הימנית: כל שדה ששונה – "Field: \~~old\~~ → new". כולל סטטוס, סוג, אבחנות, תיאורים, מועד, טכנאים, ממירים, מתקשר, מקבלי עדכונים, תמונות, חיוב. אם המועד השתנה: "Saving will email the new schedule to X"</span> |
| <span dir="rtl">שורת מצב</span>             | <span dir="rtl">"N changes"</span>                                                                                                                                                                                                         |
| <span dir="rtl">Save changes</span>         | <span dir="rtl">נעול כשאין שינויים</span>                                                                                                                                                                                                  |
| <span dir="rtl">Discard</span>              | <span dir="rtl">במקום Cancel. עם שינויים: "Discard changes? Your edits to S… will be lost."</span>                                                                                                                                         |
| <span dir="rtl">אחרי שמירה</span>           | <span dir="rtl">חוזרים לכרטיס, Toast "Changes saved (· email sent)". כל שינוי נרשם ב-Activity</span>                                                                                                                                       |
| <span dir="rtl">Closed</span>               | <span dir="rtl">כל השדות נעולים (fieldset disabled), באנר "This call is Closed. Change the status to Open (Reopen) to edit other fields."</span>                                                                                           |

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/46e93f605b29b12d7f3ed3abfa2f04ac3a087b26.png" title="איור 32: יציאה עם שינויים" style="width:3.95833in;height:1.32292in" alt="איור 32: יציאה עם שינויים" />

*<span dir="rtl">איור 32: יציאה עם שינויים</span>*

# <span dir="rtl">14. חלונות ודיאלוגים</span>

## <span dir="rtl">14.1 שיוך טכנאי / תזמון</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/bfa82133988aca40ba912868fb9e7bec660f6839.png" title="איור 33: שיוך טכנאי לשתי קריאות" style="width:3.95833in;height:3.10417in" alt="איור 33: שיוך טכנאי לשתי קריאות" />

*<span dir="rtl">איור 33: שיוך טכנאי לשתי קריאות</span>*

- <span dir="rtl">כותרת: "Assign technician to S…" או "to N calls". "Reschedule" כשנפתח מ-Reschedule (בלי בחירת טכנאי).</span>

- <span dir="rtl">רשימת הקריאות (עד 4, ו-"+N more").</span>

- <span dir="rtl">Main technician – קבוצות Suggested / All, לפי האתר והסוג של הקריאה הראשונה. Date (יום העבודה הבא), Start, End.</span>

- <span dir="rtl">אם לחלק מהקריאות כבר יש טכנאי: "Some calls already have a technician – they will be replaced."</span>

- <span dir="rtl">hint: "Open calls move to Scheduled. The new schedule is emailed to each site contact."</span>

- <span dir="rtl">אישור: "Assign N calls". Toast: "N calls updated · email sent".</span>

## <span dir="rtl">14.2 שינוי סטטוס מרוכז</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/df92537e776f8e4b5a8714fdb20ad660f473f991.png" title="איור 34: שינוי סטטוס" style="width:3.95833in;height:2.78125in" alt="איור 34: שינוי סטטוס" />

*<span dir="rtl">איור 34: שינוי סטטוס</span>*

- <span dir="rtl">select עם המעברים שמשותפים לכל הקריאות. בחירת Done מציגה Repair description \* (אחד לכולן).</span>

- <span dir="rtl">hint: "Only changes allowed for every selected call are listed."</span>

## <span dir="rtl">14.3 סימון Done</span>

<img src="SolarSys-Service-Calls-Frontend-Spec-media/media/a0d9bba255755a8a4a650f2f0412eaeb62c25491.png" title="איור 35: סימון Done בלי תיאור תיקון" style="width:3.95833in;height:2.47917in" alt="איור 35: סימון Done בלי תיאור תיקון" />

*<span dir="rtl">איור 35: סימון Done בלי תיאור תיקון</span>*

- <span dir="rtl">Repair description \* (מתמלא אם כבר יש). בלי טכנאי: Toast "Assign a technician first" והחלון לא נפתח.</span>

- <span dir="rtl">"SLA stops now · result: Met / Missed".</span>

## <span dir="rtl">14.4 שאר האישורים</span>

| **<span dir="rtl">פעולה</span>**      | **<span dir="rtl">כותרת</span>**                  | **<span dir="rtl">גוף</span>**                                                                                               | **<span dir="rtl">כפתור</span>**           |
|---------------------------------------|---------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| <span dir="rtl">סגירה</span>          | <span dir="rtl">Close S…?</span>                  | <span dir="rtl">The call becomes read-only. (או: Billing is still in progress (שלב). It continues after closing.)</span>     | <span dir="rtl">Close call</span>          |
| <span dir="rtl">קידום חיוב</span>     | <span dir="rtl">Move to X?</span>                 | <span dir="rtl">Sent to billing: "The billing team will be notified." אחרת: "This is logged with your name and time."</span> | <span dir="rtl">Confirm</span>             |
| <span dir="rtl">מחיקת תמונה</span>    | <span dir="rtl">Delete this photo?</span>         | <span dir="rtl">It will be removed from the call. This is logged.</span>                                                     | <span dir="rtl">Delete (אדום)</span>       |
| <span dir="rtl">החלפת אתר</span>      | <span dir="rtl">Change site?</span>               | <span dir="rtl">Kept / Reset (12.14)</span>                                                                                  | <span dir="rtl">Choose another site</span> |
| <span dir="rtl">יציאה מ-New</span>    | <span dir="rtl">Discard this service call?</span> | <span dir="rtl">The details you entered will be lost.</span>                                                                 | <span dir="rtl">Discard (אדום)</span>      |
| <span dir="rtl">יציאה מ-Update</span> | <span dir="rtl">Discard changes?</span>           | <span dir="rtl">Your edits to S… will be lost.</span>                                                                        | <span dir="rtl">Discard (אדום)</span>      |

# <span dir="rtl">15. חוקים עסקיים בתצוגה</span>

<span dir="rtl">השרת הוא מקור האמת. הפרונט מחשב מקומית רק תצוגה מקדימה בטופס (SLA, עדיפות, המלצת חיוב, טכנאים מומלצים). בשמירה השרת מחשב שוב, וערך השרת מוצג.</span>

## <span dir="rtl">15.1 SLA ועדיפות</span>

| **<span dir="rtl">מקרה</span>**                                   | **<span dir="rtl">SLA</span>** | **<span dir="rtl">עדיפות</span>** |
|-------------------------------------------------------------------|--------------------------------|-----------------------------------|
| <span dir="rtl">Breakdown, בחוזה, SLA ≤ 12h, בלי חיוב נפרד</span> | <span dir="rtl">מהחוזה</span>  | <span dir="rtl">Critical</span>   |
| <span dir="rtl">Breakdown, בחוזה, SLA ≤ 24h</span>                | <span dir="rtl">מהחוזה</span>  | <span dir="rtl">High</span>       |
| <span dir="rtl">Breakdown, בחוזה, SLA \> 24h</span>               | <span dir="rtl">מהחוזה</span>  | <span dir="rtl">Normal</span>     |
| <span dir="rtl">כל סוג אחר</span>                                 | <span dir="rtl">No SLA</span>  | <span dir="rtl">Normal</span>     |
| <span dir="rtl">חיוב נפרד או בלי חוזה</span>                      | <span dir="rtl">No SLA</span>  | <span dir="rtl">Normal</span>     |

## <span dir="rtl">15.2 SlaTag</span>

| **<span dir="rtl">מצב</span>**              | **<span dir="rtl">תנאי</span>**         | **<span dir="rtl">טקסט</span>**   |
|---------------------------------------------|-----------------------------------------|-----------------------------------|
| <span dir="rtl">ok (ירוק)</span>            | <span dir="rtl">נותר ≥ 25% מהזמן</span> | <span dir="rtl">18h left</span>   |
| <span dir="rtl">risk (ענבר)</span>          | <span dir="rtl">נותר \< 25%</span>      | <span dir="rtl">42m left</span>   |
| <span dir="rtl">overdue (אדום)</span>       | <span dir="rtl">עבר המועד</span>        | <span dir="rtl">Overdue 3h</span> |
| <span dir="rtl">none (אפור)</span>          | <span dir="rtl">אין SLA</span>          | <span dir="rtl">No SLA</span>     |
| <span dir="rtl">Met (מסגרת ירוקה)</span>    | <span dir="rtl">Done לפני המועד</span>  | <span dir="rtl">Met</span>        |
| <span dir="rtl">Missed (מסגרת אדומה)</span> | <span dir="rtl">Done אחרי המועד</span>  | <span dir="rtl">Missed</span>     |

<span dir="rtl">טיימר אחד משותף לכל המסך, מתעדכן כל דקה. tooltip עם מועד היעד המלא.</span>

## <span dir="rtl">15.3 המלצת חיוב נפרד</span>

| **<span dir="rtl">\#</span>** | **<span dir="rtl">תנאי</span>**                                                      | **<span dir="rtl">טקסט</span>**                                                                     |
|-------------------------------|--------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| <span dir="rtl">1</span>      | <span dir="rtl">לאתר אין חוזה</span>                                                 | <span dir="rtl">Suggested: this site has no service contract.</span>                                |
| <span dir="rtl">2</span>      | <span dir="rtl">חוזה Monitoring only, וסוג Breakdown או Work</span>                  | <span dir="rtl">Suggested: field work isn't covered by a Monitoring only contract.</span>           |
| <span dir="rtl">3</span>      | <span dir="rtl">אבחנה עם coveredByContract = false (כרגע Communication issue)</span> | <span dir="rtl">Suggested: {diagnosis} is not covered by the service contract.</span>               |
| <span dir="rtl">–</span>      | <span dir="rtl">אחרת</span>                                                          | <span dir="rtl">Covered by the {contract} contract – billed automatically with the contract.</span> |

```javascript
function suggestBilling(ctx, type, diagnosis) {
  if (!ctx.contract) return { charge: true, reason: 'no_contract' };

  if (ctx.contract.kind === 'monitoring_only' && ['breakdown', 'work'].includes(type))
    return { charge: true, reason: 'monitoring_only_field_work' };

  if (diagnosis && !diagnosis.coveredByContract)
    return { charge: true, reason: 'diagnosis_not_covered' };

  return { charge: false, reason: 'covered' };
}
```

## <span dir="rtl">15.4 שלבי חיוב</span>

| **<span dir="rtl">\#</span>** | **<span dir="rtl">שלב</span>**                    | **<span dir="rtl">מי מקדם</span>**    | **<span dir="rtl">כפתור</span>**                               |
|-------------------------------|---------------------------------------------------|---------------------------------------|----------------------------------------------------------------|
| <span dir="rtl">1</span>      | <span dir="rtl">Awaiting customer approval</span> | <span dir="rtl">אוטומטי בשמירה</span> | <span dir="rtl">—</span>                                       |
| <span dir="rtl">2</span>      | <span dir="rtl">Customer approved</span>          | <span dir="rtl">Support</span>        | <span dir="rtl">Mark as customer approved</span>               |
| <span dir="rtl">3</span>      | <span dir="rtl">Sent to billing</span>            | <span dir="rtl">Support</span>        | <span dir="rtl">Send to billing (התראה לחיוב)</span>           |
| <span dir="rtl">4</span>      | <span dir="rtl">Invoiced</span>                   | <span dir="rtl">Billing</span>        | <span dir="rtl">Mark as invoiced (רק אחרי מספר חשבונית)</span> |

<span dir="rtl">שלב אחד בכל פעם, בלי חזרה אחורה ⚑. כל מעבר נרשם ב-Activity. השלב נפרד מהסטטוס: קריאה יכולה להיות Closed ועדיין בתהליך חיוב.</span>

## <span dir="rtl">15.5 סטטוסים ומעברים ⚑</span>

| **<span dir="rtl">סטטוס</span>**   | **<span dir="rtl">לגאסי</span>** | **<span dir="rtl">מעברים מותרים</span>**            |
|------------------------------------|----------------------------------|-----------------------------------------------------|
| <span dir="rtl">Open</span>        | <span dir="rtl">בתהליך</span>    | <span dir="rtl">Price quote, Scheduled, Done</span> |
| <span dir="rtl">Price quote</span> | <span dir="rtl">הצעת מחיר</span> | <span dir="rtl">Open, Scheduled</span>              |
| <span dir="rtl">Scheduled</span>   | <span dir="rtl">לביצוע</span>    | <span dir="rtl">Open, Done</span>                   |
| <span dir="rtl">Done</span>        | <span dir="rtl">–</span>         | <span dir="rtl">Closed, Open</span>                 |
| <span dir="rtl">Closed</span>      | <span dir="rtl">סגורה</span>     | <span dir="rtl">Open (מנהל בלבד)</span>             |

- <span dir="rtl">Scheduled דורש טכנאי ראשי ומועד. Done דורש טכנאי ותיאור תיקון. מעבר מ-Done/Closed ל-Open מאפס את עצירת ה-SLA.</span>

- <span dir="rtl">שיוך טכנאי ומועד לקריאה ב-Open מעביר אותה אוטומטית ל-Scheduled.</span>

## <span dir="rtl">15.6 בדיקה שנתית</span>

<span dir="rtl">השרת מחזיר</span> lastAnnualInspection <span dir="rtl">ו-</span>annualInspectionDue<span dir="rtl">. אתר עם due מקבל: תג בבחירת האתר, התראה בטופס, ותג "due" ב-Site & contract. אתרים במצב Not maintained לא נספרים.</span>

## <span dir="rtl">15.7 טכנאים מומלצים</span>

<span dir="rtl">טכנאים פעילים שהאזור שלהם הוא אזור האתר או General, וההתמחויות שלהם כוללות את סוג הקריאה. אם אין כאלה – כל טכנאי האזור. ממוין א-ת. "N today" = קריאות שמתוזמנות לו היום.</span>

# <span dir="rtl">16. רכיבים משותפים</span>

| **<span dir="rtl">רכיב</span>**                                     | **<span dir="rtl">Props עיקריים</span>**                                    | **<span dir="rtl">שימוש</span>**              |
|---------------------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------|
| <span dir="rtl">AppShell</span>                                     | <span dir="rtl">activeNav</span>                                            | <span dir="rtl">כל המסכים</span>              |
| <span dir="rtl">GlobalSearch</span>                                 | <span dir="rtl">onOpenCall, onOpenContact, onNewCall, onFilter</span>       | <span dir="rtl">סרגל עליון</span>             |
| <span dir="rtl">KpiCard</span>                                      | <span dir="rtl">label, value, sub, tone, active, onToggle</span>            | <span dir="rtl">מסך הבית</span>               |
| <span dir="rtl">StatusTabs / FilterChip / FilterMenu</span>         | <span dir="rtl">options עם counts, value, onChange</span>                   | <span dir="rtl">מסך הבית</span>               |
| <span dir="rtl">CallsTable</span>                                   | <span dir="rtl">rows, sort, selection, onOpen, rowActions</span>            | <span dir="rtl">מסך הבית</span>               |
| <span dir="rtl">BulkBar</span>                                      | <span dir="rtl">count, actions, onClear</span>                              | <span dir="rtl">מסך הבית</span>               |
| <span dir="rtl">Overlay</span>                                      | <span dir="rtl">width, onClose, dirty</span>                                | <span dir="rtl">כרטיס, טופס</span>            |
| <span dir="rtl">CallCard</span>                                     | <span dir="rtl">callNumber, tab, listContext (prev/next)</span>             | <span dir="rtl">כרטיס</span>                  |
| <span dir="rtl">StatusPath</span>                                   | <span dir="rtl">status, visited, allowed, onMove</span>                     | <span dir="rtl">כרטיס</span>                  |
| <span dir="rtl">NextStep</span>                                     | <span dir="rtl">call, suggestions</span>                                    | <span dir="rtl">כרטיס</span>                  |
| <span dir="rtl">BidiText</span>                                     | <span dir="rtl">text, multiline, truncate</span>                            | <span dir="rtl">בכל מקום</span>               |
| <span dir="rtl">StatusBadge / SlaTag / PriorityMark / Avatar</span> | <span dir="rtl">…</span>                                                    | <span dir="rtl">בכל מקום</span>               |
| <span dir="rtl">ContactList / ContactCard</span>                    | <span dir="rtl">site, call, onEmail</span>                                  | <span dir="rtl">כרטיס, טופס</span>            |
| <span dir="rtl">EmailComposer</span>                                | <span dir="rtl">calls \| site, defaultRecipients</span>                     | <span dir="rtl">כרטיס, טבלה</span>            |
| <span dir="rtl">PhotoGrid / PhotoDrop / PhotoViewer</span>          | <span dir="rtl">photos, editable, onAdd, onChange</span>                    | <span dir="rtl">כרטיס, טופס</span>            |
| <span dir="rtl">SitePicker</span>                                   | <span dir="rtl">mode (new \| change), currentSite, onSelect, onClose</span> | <span dir="rtl">טופס, ובהמשך כל המערכת</span> |
| <span dir="rtl">TypeSelector</span>                                 | <span dir="rtl">frequent, all, value</span>                                 | <span dir="rtl">טופס</span>                   |
| <span dir="rtl">TechnicianSelect</span>                             | <span dir="rtl">site, callType, exclude, value</span>                       | <span dir="rtl">טופס, שיוך</span>             |
| <span dir="rtl">InverterPicker</span>                               | <span dir="rtl">inverters, flagged, selected</span>                         | <span dir="rtl">טופס</span>                   |
| <span dir="rtl">BillingStepper</span>                               | <span dir="rtl">stage, history, canAdvance</span>                           | <span dir="rtl">כרטיס</span>                  |
| <span dir="rtl">AlertBanner</span>                                  | <span dir="rtl">tone, title, body, action</span>                            | <span dir="rtl">טופס, כרטיס</span>            |
| <span dir="rtl">ConfirmDialog</span>                                | <span dir="rtl">title, body, confirmLabel, danger</span>                    | <span dir="rtl">בכל מקום</span>               |
| <span dir="rtl">DatePicker / TimePicker</span>                      | <span dir="rtl">value, minuteStep=30</span>                                 | <span dir="rtl">טופס, שיוך</span>             |
| <span dir="rtl">Toast</span>                                        | <span dir="rtl">message, action (Undo), duration</span>                     | <span dir="rtl">בכל מקום</span>               |

# <span dir="rtl">17. חוזה הנתונים</span>

<span dir="rtl">הטיפוסים שהממשק עובד איתם. אם הבק בוחר שמות אחרים, התרגום יושב בשכבת ה-API של הפרונט והרכיבים לא משתנים.</span>

```typescript
type CallStatus = 'open' | 'quote' | 'scheduled' | 'done' | 'closed';

type Region = 'north' | 'south' | 'general' | 'not_maintained';

type BillingStage = 'awaiting_approval' | 'approved' | 'sent_to_billing' | 'invoiced';

type PhotoTag = 'customer' | 'support' | 'before' | 'after';

interface Lookups {
  callTypes: { id: string; label: string; frequent: boolean }[];
  diagnoses: { id: string; label: string; coveredByContract: boolean }[];
  customerReports: { id: string; label: string }[];
}

interface Technician {
  id: string;
  name: string;
  region: Region;
  specialties: string[];
  active: boolean;
  color: string;
  todayCount: number;
}

interface Contact {
  id: string;
  name: string;
  role?: string;
  phone?: string;
  email?: string;
  hours?: string;
  note?: string;
  primary: boolean;
  level: 'site' | 'customer';
}

interface Photo {
  id: string;
  thumbUrl: string;
  url: string;
  caption: string;
  tag: PhotoTag;
  uploadedBy: string;
  uploadedAt: string;
}

interface CallListItem {
  number: string;
  status: CallStatus;
  openedAt: string;
  site: { code: string; name: string; region: Region };
  customer: { id: string; name: string };
  typeId: string;
  diagnosisId?: string;
  priority: 'critical' | 'high' | 'normal';
  mainTechnician?: { id: string; name: string; color: string };
  scheduledStart?: string;
  scheduledEnd?: string;
  sla: { startAt?: string; dueAt?: string; stoppedAt?: string };
  billing?: { stage: BillingStage };
  photoCount: number;
}

interface CallDetails extends CallListItem {
  openedBy: string;
  customerReportId?: string;
  serviceDescription: string;
  repairDescription?: string;
  extraTechnician?: { id: string; name: string; color: string };
  faultyInverterIds: string[];
  callerContactId?: string;
  updateContactIds: string[];
  billing?: {
    stage: BillingStage;
    reason: string;
    charges?: number;
    po?: string;
    invoiceNumber?: string;
    history: { stage: BillingStage; at: string; by: string }[];
  };
  photos: Photo[];
  activity: { at: string; by: string; text: string; kind: string }[];
  visitedStatuses: CallStatus[];
  allowedTransitions: CallStatus[];
  version: string; // for conflict detection (If-Match)
}

interface SiteSearchResult {
  code: string;
  name: string;
  address: string;
  customerName: string;
  region: Region;
  contractLabel?: string;
  slaHours?: number;
  callsBlocked: boolean;
  hasInstructions: boolean;
  inspectionDue: boolean;
  openCalls: number;
  matchedContact?: Contact;
}

interface SiteServiceContext {
  site: {
    code: string;
    name: string;
    address: string;
    dcSizeKwp: number;
    region: Region;
  };
  customer: { id: string; name: string };
  contract?: { kind: string; label: string; slaHours?: number; validUntil?: string };
  callsBlocked: boolean;
  blockReason?: string;
  specialInstructions?: string;
  contacts: Contact[]; // site + customer
  inverters: { id: string; model: string; serial: string; location?: string }[];
  flaggedInverterIds: string[]; // flagged by monitoring
  openCalls: CallListItem[];
  history: CallListItem[];
  lastAnnualInspection?: { date: string; callNumber: string };
  annualInspectionDue: boolean;
}

interface GlobalSearchResult {
  calls: CallListItem[];
  sites: SiteSearchResult[];
  contacts: (Contact & { site: { code: string; name: string } })[];
  layoutFixedQuery?: string;
}
```

## <span dir="rtl">17.1 בקשות</span>

| **<span dir="rtl">בקשה</span>**                                                                 | **<span dir="rtl">מתי</span>**                                                                                         |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| <span dir="rtl">GET /me</span>                                                                  | <span dir="rtl">כניסה: משתמש והרשאות</span>                                                                            |
| <span dir="rtl">GET /service-calls/lookups · GET /technicians</span>                            | <span dir="rtl">פעם אחת למודול (cache לסשן)</span>                                                                     |
| <span dir="rtl">GET /service-calls?tab&kpi&region&type&tech&billing&q&sort&dir&page&size</span> | <span dir="rtl">כל שינוי סינון, מיון או עמוד. מחזיר items, total, totalAll, facetCounts (מספרים לתפריטי הסינון)</span> |
| <span dir="rtl">GET /service-calls/counts</span>                                                | <span dir="rtl">מונים ל-KPI, ללשוניות ולהתראת החיוב</span>                                                             |
| <span dir="rtl">GET /search?q=</span>                                                           | <span dir="rtl">חיפוש גלובלי</span>                                                                                    |
| <span dir="rtl">GET /service-calls/:number</span>                                               | <span dir="rtl">פתיחת כרטיס</span>                                                                                     |
| <span dir="rtl">GET /sites/search?q=</span>                                                     | <span dir="rtl">שלב 1 ב-New</span>                                                                                     |
| <span dir="rtl">GET /sites/:code/service-context</span>                                         | <span dir="rtl">שלב 2 ב-New</span>                                                                                     |
| <span dir="rtl">POST /service-calls</span>                                                      | <span dir="rtl">שמירה. 201: number, emailSentTo\[\], emailFailed, billingQueued</span>                                 |
| <span dir="rtl">PATCH /service-calls/:number (If-Match: version)</span>                         | <span dir="rtl">עדכון. 409 בהתנגשות</span>                                                                             |
| <span dir="rtl">POST /service-calls/:number/status</span>                                       | <span dir="rtl">{ to, repairDescription? }</span>                                                                      |
| <span dir="rtl">POST /service-calls/bulk/assign · /bulk/status · /bulk/billing-advance</span>   | <span dir="rtl">פעולות מרוכזות. מחזיר הצלחה/כישלון לכל קריאה</span>                                                    |
| <span dir="rtl">POST /service-calls/:number/billing/advance</span>                              | <span dir="rtl">קידום שלב</span>                                                                                       |
| <span dir="rtl">POST /emails</span>                                                             | <span dir="rtl">{ callNumbers\[\], to\[\], subject, body }</span>                                                      |
| <span dir="rtl">POST /service-calls/:number/photos (multipart)</span>                           | <span dir="rtl">העלאה, עם התקדמות</span>                                                                               |
| <span dir="rtl">PATCH / DELETE /photos/:id</span>                                               | <span dir="rtl">כיתוב, תגית, מחיקה</span>                                                                              |
| <span dir="rtl">POST /sites/:code/contacts</span>                                               | <span dir="rtl">הוספת איש קשר מהטופס</span>                                                                            |
| <span dir="rtl">GET /service-calls/export?…</span>                                              | <span dir="rtl">קובץ xlsx</span>                                                                                       |

### <span dir="rtl">פורמט שגיאה</span>

```json
{
  "code": "VALIDATION | SITE_BLOCKED | CONFLICT | FORBIDDEN",
  "message": "Human readable",
  "fields": [
    {
      "field": "mainTechnicianId",
      "message": "Required"
    }
  ]
}
```

## <span dir="rtl">17.2 ניהול מצב</span>

- <span dir="rtl">lookups וטכנאים: cache לכל הסשן.</span>

- <span dir="rtl">רשימה, מונים, כרטיס: cache לפי מפתח עם רענון ברקע בחזרה ללשונית. מומלץ TanStack Query או מקביל.</span>

- <span dir="rtl">אחרי כל פעולה שמשנה קריאה: invalidate לרשימה, למונים ולכרטיס של הקריאה.</span>

- <span dir="rtl">בקשות חיפוש ופתיחת כרטיס מהירה (J/K): ביטול בקשה קודמת (AbortController).</span>

# <span dir="rtl">18. מיפוי מהלגאסי</span>

| **<span dir="rtl">לגאסי</span>**           | **<span dir="rtl">במערכת החדשה</span>**                     |
|--------------------------------------------|-------------------------------------------------------------|
| <span dir="rtl">New</span>                 | <span dir="rtl">New service call / N</span>                 |
| <span dir="rtl">Update</span>              | <span dir="rtl">Edit בכרטיס / E</span>                      |
| <span dir="rtl">Delete</span>              | <span dir="rtl">מנהל בלבד ⚑ (פרק 19)</span>                 |
| <span dir="rtl">Close</span>               | <span dir="rtl">Close call בצעד הבא, או בפס הסטטוסים</span> |
| <span dir="rtl">Tests, A-Doc, מזדמן</span> | <span dir="rtl">לא ממופה ⚑ (פרק 19)</span>                  |
| <span dir="rtl">Forms</span>               | <span dir="rtl">לא ממופה ⚑ (פרק 19)</span>                  |
| <span dir="rtl">Mail</span>                | <span dir="rtl">Mail (פרק 10)</span>                        |
| <span dir="rtl">Log</span>                 | <span dir="rtl">לשונית Activity</span>                      |
| <span dir="rtl">Excel</span>               | <span dir="rtl">Export</span>                               |
| <span dir="rtl">אנשי קשר (...)</span>      | <span dir="rtl">קופסת Contacts וכרטיס איש קשר</span>        |
| <span dir="rtl">אבחנת לקוח</span>          | <span dir="rtl">Reported by customer</span>                 |
| <span dir="rtl">תאור התקלה / התיקון</span> | <span dir="rtl">Service / Repair description</span>         |
| <span dir="rtl">התקבל על ידי</span>        | <span dir="rtl">Opened by / Entered by</span>               |
| <span dir="rtl">טכנאים</span>              | <span dir="rtl">Main + Extra technician</span>              |
| <span dir="rtl">קריאה קודמת</span>         | <span dir="rtl">Site history</span>                         |
| <span dir="rtl">תמונות</span>              | <span dir="rtl">Photos</span>                               |
| <span dir="rtl">קריאה בתשלום</span>        | <span dir="rtl">חיוב נפרד ושלבי חיוב</span>                 |
| <span dir="rtl">Service Call Notes</span>  | <span dir="rtl">לא קיים בדמו ⚑ (פרק 19)</span>              |
| <span dir="rtl">Priority (שדה ריק)</span>  | <span dir="rtl">Priority נגזר אוטומטית</span>               |

# <span dir="rtl">19. מסכים ומצבים שחסרים בדמו</span>

<span dir="rtl">הדברים האלה קיימים בלגאסי, או שמערכת אמיתית צריכה אותם, אבל אין להם עדיין מסך בדמו. כל אחד מסומן לפי חשיבות, עם הצעה להתנהגות. **יש להחליט על כל אחד לפני הפיתוח.**</span>

| **<span dir="rtl">\#</span>** | **<span dir="rtl">מסך / מצב</span>**               | **<span dir="rtl">למה צריך</span>**                                    | **<span dir="rtl">הצעה</span>**                                                                                                         | **<span dir="rtl">חשיבות</span>** |
|-------------------------------|----------------------------------------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| <span dir="rtl">M1</span>     | <span dir="rtl">Notes (הערות פנימיות)</span>       | <span dir="rtl">Service Call Notes קיים בלגאסי</span>                  | <span dir="rtl">לשונית Notes בכרטיס: רשימת הערות עם משתמש וזמן, שדה הוספה, אזכור (@) של משתמש שמקבל התראה</span>                        | <span dir="rtl">גבוהה</span>      |
| <span dir="rtl">M2</span>     | <span dir="rtl">מסך החיוב (לגורם החיוב)</span>     | <span dir="rtl">מישהו צריך למלא סכום, PO וחשבונית</span>               | <span dir="rtl">בקופסת Billing, למשתמש עם billing.invoice: שדות עריכה ו-Save. בנוסף, תור "Billing queue" בלשונית או בתצוגה שמורה</span> | <span dir="rtl">גבוהה</span>      |
| <span dir="rtl">M3</span>     | <span dir="rtl">מצבי שגיאה מול השרת</span>         | <span dir="rtl">הדמו לא מראה כישלון שמירה, offline והתנגשות</span>     | <span dir="rtl">לפי 4.4: באנר שמירה שנכשלה, פס offline, חלון 409</span>                                                                 | <span dir="rtl">גבוהה</span>      |
| <span dir="rtl">M4</span>     | <span dir="rtl">מצבי הרשאה</span>                  | <span dir="rtl">טכנאי וחיוב רואים מסך אחר</span>                       | <span dir="rtl">צילומי מסך לכל תפקיד: מה מוסתר, מה נעול. לטכנאי: לשונית "My calls" כברירת מחדל</span>                                   | <span dir="rtl">גבוהה</span>      |
| <span dir="rtl">M5</span>     | <span dir="rtl">Reopen ומחיקה</span>               | <span dir="rtl">פעולות מנהל</span>                                     | <span dir="rtl">Reopen בצעד הבא של קריאה סגורה (מנהל). Delete בתפריט ⋯ בכותרת הכרטיס, עם אישור והקלדת מספר הקריאה</span>                | <span dir="rtl">בינונית</span>    |
| <span dir="rtl">M6</span>     | <span dir="rtl">קבצים שאינם תמונות</span>          | <span dir="rtl">הצעות מחיר, דוחות PDF</span>                           | <span dir="rtl">להרחיב את Photos ל-"Files": PDF ו-Office מוצגים כאייקון עם שם וגודל, פתיחה בלשונית חדשה</span>                          | <span dir="rtl">בינונית</span>    |
| <span dir="rtl">M7</span>     | <span dir="rtl">הצעת מחיר</span>                   | <span dir="rtl">יש סטטוס Price quote בלי תוכן</span>                   | <span dir="rtl">בקופסה בכרטיס: סכום, קובץ מצורף, תאריך שליחה, אושר/נדחה. או: שלב בהמשך</span>                                           | <span dir="rtl">בינונית</span>    |
| <span dir="rtl">M8</span>     | <span dir="rtl">ניהול רשימות</span>                | <span dir="rtl">סוגים, נפוצים, אבחנות, כיסוי בחוזה, תבניות מייל</span> | <span dir="rtl">מסך הגדרות למנהל. אפשר בשלב הבא, אבל צריך להחליט מי מעדכן בינתיים</span>                                                | <span dir="rtl">בינונית</span>    |
| <span dir="rtl">M9</span>     | <span dir="rtl">בחירת עמודות ותצוגות שמורות</span> | <span dir="rtl">מוזכר במסמך, לא בנוי</span>                            | <span dir="rtl">⚙ Columns, ו-"Save view" שמוסיף לשונית אישית</span>                                                                     | <span dir="rtl">נמוכה</span>      |
| <span dir="rtl">M10</span>    | <span dir="rtl">רשימת קיצורי מקלדת</span>          | <span dir="rtl">מקש ?</span>                                           | <span dir="rtl">חלון עם טבלת הקיצורים (4.9)</span>                                                                                      | <span dir="rtl">נמוכה</span>      |
| <span dir="rtl">M11</span>    | <span dir="rtl">שחזור טיוטה</span>                 | <span dir="rtl">מוזכר, לא בנוי</span>                                  | <span dir="rtl">באנר Restore / Discard בכניסה ל-New</span>                                                                              | <span dir="rtl">נמוכה</span>      |
| <span dir="rtl">M12</span>    | <span dir="rtl">Tests, A-Doc, מזדמן, Forms</span>  | <span dir="rtl">כפתורים בלגאסי שלא ברור מה הם</span>                   | <span dir="rtl">לברר מה הם עושים ואם צריך אותם</span>                                                                                   | <span dir="rtl">לבירור</span>     |
| <span dir="rtl">M13</span>    | <span dir="rtl">מרכז התראות</span>                 | <span dir="rtl">טכנאי וחיוב מקבלים התראות</span>                       | <span dir="rtl">פעמון בסרגל העליון עם רשימה. אפשר להסתפק במייל בשלב הזה</span>                                                          | <span dir="rtl">לבירור</span>     |

# <span dir="rtl">20. קריטריוני קבלה</span>

### <span dir="rtl">מסך הבית</span>

☐ <span dir="rtl">כניסה בלי פרמטרים: All open, מיון לפי Priority, בלי סינון.</span>

☐ <span dir="rtl">לחיצה על כל KPI מסננת, והמספר שלו שווה למספר השורות כשאין סינון נוסף. לחיצה שנייה מבטלת.</span>

☐ <span dir="rtl">התראת החיוב מופיעה רק כשיש קריאות לחיוב, בלי חלקים עם 0. Show them מסנן ו-Show all calls מבטל.</span>

☐ <span dir="rtl">תפריטי סינון מציגים מספרים לפי הלשונית, בלי אפשרויות עם 0.</span>

☐ <span dir="rtl">לחיצה בכל מקום בשורה פותחת את הכרטיס. צ'קבוקס ואייקונים לא פותחים.</span>

☐ <span dir="rtl">בחירה מרובה מציגה סרגל צף, וכל פעולה עובדת על כל המסומנות. Esc מנקה.</span>

☐ <span dir="rtl">העתקת ה-URL ופתיחה בלשונית חדשה מציגות אותה תצוגה, כולל כרטיס פתוח.</span>

☐ <span dir="rtl">ייצוא מחזיר בדיוק את השורות המסוננות בכל העמודים.</span>

### <span dir="rtl">חיפוש</span>

☐ <span dir="rtl">החיפוש עובד מהבר עצמו, בלי חלון.</span>

☐ <span dir="rtl">מוצא קריאה לפי 4 ספרות אחרונות, אתר לפי שם/קוד/SN, איש קשר לפי שם/טלפון.</span>

☐ <span dir="rtl">"dcg" מוצא את "גבע" ומציג הודעה.</span>

☐ <span dir="rtl">Enter ו-Tab מבצעים את הפעולות לפי 7.2.</span>

### <span dir="rtl">כרטיס קריאה</span>

☐ <span dir="rtl">J/K עוברים בין הקריאות ברשימה המסוננת, Esc חוזר לאותה נקודה ברשימה.</span>

☐ <span dir="rtl">פס הסטטוסים מסמן רק שלבים שהקריאה עברה, ומאפשר רק מעברים מותרים.</span>

☐ <span dir="rtl">הצעד הבא משתנה לפי 8.5. Assign & schedule משייך, מתזמן, מעביר ל-Scheduled ושולח מייל.</span>

☐ <span dir="rtl">קופסת Billing מופיעה רק לקריאה לחיוב.</span>

☐ <span dir="rtl">אנשי קשר מחולקים לאתר וללקוח, עם תגיות Primary/Caller/Gets updates. אין חיוג.</span>

☐ <span dir="rtl">מייל נשלח לנמענים הנכונים ונרשם ב-Activity.</span>

☐ <span dir="rtl">העלאה, צפייה, עריכת כיתוב ותגית ומחיקת תמונה עובדים ונרשמים ב-Activity.</span>

### <span dir="rtl">New ו-Update</span>

☐ <span dir="rtl">חיפוש אתר לפי טלפון מציג את האתרים של איש הקשר.</span>

☐ <span dir="rtl">בחירת אתר ממלאת את כל נתוני האתר והחוזה, ומציגה את ההתראות בסדר הנכון.</span>

☐ <span dir="rtl">באתר חסום אי אפשר לשמור, גם דרך ה-API.</span>

☐ <span dir="rtl">סוג שאינו נפוץ נבחר מהחיפוש ומתווסף לכפתורים.</span>

☐ <span dir="rtl">באתר עם 48 ממירים אפשר להוסיף את המסומנים מהניטור בלחיצה אחת ולחפש לפי מיקום.</span>

☐ <span dir="rtl">החלפת אתר מפרטת מה יתאפס, שומרת את השאר, ו-Undo מחזיר הכל.</span>

☐ <span dir="rtl">קריאה מכוסה מציגה שורת חיוב אחת. אתר בלי חוזה מסמן חיוב עם הסיבה.</span>

☐ <span dir="rtl">שמירה עם שדות חסרים: מסגרות, הודעה מרכזת עם קישורים, פוקוס לשדה הראשון.</span>

☐ <span dir="rtl">Update: Save נעול בלי שינויים, Changes in this edit מדויק, Done דורש תיאור תיקון.</span>

☐ <span dir="rtl">יציאה עם שינויים מציגה אישור, כולל סגירת לשונית.</span>

☐ <span dir="rtl">הטקסט "ממיר SMA STP 110 קוד 3501" מוצג נכון בכל מקום.</span>

☐ <span dir="rtl">המסך נשאר בהיר גם כשהדפדפן במצב כהה.</span>

# <span dir="rtl">21. שאלות פתוחות</span>

| **<span dir="rtl">\#</span>** | **<span dir="rtl">שאלה</span>**                                        | **<span dir="rtl">הנחה נוכחית</span>**        |
|-------------------------------|------------------------------------------------------------------------|-----------------------------------------------|
| <span dir="rtl">Q1</span>     | <span dir="rtl">מעברי הסטטוס, וההבדל בין Done ל-Closed</span>          | <span dir="rtl">A2, A3</span>                 |
| <span dir="rtl">Q2</span>     | <span dir="rtl">רשימת סוגי הקריאה ו-4 הנפוצים</span>                   | <span dir="rtl">A4</span>                     |
| <span dir="rtl">Q3</span>     | <span dir="rtl">רשימת אבחנות המנטר ואילו לא מכוסות</span>              | <span dir="rtl">A5, 15.3</span>               |
| <span dir="rtl">Q4</span>     | <span dir="rtl">האם להשאיר Reported by customer, ומה הרשימה</span>     | <span dir="rtl">A6</span>                     |
| <span dir="rtl">Q5</span>     | <span dir="rtl">SLA בשעות שעון או עבודה, ומה עם שישי, שבת וחגים</span> | <span dir="rtl">שעות שעון</span>              |
| <span dir="rtl">Q6</span>     | <span dir="rtl">אנשי קשר גם ברמת הלקוח?</span>                         | <span dir="rtl">כן (A9)</span>                |
| <span dir="rtl">Q7</span>     | <span dir="rtl">מגבלות תמונות, ומאיפה מגיעות רוב התמונות</span>        | <span dir="rtl">A13</span>                    |
| <span dir="rtl">Q8</span>     | <span dir="rtl">מי מקבל התראה ב-Sent to billing</span>                 | <span dir="rtl">תפקיד Billing</span>          |
| <span dir="rtl">Q9</span>     | <span dir="rtl">האם אפשר להחזיר שלב חיוב אחורה</span>                  | <span dir="rtl">לא</span>                     |
| <span dir="rtl">Q10</span>    | <span dir="rtl">כתובת השולח ותבניות המייל</span>                       | <span dir="rtl">service@solarsys.co.il</span> |
| <span dir="rtl">Q11</span>    | <span dir="rtl">האם יש מעטפת קיימת שהמודול נכנס אליה</span>            | <span dir="rtl">סרגל עליון כמו בדמו</span>    |
| <span dir="rtl">Q12</span>    | <span dir="rtl">כל פריטי פרק 19</span>                                 | <span dir="rtl">—</span>                      |
