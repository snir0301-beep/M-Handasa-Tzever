# מפת פרויקט — קבוצת אם הנדסה

## סקירה כללית
מערכת ניהול פרויקטים לקבוצת אם הנדסה — שני קבצי HTML עצמאיים:
- **am_dashboard.html** — דשבורד מחשב (~5150 שורות, 2.1MB)
- **am_mobile.html** — אפליקציית מובייל (~1010 שורות, 64KB)

---

## חברות במערכת
| מפתח | שם | צבע |
|------|-----|-----|
| I | אישטרן הנדסה | #3B82F6 (כחול) |
| P | PGL | #F59E0B (כתום) |
| G | גרנד וגאוכום | #8B5CF6 (סגול) |
| A | אתגר | #EF4444 (אדום) |
| E | AES עמוס חלפון | #0891B2 (טורקיז) |
| H | הוניג הנדסה | #16A34A (ירוק) |

---

## am_dashboard.html — מבנה

### שדות פרויקט
- `id` — מספר פרויקט
- `n` — שם פרויקט
- `c` — לקוח
- `f26` — תחזית 2026 (ב-K ₪)
- `bk` — צבר 2027+ (ב-K ₪)
- `mg` — מנהל (בחברה G)
- `sector` — ענף (בחברה I)
- `co` — חברה פנימית (בחברה G)

### טאבים ראשיים (showTab)
1. **home** — דשבורד ראשי: KPIs, גרפי עוגה, לקוחות מובילים
2. **projects** — טבלת פרויקטים עם עריכה inline
3. **trends** — גרפי מגמה חודשיים
4. **quarterly** — השוואה רבעונית בין snapshots
5. **bva** — Budget vs Actual (תחזית מול ביצוע בפועל)
6. **shared** — פרויקטים משותפים בין חברות
7. **compare** — השוואה בין גרסאות (snapshot נוכחי מול קודם)
8. **log** — יומן שינויים
9. **ai** — שאלות AI על הנתונים
10. **settings** — הגדרות מערכת

### פונקציות מפתח
```
init()                    — אתחול מערכת, טעינת נתונים מ-Firebase/localStorage
renderDashboard()         — ציור דשבורד ראשי
renderTable()             — ציור טבלת פרויקטים
renderTrends()            — ציור גרפי מגמה
renderQuarterly()         — ציור טאב רבעוני
renderBva()               — ציור טאב BVA
renderSharedProjects()    — ציור פרויקטים משותפים
renderLog()               — ציור יומן שינויים
renderCompare()           — ציור השוואת snapshots
showTab(name, btn)        — מעבר בין טאבים

getProjects(key)          — קבלת פרויקטים לפי חברה (מחיל EDITS)
getSummary()              — סיכום כל החברות
filterProjects(key)       — סינון פרויקטים לפי חברה פעילה

commitEdit(key,pid,field,val,el,isText) — שמירת עריכה inline
saveNewProject()          — הוספת פרויקט חדש
delProj(key, pid)         — מחיקת פרויקט

saveSnapshot()            — שמירת snapshot לתקופה
openSnapshot()            — פתיחת מודל snapshot
renderQuarterlyDrill()    — drill-down שינויים בין תקופות

handleBvaImport(e)        — ייבוא קובץ בפועל (Excel/CSV)
parseBvaRows(rows)        — פיצוח שורות BVA
matchBva(forecast,actuals,key) — התאמת תחזית מול ביצוע

doLogin() / doLogout()    — כניסה/יציאה
applyUserAccess()         — הפעלת הרשאות לפי משתמש
initUserSystem()          — אתחול מערכת משתמשים

exportPDF()               — יצוא דוח PDF
notify(msg, type)         — הצגת הודעת toast
fmt(n)                    — פורמט מספר ל-K₪
```

### אחסון נתונים
- **Firebase** — מאגר ראשי לנתונים ומשתמשים
- **localStorage** — cache מקומי, sessions, edits (`am_edits_v9`, `am_log_v9`)
- **window.storage** — snapshots (`am_prev_v9`), נתוני BVA

### קבועים גלובליים
```js
CK   — מפתחות חברות פעילות (מסונן לפי הרשאות)
CN   — שמות חברות { I, P, G, A, E, H }
CC   — צבעי חברות { I, P, G, A, E, H }
RAW  — נתוני גלם מ-Firebase
EDITS — עריכות שלא נשמרו עדיין
LOG  — יומן שינויים
SEL  — חברה נבחרת בטאב projects
SORT_F / SORT_D — שדה ומיון בטבלה
PREV_SNAP / PREV_DATE — snapshot קודם להשוואה
BVA_DATA — נתוני בפועל לפי חברה
SETTINGS — הגדרות מערכת (widgetOrder, hiddenCompanies, וכו')
```

---

## am_mobile.html — מבנה

### טאבים (bottom nav)
1. **home** — KPIs, סיכום קבוצה, כרטיסי חברות
2. **projects** — רשימת פרויקטים עם סינון וחיפוש
3. **search** — חיפוש גלובלי בכל הפרויקטים
4. **compare** — השוואת snapshots רבעוניים
5. **settings** — הגדרות + יציאה

### פונקציות מפתח
```
switchTab(name, el)       — מעבר בין טאבים
renderHome()              — דשבורד ראשי מובייל
renderCompanies()         — כרטיסי חברות
renderProjects()          — רשימת פרויקטים
filterProjects()          — סינון לפי חברה/חיפוש
openEdit(k, id)           — עריכת פרויקט (bottom sheet)
saveEdit()                — שמירת עריכה
openGlobalSearch()        — פתיחת חיפוש גלובלי
runGS(q)                  — הרצת חיפוש גלובלי
```

### מערכת Login
- שדות: שם משתמש + סיסמה
- "זכור אותי" — שומר username ב-localStorage
- SESSION_VERSION = 'v4', SESSION_MAX_HOURS = 10
- sessionStorage מנוקה בכל טעינה (אין auto-login)

### CSS Variables (שניהם)
```css
--navy: #0F2447    --blue: #3B82F6
--cyan: #06B6D4    --green: #10B981
--amber: #F59E0B   --red: #EF4444
--purple: #8B5CF6  --slate: #64748B
--light: #F1F5F9   --border: #E2E8F0
```

---

## הנחיות לעבודה בשיחות חדשות

**בתחילת כל שיחה, הדבק:**
1. את הקובץ הזה (PROJECT_MAP.md) — לתמיד
2. **רק את הקטע הרלוונטי** מהקוד שאתה רוצה לשנות

**דוגמאות לקטעים לפי נושא:**
- עריכת טבלה → שורות 807–960 ב-dashboard
- לוגיקת BVA → שורות 4393–4610 ב-dashboard
- רבעוני/snapshot → שורות 3797–4068 ב-dashboard
- login → שורות 4743–4830 ב-dashboard
- מובייל login → שורות 1–40 (CSS) + שורות 870–1009 (JS) ב-mobile
- מובייל projects → שורות 390–600 ב-mobile
