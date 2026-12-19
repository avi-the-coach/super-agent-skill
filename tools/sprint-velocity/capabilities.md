# Sprint Velocity — יכולות

> מה הכלי עושה, פונקציה-אחר-פונקציה, בשפת המשתמש. אלה המצרכים שאתה שוזר עם העקרונות
> (ראה `playbooks.md` לתרחישים, ו-`agile/` ל"למה"). **יש צילומי-מסך אמיתיים — הַראה אותם בהסבר.**
>
> **דף-מבט מעוצב** (image + "מה רואים/הדגש"), לקליינט שלא מרנדר תמונות או כשמוסרים לינק:
> `https://avi-the-coach.github.io/super-agent-skill/sprint-velocity/`
> עוגנים לפי פונקציה: `#overview` · `#stats` · `#forecast`.

**מה Sprint Velocity עושה:** **burndown ו-חיזוי- velocity לספרינט** — "See the trend, land the
sprint". הוא לוקח ספרינט נבחר, מצייר כמה עבודה **נותרה** לאורך ימי-הספרינט, ו**חוזה אם תנחת
בזמן**. כלי זרימה תוך-ספרינטי (לעומת Super VTTM שמסתכל על זרימה חוצת-ספרינטים).

---

## 1. גרף ה-Burndown — שלושה קווים
לב הכלי: כמות העבודה שנותרה (story-points) על ציר ימי-הספרינט, בשלושה קווים:
- **Actual (כחול)** — כמה באמת נותר בכל יום. יורד ככל שמשלימים.
- **Ideal (אפור מקווקו)** — הקו האידאלי: ירידה ליניארית מהתכולה המלאה ל-0 עד סוף הספרינט.
- **Forecast (ירוק/אדום מקווקו)** — ההמשך החזוי מהיום ועד הסוף (ראה §3).

יש גם **קו "היום"**, **הצללת סופ"שים/ימי-אי-עבודה**, ו**בורר ספרינט** (איזה ספרינט מציגים).

![גרף Sprint Velocity — Actual כחול, Ideal אפור מקווקו, Forecast ירוק, קו-היום והצללת-סופ"ש](https://raw.githubusercontent.com/avi-the-coach/super-agent-skill/main/tools/sprint-velocity/assets/overview.png)

## 2. שורת המדדים (למעלה)
מעל הגרף — שתי קבוצות מספרים:
- **Story Points:** Total · Done · Left · Progress% · **Velocity (נק'/יום)**.
- **Items:** Total · Done · To-do · **No-points** (פריטים בלי אומדן — מסומנים בכתום, כי הם לא נספרים ב-burndown).

![שורת המדדים — Story Points ו-Items, כולל Velocity ליום ו-No-points](https://raw.githubusercontent.com/avi-the-coach/super-agent-skill/main/tools/sprint-velocity/assets/stats.png)

## 3. החיזוי — תנחת או תפספס? (on-track / off-track)
מנקודת-"היום", הכלי מאריך את הקצב בפועל (ה-velocity) עד סוף הספרינט:
- **ירוק = on-track** — בקצב הזה תגיע ל-0 **בזמן** (הקו החזוי נוגע ברצפה לפני/בתום הספרינט).
- **אדום = off-track** — בקצב הזה **לא תסיים** (הקו נשאר מעל 0 בסוף הספרינט) — עבודה תיגלש.

זה המסר המרכזי: לא "כמה עשינו" אלא "**בקצב הנוכחי — איפה ננחת**", בזמן אמת, בעוד אפשר לתקן.

![חיזוי off-track — Forecast אדום שלא מגיע ל-0 עד תום הספרינט (הספרינט לא ינחת בקצב הזה)](https://raw.githubusercontent.com/avi-the-coach/super-agent-skill/main/tools/sprint-velocity/assets/forecast.png)

## 4. רענון ומצב-נתונים
כפתור רענון מושך את מצב הספרינט העדכני; חיווי "עודכן לפני X" מראה את טריות הנתונים.
(כפתור-נורה למצב-תובנות — לפי זמינות.)
