# ClinicaOnline – פלאגין ל-Claude

הפלאגין מאפשר ל-Claude לעבוד בשבילך במערכת קליניקה אונליין, דרך הדפדפן ועם המשתמש שלך: לאתר לקוח, לבדוק את היומן, לקבוע תור, לרשום ביקור, חיסון או מרשם, ולהכין סיכום יום.

## התקנה

**משתמש יחיד (אפליקציית Claude):** הגדרות → Plugins → Add marketplace, ומזינים `ClinicaOnline/claude-plugins`. אחר כך מתקינים את `clinicaonline`.

**ארגון Team/Enterprise:** בעל הארגון נכנס ל-Organization settings → Plugins & skills → Add → Sync from GitHub, ומזין `ClinicaOnline/claude-plugins`.

**Claude Code:**
```
claude plugin marketplace add ClinicaOnline/claude-plugins
claude plugin install clinicaonline@clinicaonline
```

## דרישות
- Claude עם דפדפן: Claude in Chrome, או הדפדפן המובנה באפליקציית Claude למחשב.
- משתמש צוות בקליניקה אונליין.

## איך זה עובד
1. מבקשים, למשל: "מה יש מחר ביומן?"
2. Claude מבקש הסכמה ושואל אילו סוגי פעולות מותרים בשיחה.
3. Claude פותח את אתר הקליניקה, ואתם מתחברים בעצמכם. Claude לא מקליד סיסמאות.
4. לפני כל שמירה, שליחה או מחיקה Claude מציג סיכום ומחכה לאישור שלכם.

## פרטיות ותנאי שימוש
ראו [PRIVACY.md](plugins/clinicaonline/PRIVACY.md). השימוש מותר לעבודה השוטפת של הקליניקה בלבד.
