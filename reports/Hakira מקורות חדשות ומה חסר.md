# Hakira הופכת חדשות סייבר להתראה אישית

**השורה התחתונה:** עמוד החדשות של Hakira צריך להפסיק להיות עוד פיד כותרות ולהתחלק לשתי שכבות. **השכבה העליונה, "זה נוגע לעסק שלכם", לא נבנית מכתבות אלא מנתונים מובנים.** הבסיס הוא קטלוג הפגיעויות המנוצלות של CISA (KEV): הוא משוחרר ברישיון CC0 שמתיר כל שימוש, מכיל 1,810 פגיעויות ומתווספות לו כ-30 בחודש ([CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json); [kev-data README](https://raw.githubusercontent.com/cisagov/kev-data/main/README.md)). Hakira מצליבה אותו עם הטכנולוגיות שהיא כבר מזהה אצל הלקוח, עם NVD ו-Wordfence כדי לבדוק גרסאות, ועם מרכז ההודעות של Microsoft 365 אצל לקוחות שחיברו M365. **השכבה השנייה היא כותרות נבחרות** מ-CISA, מ-NCSC הבריטי, מ-Microsoft, ממערך הסייבר הלאומי ומאתרי חדשות בעברית. הכותרות מוצגות רק ככותרת, סיכום קצר במילים של Hakira וקישור. מבחינה משפטית, חוק זכות יוצרים הישראלי לא מגן על "חדשות היום", ובית משפט קבע שקישור אינו הפרה ישירה ([WIPO Lex](https://www.wipo.int/wipolex/en/text/202010); [Stanford WILMap](https://wilmap.stanford.edu/node/30244)). **תנאי השימוש של האתרים מסוכנים יותר מהחוק:** Ynetnews מתיר RSS רק לשימוש פרטי ולא מסחרי, ו-BleepingComputer דורש אישור בכתב להפצה מחדש ([Ynetnews](https://www.ynetnews.com/article/bkh7s3p7t); [BleepingComputer](https://www.bleepingcomputer.com/user-agreement/)). לכן לא שומרים טקסט מלא ולא מתרגמים כתבות שלמות, ומסמנים בבירור כל סיכום שנכתב ב-AI. סיכום כזה עולה כ-2 דולר בחודש עם Claude Haiku 5.5 (הערכה). **הסתייגות חשובה:** מסביבת המחקר הצליחה רק משיכה של קובץ ה-KEV, דרך המראה הרשמי ב-GitHub, ושל הפיד של בלוג האבטחה של Microsoft. כל שאר הכתובות בדוח מסומנות ברמת הראיה שלהן, וכל אחת מהן צריכה בדיקה חיה מהשרת של Hakira לפני שמחברים אותה. מעבר לחדשות, מה שחוסם היום מכירה הוא לא עוד בדיקת סריקה אלא יסודות. ל-Hakira עצמה חסר אימות דו-שלבי. חסרים עוסק מורשה וחשבונית עם מספר הקצאה, שהוא חובה מעל 5,000 ₪ מאז 1.6.2026 ([gov.il](https://www.gov.il/he/service/request-assignment-number-for-tax-invoice)). חסרה סליקה מקומית, כי Stripe לא זמינה לישות ישראלית ([Globes](https://en.globes.co.il/en/article-1001381078)). וחסרים תנאי שימוש, מדיניות פרטיות, הסכם עיבוד מידע והצהרת נגישות. לפי הערכה, כ-3–4 שבועות פיתוח ופחות מ-10,000 ₪ סוגרים את פערי האמון. אחריהם באים התאמת KEV, תצוגת מוכנות לביטוח, מיפוי לתיקון 13 וערוץ MSP עם דוח ממותג לגיוס לקוחות.

## עדכון אחרי הדוח: בדיקה חיה של המקורות (1.12.2026)

אחרי כתיבת הדוח נפתחה הרשת של סביבת העבודה לאתרי החדשות, וכל כתובת נמשכה ונקראה בפועל עם המפענח של Hakira עצמה. התוצאות מחליפות את רמות הראיה של הכתובות האלה בטבלאות שבהמשך (רמה A: נמשך ונבדק).

| תוצאה | מקורות |
|---|---|
| **עובד, ומחובר עכשיו ל-Hakira** | CISA (בלי התראות ICS), NCSC הבריטי, Microsoft Security, Check Point Research, The Hacker News, BleepingComputer, The Record, Krebs on Security, גיקטיים, אנשים ומחשבים, גלובס גלובסטק, TheMarker היי-טק |
| **עובד, אבל לא מחובר** | ynet דיגיטל (התנאים אוסרים רובוטים ושימוש מסחרי), SANS ISC (טכני מדי לעסק קטן), קטלוג KEV ב-cisa.gov (JSON, 1,810 רשומות: מיועד לשכבה העליונה, שעוד לא נבנתה) |
| **חוסם קוראים אוטומטיים (403)** | מערך הסייבר ב-gov.il, כלכליסט, Israel Defense (הפיד הכללי. פיד הסייבר שלו ריק) |
| **תקלה באתר עצמו** | Techtime: תעודת האבטחה של האתר פגה |
| **לא נבדק** | וואלה ו-Google Workspace Updates (לא נגישים מסביבת העבודה) |

מה נלמד מהבדיקה, ותוקן בקוד:
- **סינון עברי לפי הכותרת.** תיאורי הפיד העבריים "רועשים": המילה "סייבר" מופיעה גם בכתבות על גיוסי הון, מינויים ופרופילים. הסינון נשען עכשיו על הכותרת, ומוציא כתבות כסף ומינויים. ביום הבדיקה עברו 6 כתבות עבריות מתוך כ-80, וכולן על איומים ועדכוני אבטחה.
- **מילים באנגלית רק כמילים שלמות.** "entra" (שירות הכניסה של Microsoft) תאם בטעות את "central", ו-"outlook" תאם "תחזית". כך סומנו כתבות על גאנה ועל RubyGems כ"נוגע לכם: Microsoft 365". אחרי התיקון סומנו רק כתבות אמיתיות: MFA ב-Entra, פרצה בתוסף WordPress וקמפיין פישינג נגד Microsoft 365.
- **המדיניות המשפטית מיושמת.** מאתרים מסחריים נשמרות כותרת וקישור בלבד. מגופי ממשל נשמר גם תקציר קצר (עד 280 תווים). כתבות בעברית מוצגות רק בממשק העברי.
- **משיכה מנומסת.** הקוד שולח בקשות מותנות (ETag / If-Modified-Since), ופיד שנכשל שלוש פעמים ברצף נבדק שוב רק פעם ביום. הפקודה `python admin.py check-feeds` מריצה את אותה בדיקה מהשרת האמיתי, וכדאי להריץ אותה אחרי כל פריסה.

## איך לקרוא את הדוח: חמש רמות ראיה ומילון קצר

הדוח מפריד בין עובדה להערכה. **מספר עם ציטוט הוא עובדה מהמקור.** **כל מה שמסומן "(הערכה)", וכל הערכות המאמץ והעלות, הם הערכות של צוות המחקר**, בהנחה של מפתח אחד שכבר מכיר את הקוד. המרות דולר לשקל מניחות 3.3 ₪ לדולר, שער שלא אומת ושצריך לעדכן. כל כתובת פיד או API בדוח מקבלת אחת מחמש רמות ראיה. הסיבה פשוטה: מדיניות הרשת של סביבת המחקר חסמה כמעט כל אתר יעד. curl החזיר `CONNECT tunnel failed, response 403`, וגם WebFetch נכשל, עבור cisa.gov, ncsc.gov.uk, gov.il, ynet, גלובס, כלכליסט, Check Point ועוד עשרות אתרים. מה שכן עבר היה www.microsoft.com, raw.githubusercontent.com ו-storage.googleapis.com.

| רמה | מה היא אומרת | כמה לסמוך |
|---|---|---|
| **A: נבדק בפועל** | הכתובת נמשכה בהצלחה מסביבת המחקר ב-1.12.2026, והתוכן והכותרות נבדקו | גבוה. עדיין כדאי לבדוק מהשרת |
| **B: תיעוד רשמי** | הספק עצמו מפרסם את הכתובת או את ה-API בדפי התיעוד שלו, אבל המשיכה לא נוסתה או נחסמה | בינוני-גבוה |
| **C: בשימוש ציבורי** | הכתובת מופיעה בקוד של כמה פרויקטים עצמאיים (קוראי RSS, מתכוני calibre, אגרגטורים), חלקם מ-2026 | בינוני: עבדה לאחרים, לא נבדקה היום |
| **D: מקור יחיד** | רק ספריית פידים חיצונית או פרויקט אחד מזכירים אותה | נמוך |
| **E: לא אומת או סימני אזהרה** | כתובת שנבנתה לפי דפוס, או שדווח עליה 403/404, או שנשמטה מרשימת בדיקה | אל תחברו לפני בדיקה |

גם Hakira 0.15 עצמה היא ראיה. היא כבר מושכת מ-CISA, מ-The Hacker News ומ-BleepingComputer כל שלוש שעות. אם יומני השרת מראים שפריטים מגיעים, הכתובות האלה עברו בדיקה חיה, וכדאי לרשום את זה.

| מונח | הסבר קצר |
|---|---|
| **CVE** | מספר זיהוי עולמי של פגיעות אבטחה, למשל CVE-2026-125160 |
| **KEV** | הרשימה של CISA (סוכנות הסייבר האמריקאית) של פגיעויות שידוע שמנצלים אותן בפועל. לא "תיאורטי", אלא "תוקפים משתמשים בזה עכשיו" |
| **NVD / CPE** | NVD הוא המאגר האמריקאי של כל ה-CVEs. CPE הוא שם תקני למוצר ולגרסה (למשל `cpe:2.3:a:f5:nginx:1.27.1`), שמאפשר לשאול "אילו CVEs פוגעים בגרסה הזאת" |
| **EPSS** | ציון של ארגון FIRST שמעריך את הסיכוי שפגיעות תנוצל ב-30 הימים הקרובים |
| **RSS / Atom** | קובץ XML שאתר מפרסם עם רשימת הכתבות האחרונות. "פיד" |
| **GET מותנה (ETag / If-Modified-Since)** | השרת של Hakira שואל "השתנה משהו מאז הפעם הקודמת?". אם לא, האתר עונה 304 בלי לשלוח שוב את כל הקובץ. זה הנימוס הבסיסי במשיכת פידים |
| **Backport** | הפצות לינוקס מתקנות פגיעויות בלי לשנות את מספר הגרסה שהשרת מציג. לכן "גרסה ישנה" בכותרת השרת לא מוכיחה שהשרת פגיע |
| **MSP** | ספק IT מנוהל שמטפל בעשרות עסקים קטנים |
| **DPA / תקנה 15** | הסכם עיבוד מידע בין לקוח לבין ספק שמחזיק את המידע שלו. בישראל תקנה 15 לתקנות אבטחת המידע מחייבת אותו |
| **RUA** | דוחות DMARC מצרפיים שספקי דואר שולחים לבעל הדומיין: מי שלח דואר בשמו ואם האימות עבר |
| **Stealer logs** | נתונים שנגנבו ממחשבים נגועים בנוזקת "גנב מידע", כולל אתרים, שמות משתמש וסיסמאות |
| **TOTP / Passkeys** | קוד מתחלף מאפליקציה (כמו Google Authenticator), או מפתח קריפטוגרפי במכשיר שעמיד לפישינג |
| **VDP / security.txt** | מדיניות פומבית שמזמינה חוקרים לדווח על פגיעויות, וקובץ סטנדרטי שאומר להם לאן לפנות |
| **E&O** | ביטוח אחריות מקצועית לטעויות ומחדלים, למשל "הסורק שלכם פספס משהו" |

## קטלוג KEV החינמי הופך חדשות להתראה שנוגעת לעסק

כמעט אף כלי אבטחה לעסקים קטנים לא מפעיל "פיד חדשות" כללי. הדוגמאות הברורות הן Defendify, שמרכזת התראות מכמה מקורות ושולחת סיכומים במייל כמה פעמים בשבוע ללקוחות של עד כ-500 עובדים ([Defendify](https://www.defendify.com/solutions/cybersecurity-threat-alerts/)), ו-UpGuard, שמציעה פיד "Incidents & News" עם מסנן "You and your vendors" ([UpGuard](https://help.upguard.com/en/articles/5122853-what-is-incidents-news)). **הדפוס השולט הוא התראה שנובעת מהסריקה של הלקוח.** Coalition סורקת את המבוטחים שלה מחדש כשמתגלה פגיעות יום-אפס, ומתריעה במייל ובהתראה דחופה בתוך המוצר רק כשהפגיעות מנוצלת בפועל או שניצול קרוב. ההתראות חוזרות עד שהבעיה מטופלת ([Coalition](https://help.coalitioninc.com/hc/en-us/articles/25572858349083-Coalition-Zero-day-Vulnerability-Notification-Process)). לפי הנתונים של Coalition עצמה, 56% מהמבוטחים שקיבלו התראה כזאת ברבעון אחד היו עסקים עם פחות מ-25 עובדים. בפגיעות של SharePoint, כל המבוטחים המושפעים קיבלו הודעה בתוך 24 שעות ([Coalition](https://www.coalitioninc.com/blog/zero-days-increase-smbs-need-more-help-with-fast-moving-risks); [Coalition](https://www.coalitioninc.com/blog/microsoft-sharepoint-zeroday-vulnerability-july-2025)). UpGuard מתריעה כש-"a vulnerability you have is added to the KEV list" ([UpGuard](https://www.upguard.com/releases/cisa-known-exploited-vulnerabilities-tags-and-notifications.md)). אצל Guardz, Coro ו-Cynomi לא נמצא פיד חדשות בתוך המוצר. AI משמש שם לסיכום ולמיון של הממצאים של הלקוח, לא לחדשות. שילוב של פיד חדשות דו-לשוני עם התאמה לסריקה הוא נדיר, ופיד חדשות סייבר בעברית לא נמצא אצל אף מתחרה.

**KEV הוא חומר הגלם הנכון לשכבה העליונה.** הקובץ נמשך בהצלחה מהמראה הרשמי של CISA ב-GitHub (רמה A). גרסת הקטלוג היא 2026.11.30, והוא מכיל **1,810 פגיעויות, ומתוכן 362 מסומנות כקשורות לקמפיינים של כופרה** ([CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json)). ב-2026 נוספו עד סוף נובמבר 326 רשומות, כ-30 בחודש, כך שסנכרון יומי מספיק בהחלט. כל רשומה כוללת מזהה CVE, ספק, מוצר, תיאור קצר, "הפעולה הנדרשת", תאריך יעד, דגל כופרה וקישורים להודעות היצרן. ה-README קובע שהמאגר ברישיון CC0, "universal public domain use", ושהמראה מתעדכן בתוך דקות מהמקור באתר cisa.gov, בדרך כלל בימי חול בשעות העבודה בארה"ב ([kev-data README](https://raw.githubusercontent.com/cisagov/kev-data/main/README.md)). המשמעות: את KEV מותר להציג במלואו, לתרגם ולשלב בדוחות, בלי שום שאלה משפטית.

**ל-KEV אין מספרי גרסה, ולכן הוא לבדו לא אומר ללקוח "אתם פגיעים".** אין בו שדה CPE ואין טווח גרסאות. יש רק שמות ספק ומוצר, והם לא עקביים. WordPress מופיע פעם כ-"WordPress Core" ופעם כ-"Core", ו-Fortinet מופיעה כ-"Multiple Products". חיפוש המחרוזת "Exchange" מחזיר 19 רשומות של Microsoft, ואחת מהן היא בכלל רכיב IKE של Windows ([CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json)). התאמה מדויקת דורשת חיבור של שלושה מקורות. מ-KEV לוקחים את מספר ה-CVE. ב-NVD בודקים אילו גרסאות פגיעות. ואז משווים לגרסה ש-Hakira זיהתה. NVD מבקש לסנכרן כל שעתיים לפי `lastModStartDate`, בחלונות של עד 120 יום, עם שינה של כשש שניות בין בקשות. המגבלה היא 5 בקשות ל-30 שניות בלי מפתח ו-50 עם מפתח חינמי ([NVD](https://nvd.nist.gov/developers/start-here); [NVD workflows](https://nvd.nist.gov/developers/api-workflows)). לכן נכון לשמור מראה מקומי ולא לשאול את NVD בכל סריקה. ל-WordPress צריך מקור אחר. ב-OSV של Google אין בכלל אקוסיסטם של WordPress (רמה A, [OSV](https://storage.googleapis.com/osv-vulnerabilities/ecosystems.txt)). WPScan חינמי רק לשימוש לא מסחרי, עד 25 קריאות ביום ([WPScan](https://wpscan.com/pricing/)). **Wordfence Intelligence v3 חינמי גם לשימוש מסחרי** עם מפתח API ([Wordfence](https://www.wordfence.com/help/wordfence-intelligence/v3-accessing-and-consuming-the-vulnerability-data-feed/)). גרסאות v1 ו-v2 שלו הושבתו ב-9.3.2026, והתנאים אוסרים להעביר, למכור או לתת רישיון משנה על המפתח ([Wordfence terms](https://www.wordfence.com/wordfence-intelligence-terms-and-conditions/)). את EPSS של FIRST מושכים פעם ביום, רק עבור CVEs שרלוונטיים ללקוחות. ה-API מאפשר 1,000 בקשות לדקה בלי הזדהות, ונקודת הקצה של EPSS מסומנת BETA ([FIRST](https://api.first.org/); [FIRST EPSS](https://api.first.org/epss)).

**הסכנה הגדולה בהתאמה כזאת היא התראות שווא.** מחקר שהוצג ב-USENIX Security 2025 מצא ש-**95% מזיהויי ה-CVE של Shodan, שמבוססים על כותרות שרת, היו שגויים** ([USENIX](https://www.usenix.org/system/files/usenixsecurity25-huang-szu-chun.pdf)). הסיבה העיקרית היא backport. התיעוד של Ubuntu מסביר שההפצה שומרת על מספר הגרסה המקורי ומוסיפה עליו תיקוני אבטחה, ושסורקים שמסתמכים על כותרות מייצרים הרבה התראות שווא ([Ubuntu](https://documentation.ubuntu.com/security/security-features/network/version-banners/)). SecurityScorecard מתמודדת עם זה בשתי רמות. היא מורידה ציון רק כשמוצר, CVE וגרסה תואמים בוודאות, ובכל מקרה אחר היא רושמת "Potential Vulnerability" ([SecurityScorecard](https://support.securityscorecard.com/hc/en-us/articles/20478766517019-CVE-Detection-FAQ)). Hakira צריכה ארבע רמות ביטחון וכלל ברזל אחד: **אף פעם לא לכתוב "אתם פגיעים" על סמך כותרת שרת בלבד.**

| רמת ביטחון | מתי | מה כותבים ללקוח (דוגמה) | התראה? |
|---|---|---|---|
| **מאומת** | נתון מ-API מאומת (M365 Graph), או גרסה מדויקת מנקודת קצה ייעודית של היצרן, בטווח פגיע שהיצרן פרסם | "Microsoft מדווחת שהטננט שלכם מושפע מ-…" | כן, מייל והתראה דחופה, וחוזרת עד תיקון |
| **סביר** | גרסה מדויקת בלי סיומת של הפצה, או גרסת WordPress מתג `generator` או מפרמטר `?ver=`, בטווח פגיע | "האתר מציג WordPress 6.x, שמופיע כפגיע ל-CVE-… שמנוצל בפועל" | כן, כשהפגיעות ב-KEV |
| **אפשרי** | גרסה עם סיומת הפצה (ubuntu, debian) או רק major.minor | "הגרסה שהשרת מציג (nginx/1.14.0) מופיעה כפגיעה. אם ספק האחסון מתקן ב-backport, ייתכן שזה כבר תוקן. בדקו מולו" | לא. מופיע בעמוד בלבד ולא משנה את הציון |
| **מידע** | המוצר זוהה אבל הגרסה מוסתרת | "אתם משתמשים ב-Fortinet. נוספה פגיעות חדשה ל-KEV. ודאו שעדכנתם" | סיכום שבועי |

הנתונים מראים איפה הערך הגבוה. ב-KEV מופיעות **38 רשומות של Ivanti, 32 של Fortinet, 27 של Citrix ו-20 של SonicWall**. אלה רכיבי קצה (VPN וחומות אש) שיושבים לעיתים קרובות על תת-דומיין של עסק קטן, ורבים מהם קשורים לכופרה. ל-nginx, לעומת זאת, **אין אף רשומה ב-KEV**, ול-Apache יש ארבע ([CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json)). מכאן ההסקה: גם בלי גרסה, זיהוי של מוצר קצה מצדיק התראת "מידע" בכל פעם שנוספת רשומת KEV לאותו ספק. ממצאי nginx צריך לדרג לפי CVSS ו-EPSS, לא לפי KEV. את המיפוי משמות מוצר ל-CPE כדאי לנהל בטבלה קטנה שנבנית ביד, ולא בחיפוש טקסט חופשי. רק הקידומת `cpe:2.3:a:f5:nginx` אומתה בפועל ב-NVD ([NVD CPE](https://nvd.nist.gov/products/cpe/detail/1259985)). הקידומות של WordPress, Apache, Exchange, Fortinet, SonicWall, Ivanti ו-Citrix הן ידע מוקדם, וצריך לבדוק אותן מול מילון ה-CPE.

**ללקוחות שחיברו Microsoft 365 יש מקור שהוא ממילא אישי: מרכז ההודעות של הטננט.** Graph מחזיר את ההודעות דרך `GET https://graph.microsoft.com/v1.0/admin/serviceAnnouncement/messages` בהרשאת האפליקציה `ServiceMessage.Read.All`, ואת מצב השירות דרך `ServiceHealth.Read.All` (שתיהן רמה B) ([Microsoft Learn](https://learn.microsoft.com/graph/api/serviceannouncement-list-messages); [Microsoft Learn](https://learn.microsoft.com/en-us/graph/api/serviceannouncement-list-healthoverviews?view=graph-rest-1.0)). יש שתי מגבלות. התשובות מגיעות בעמודים של 100, ושתי ההרשאות דורשות הסכמת מנהל. בהרשאת אפליקציה, שדות "נקרא" ו"בארכיון" חוזרים ריקים, ולכן Hakira צריכה לנהל בעצמה מה הלקוח כבר ראה ([Microsoft Learn](https://learn.microsoft.com/en-us/graph/api/resources/serviceupdatemessage)). הסקה: הוספת הרשאות לאפליקציה שכבר אושרה תחייב את הלקוחות הקיימים לאשר אותה מחדש, ולכן כדאי לצרף את ההרשאות האלה לסבב ההסכמה הבא. מקור אישי נוסף הוא רשימת הדליפות של HIBP. ההיגיון הוא "נחשפה דליפה חדשה בשירות שאולי אתם משתמשים בו", והנתונים ברישיון CC BY 4.0 עם חובת ייחוס וקישור גלויים ([Troy Hunt](https://www.troyhunt.com/the-public-have-i-been-pwned-api-now-has-a-creative-commons-attribution-license/); [HIBP ToU](https://haveibeenpwned.com/TermsOfUse)).

ההתאמה הזאת מתחברת ישירות למנוע של Hakira. פגיעות KEV על מוצר שזוהה היא צומת כניסה חדש בגרף מסלולי התקיפה, ו"התיקון האחד" יכול להיות "לעדכן את ה-Fortinet". מכאן נגזר גם ממשק החדשות. **למעלה מופיע אזור "נוגע לעסק שלכם"**, שבו כל פריט מראה את רמת הביטחון, את הראיה (שורת הכותרת של השרת, כמו ש-UpGuard ו-Bitsight מציגות ראיות) ואת התיקון. **מתחת מופיע "מה קורה בעולם ובישראל"**, עם כותרות בלבד. לפי דפוס Coalition, מייל נשלח רק על התאמות. השאר נכנס לסיכום שבועי, כמו אצל Defendify ובסיכום החודשי של UpGuard ([UpGuard](https://www.upguard.com/releases/introducing-the-vendor-risk-digest)). אותה הוספה ל-KEV מופיעה בדרך כלל בתוך שעות גם ב-CISA, גם ב-BleepingComputer וגם ב-The Hacker News. לכן צריך לאחד כפילויות לפי מספר CVE ולפי הכתובת הקנונית של הכתבה.

## רק שני פידים נמשכו בפועל; כל השאר מחכים לבדיקה מהשרת

הטבלאות הבאות הן רשימת המקורות המומלצת. **אף כתובת ברשימה, חוץ מאלה שמסומנות A, לא נמשכה בהצלחה מסביבת המחקר.** את הכתובות הישראליות דירגו לפי שימוש בקוד ציבורי ב-GitHub. שני יומני בדיקת פידים מ-2026 עזרו במיוחד: `zehlima/blog-criia-rss` (ריצה מ-14.9.2026) ו-`pulsedive/certrss` (רשימת CERTs מ-16.8.2026). "בשימוש ציבורי" פירושו שהכתובת עבדה לאחרים. זה לא אומר שהיא עובדת היום. מספר הפריטים, תדירות הפרסום, השאלה אם הפיד כולל טקסט מלא או רק תקציר, וכותרות המטמון לא נבדקו לאף פיד חוץ מזה של Microsoft.

### מקורות מובנים, ממשלתיים ויצרנים בעולם

| מקור | כתובת | פורמט ותדירות | רישיון ותנאים | ראיה | תפקיד ב-Hakira |
|---|---|---|---|---|---|
| CISA KEV (מראה GitHub) | `https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json` | JSON, 1.9MB, ימי חול. ETag ו-`max-age=300` | CC0 | **A** | ליבה: התאמה והתראות |
| CISA KEV (קנוני) | `https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json` (יש גם CSV) | JSON/CSV | CC0 | B | גיבוי למראה |
| CISA ייעוצים בלי ICS | `https://www.cisa.gov/cybersecurity-advisories/cybersecurity-advisories.xml` | RSS, בערך שבועי | עבודה של ממשל ארה"ב. נחלת הכלל לא אומתה | D ([feeder.co](https://feeder.co/discover/475407592a/cisa-gov)) | כותרות, למשל ייעוצי #StopRansomware |
| CISA כל הייעוצים | `https://www.cisa.gov/cybersecurity-advisories/all.xml` | RSS, כמה ביום, רובם ICS | כנ"ל | D | אם זה הפיד הנוכחי: להחליף בשורה הקודמת או לסנן ICS |
| CISA ICS | `https://www.cisa.gov/cybersecurity-advisories/ics-advisories.xml` | RSS, הרבה בשבוע | כנ"ל | D | לא כברירת מחדל. תגית "תעשייתי" |
| NCSC בריטניה | `https://www.ncsc.gov.uk/api/1/services/v1/news-rss-feed.xml`, וגם `blog-post-`, `guidance-` ו-`all-rss-feed.xml` | RSS, בערך שבועי | לא אומת (OGL הוא ידע מוקדם) | B ([NCSC](https://www.ncsc.gov.uk/information/rss-feeds)). לפי feeder, פיד הדוחות הפסיק לפרסם | הנחיות בשפה פשוטה לעסקים קטנים |
| Microsoft Security Blog | `https://www.microsoft.com/en-us/security/blog/feed/` | RSS עם **טקסט מלא** (כ-40KB לפריט), כמה בשבוע. ETag ו-Last-Modified, ובקשה מותנית החזירה 304 | תנאי השימוש הכלליים של Microsoft, בלי סעיף RSS ([Microsoft](https://www.microsoft.com/en-us/legal/terms-of-use)) | **A** | כותרות לתגית M365. לא לשמור את הטקסט המלא |
| MSRC CVRF API | `https://api.msrc.microsoft.com/cvrf/v3.0/updates`, ואז `/cvrf/v3.0/cvrf/2026-Nov` | JSON/XML, פעם בחודש (Patch Tuesday) ועדכונים חריגים | בלי מפתח מאז 2021 ([MSRC](https://msrc.microsoft.com/blog/2021/02/continuing-to-listen-good-news-about-the-security-update-guide-api)) | B | התאמה ללקוחות עם Exchange חשוף |
| בלוג MSRC | `https://msrc.microsoft.com/blog/feed` | RSS | | E. הכתובת החלופית ב-microsoft.com החזירה 404 | לא לחבר עד בדיקה |
| M365 Message Center | `GET https://graph.microsoft.com/v1.0/admin/serviceAnnouncement/messages` | JSON לכל טננט | נתוני הלקוח. `ServiceMessage.Read.All` | B | "נוגע לכם" ללקוחות M365 |
| M365 Service Health | `GET .../admin/serviceAnnouncement/issues` ו-`healthOverviews` | JSON | `ServiceHealth.Read.All` | B | תקלות שירות |
| Google Workspace Updates | `https://workspaceupdates.googleblog.com/feeds/posts/default` | Atom | | E. נגזר מהדפוס של Blogger | רק אחרי חיבור Google |
| NVD CVE API 2.0 | `https://services.nvd.nist.gov/rest/json/cves/2.0` | JSON. כל שעתיים | ציבורי. 5 או 50 בקשות ל-30 שניות | B | מראה מקומי לבדיקת גרסאות |
| FIRST EPSS | `https://api.first.org/data/v1/epss?cve=CVE-...` | JSON, יומי (לא אומת), עד 100 CVEs בבקשה | 1,000 בקשות לדקה. BETA | B | דירוג פנימי בלבד |
| Wordfence Intelligence v3 | לפי תיעוד v3, עם מפתח חינמי | JSON | חינם גם מסחרית. אסור להעביר את המפתח | B | WordPress: ליבה, תוספים, ערכות עיצוב |
| HIBP Breaches | `https://haveibeenpwned.com/api/v3/breaches` | JSON | CC BY 4.0. חובת ייחוס וקישור | B. נראה שלא דרוש מפתח, אבל זו הסקה | "דליפה חדשה בשירות שאולי בשימושכם" |
| OSV | `gs://osv-vulnerabilities` | JSON | | A (רשימת האקוסיסטמים) | לא מתאים ל-WordPress |
| WPScan / Patchstack | wpscan.com / docs.patchstack.com | JSON | WPScan: חינם רק לשימוש לא מסחרי, 25 ביום. Patchstack: בתשלום | B | לא בשלב הזה |
| abuse.ch URLhaus / ThreatFox | `https://urlhaus.abuse.ch/api/`, `https://threatfox.abuse.ch/api/` | JSON/CSV | מפתח חינמי חובה, שימוש הוגן ([abuse.ch](https://abuse.ch/terms-of-use/)) | B | בהמשך: העשרה של דומיינים מתחזים |
| PhishTank / OpenPhish | `https://data.phishtank.com/...` / `https://openphish.com/feed.txt` | | PhishTank סגור לנרשמים חדשים מ-2020. תנאי OpenPhish לא ברורים | E | לא |

### אתרי חדשות מסחריים בעולם: כותרת וקישור בלבד

| מקור | כתובת | ראיה | הערה |
|---|---|---|---|
| BleepingComputer | `https://www.bleepingcomputer.com/feed/` | E (לא אומת. **בשימוש ב-Hakira**, לבדוק ביומן) | התנאים אוסרים "publication, sale, or redistribution" בלי אישור בכתב |
| The Hacker News | `https://feeds.feedburner.com/TheHackersNews` | D ([feeder.co](https://feeder.co/discover/e7837bacef/thehackernews-com)). **בשימוש ב-Hakira** | כ-7 פריטים ביום. תנאים לא נמצאו |
| The Record | `https://therecord.media/feed` | E | תנאים לא נמצאו |
| SANS ISC | `https://isc.sans.edu/rssfeed.xml` | B | בתחתית העמודים יש רישיון Creative Commons, אבל הסוג לא אומת. טכני מדי לרוב העסקים |
| Krebs on Security | `https://krebsonsecurity.com/feed/` | D ([Harvard TagTeam](https://tagteam.harvard.edu/hub_feeds/4281)) | בערך שבועי |
| SecurityWeek / Dark Reading | `https://www.securityweek.com/feed/` / `https://www.darkreading.com/rss.xml` | E | ממוקדים בארגונים. עדיפות נמוכה |

### מערך הסייבר הלאומי: יש התראות, אין ערוץ אוטומטי יציב

התראות ה-CERT הישראלי מתפרסמות ב-gov.il כקובצי PDF ממוספרים בעברית, לפי הדפוס `https://www.gov.il/BlobFolder/reports/alert_NNNN/he/ALERT-CERT-IL-W-NNNN.pdf` (רמה B). למשל, W-1755 עסקה בכופרה TellYouThePass ([gov.il](https://www.gov.il/BlobFolder/reports/alert_1755/he/ALERT-CERT-IL-W-1755.pdf)). ההתראות מסומנות TLP:CLEAR, כלומר מותרות להפצה ציבורית, ומפנות לכתובת 119@cyber.gov.il ([gov.il](https://www.gov.il/BlobFolder/reports/alert_1876b/he/ALERT-CERT-IL-W-1876B.pdf)). ב-2023 פרסם המערך **367 "התראות ואזהרות למשק"** ([INCD](https://www.gov.il/BlobFolder/news/booklet_yearly_summary_2023/en/booklet_yearly_summary_2023_eng.pdf)). על 2025 דווח על כ-2,480 התראות ועל כ-26,500 פניות למוקד 119 ([Jerusalem Post](https://www.jpost.com/israel-news/defense-news/article-887964)), ולא ברור כמה מההתראות האלה פומביות. לא נמצא ערוץ טלגרם או וואטסאפ רשמי, לא נמצאה רשימת תפוצה ולא נמצא API מתועד. **המועמד הטוב ביותר הוא פיד RSS של מערכת הפרסומים של gov.il**, לפי מזהה המשרד של המערך, אבל יש סימני אזהרה. ברשימת ה-CERTs שאומתה מחדש ב-16.8.2026, שדות ה-RSS של CERT-IL ריקים ([pulsedive/certrss](https://github.com/pulsedive/certrss/blob/HEAD/data/cert-registry-2026-08-16.csv)). כמה פרויקטים מ-2026 מדווחים ש-gov.il מחזיר שגיאת 403 עם אתגר JavaScript של Cloudflare לכל לקוח שאינו דפדפן, "even from an Israeli IP" ([Israel-Research-Skills](https://github.com/danielrosehill/Israel-Research-Skills); [Energy-public](https://github.com/thomasdalton9/Energy-public)). דיווח אחד סותר וטוען שקורא מסוג reader מקבל 200 ([tofes101](https://github.com/chaim-chv/tofes101)).

| מקור | כתובת | ראיה | הערה |
|---|---|---|---|
| RSS פרסומי המערך | `https://www.gov.il/he/api/PublicationApi/rss/4bcc13f5-fed6-4b8c-b8ee-7bf4a6bc81c8` | C, עם סימני אזהרה ([certrss](https://github.com/pulsedive/certrss/blob/HEAD/README.md); [ThreatIntel-Reports](https://github.com/mthcht/ThreatIntel-Reports/blob/HEAD/automated/fetch_report_links.py)) | שדות ריקים ברשימת 16.8.2026. חסימת Cloudflare |
| JSON פרסומים | `https://www.gov.il/he/api/PublicationApi/Index?limit=20&OfficeId=4bcc13f5-fed6-4b8c-b8ee-7bf4a6bc81c8&publicationType=f2d28b83-ce5f-4ce3-a164-3fd0383b405a&skip=0` | D ([OpenBudget](https://github.com/OpenBudget/budgetkey-data-pipelines); מזהה הסוג מ-[Technion](https://cis.technion.ac.il/en/security-alerts/)) | התבנית מפרויקט אחד, ומזהה הסוג נראה רק בתקציר חיפוש |
| "cybernews" של המערך | `https://www.gov.il/he/api/DataGovProxy/GetDGResults?CatalogId=cybernews&Limit=20&Offset=0` | D ([kafSIEM](https://github.com/scalytics/kafSIEM/blob/HEAD/registry/source_registry.json)) | פרויקט אחד |
| עמוד הפרסומים | `https://www.gov.il/he/collectors/publications?officeId=4bcc13f5-fed6-4b8c-b8ee-7bf4a6bc81c8` | C | לעיון ידני |

ההמלצה מעשית. **לא מנסים לעקוף את Cloudflare** בדפדפן אוטומטי שמתחזה, כי זה סותר את העיקרון "do not circumvent the block; verify the official permitted endpoint" שאומץ גם בפרויקטים אחרים ([blog-criia-rss](https://github.com/zehlima/blog-criia-rss/blob/HEAD/reports/monitoring/2026-09-14_1200_BRT/feed_errors.md)). בודקים את פיד ה-RSS מהשרת של Hakira. אם הוא חסום, פונים למערך ומבקשים פיד רשמי או הלבנה. המסגור: Hakira מגבירה את ההתראות של המערך לעסקים קטנים. עד שתגיע תשובה, כמה התראות בשבוע אפשר להוסיף ביד דרך טופס ניהול פשוט: מספר, כותרת, תאריך, קישור וסיכום קצר. זו הערכה, ונראה שזה הפתרון הזול ביותר. עוד דבר: המערך השיק לפי הכותרת ב-4.11.2026 "פורטל סייבר לאומי" עם כלים חינמיים לאזרחים ולעסקים ([gov.il](https://www.gov.il/he/pages/portal041126)). התוכן לא נקרא. זה גם מקור קישור טבעי, וגם סימן שסריקה חד-פעמית חינמית תפסיק להיות ייחודית.

### אתרי חדשות בעברית: אין פיד סייבר ייעודי, ולכן צריך סינון

אף אתר חדשות עברי לא מפרסם פיד סייבר ייעודי, ולכן מושכים את פידי הטכנולוגיה ומסננים לפי מילות מפתח בעברית. המתייג הקיים של Hakira צריך לפחות את המילים האלה: סייבר, האקרים, פריצה, דליפה, כופרה, כופר, פישינג, דיוג, התחזות, מתקפה, מערך הסייבר, איראן, מיקרוסופט 365, גוגל, וורדפרס, חולשה, עדכון אבטחה והונאה. אחרי הסינון יישארו מעט פריטים מכל פיד (הערכה).

| מקור | כתובת | ראיה | הערה משפטית ומעשית |
|---|---|---|---|
| ynet דיגיטל | `https://www.ynet.co.il/Integration/StoryRss544.xml` | C ([calibre](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/ynet.recipe); [FeedWell](https://github.com/SepehrMohammady/FeedWell/blob/HEAD/src/data/curatedFeeds.js); [ynet-clean](https://github.com/sagivo/ynet-clean)) | התנאים אוסרים רובוטים ו"מאגר". כותרת וקישור בלבד, או לבקש רישיון |
| גלובס גלובסטק | `https://www.globes.co.il/webservice/rss/rssfeeder.asmx/FeederNode?iID=594` | C. תג autodiscovery של גלובס עצמה נלכד ב-[p-web](https://github.com/p-ai-org/p-web), וגם [calibre](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/globes_co_il.recipe) | תנאים לא נמצאו |
| כלכליסט טכנולוגיה | `https://www.calcalist.co.il/GeneralRSS/0,16335,L-3778,00.xml` (ו-`L-3928` להייטק) | D ([calibre](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/calcalist.recipe)) | גיל המתכון לא ידוע, והאתר עבר פלטפורמה. הכי לא ודאי. חלופה: `L-8` עם סינון |
| TheMarker היי-טק | `https://www.themarker.com/srv/tm-technation` | C ([Slixfeed](https://github.com/ThUnD3r-Gr33n/Slixfeed); [shai](https://github.com/TomerShech/shai)) | תנאים לא נמצאו |
| וואלה TECH | `https://rss.walla.co.il/feed/4000` | D (3 מופעים בלבד) | חלש |
| גיקטיים | `https://www.geektime.co.il/feed/` | C ([FamilyDashBoard](https://github.com/RajwanYair/FamilyDashBoard/blob/HEAD/worker/src/utils/allowlists.ts); [vox-feeds](https://github.com/bolcancode-maker/vox-feeds/blob/HEAD/hebrew_feeds.opml.xml)) | WordPress. אין פיד קטגוריית סייבר |
| אנשים ומחשבים | `https://www.pc.co.il/feed/` | C ([grimland-cyber](https://github.com/grimland-cyber/media/blob/HEAD/sources.json); [blog-criia-rss](https://github.com/zehlima/blog-criia-rss/blob/HEAD/data/feeds.json)) | מכסה הרבה סייבר ארגוני |
| Techtime / HWZone | `https://techtime.co.il/feed/` / `https://hwzone.co.il/feed/` | C ([blog-criia-rss](https://github.com/zehlima/blog-criia-rss/blob/HEAD/data/feeds.json)) | |

### מקורות ישראליים באנגלית

| מקור | כתובת | ראיה | הערה |
|---|---|---|---|
| Check Point Research | `https://research.checkpoint.com/feed/` | C, יותר מ-45 מופעים ([ThreatIntel-Aggregator](https://github.com/Ethan-Andrews/ThreatIntel-Aggregator); [CTI-MSTeams-Bot](https://github.com/JMousqueton/CTI-MSTeams-Bot)) | הפיד הישראלי החזק ביותר למחקר איומים, כולל איראן |
| Israel Defense, סייבר | `https://www.israeldefense.co.il/en/taxonomy/term/562/feed` (כללי: `/en/rss.xml`) | D לפיד הסייבר ([CTI-Platform](https://github.com/jeetpatel5767/CTI-Platform/blob/HEAD/config/sources.yaml)). C לכללי | פיד סייבר ייעודי, אבל רק פרויקט אחד משתמש בו |
| Ynetnews | `https://www.ynetnews.com/Integration/StoryRss3082.xml` | C | **תנאי RSS: "private, non-commercial use"**. לא לחבר |
| Times of Israel | `https://www.timesofisrael.com/feed/`. פיד הנושא `/topic/tech-israel/feed/` | C לכללי. E לפיד הנושא, שהחזיר **403** ב-14.9.2026 ([blog-criia-rss](https://github.com/zehlima/blog-criia-rss/blob/HEAD/reports/monitoring/2026-09-14_1200_BRT/feed_errors.md)) | לא נמצא פיד סייבר |
| Ctech (כלכליסט באנגלית) | `https://www.calcalistech.com/ctechnews/rss` ודומים | **E: כולן 404**, כולל ב-14.9.2026 ([revision.csv](https://github.com/zehlima/blog-criia-rss/blob/HEAD/research/rss-review-2026-09-14/revision.csv)) | לוותר |
| ClearSky, Hudson Rock (infostealers.com) | `clearskysec.com/feed/`, `infostealers.com/feed/` | E | רלוונטיים מאוד, לא אומתו |

### נימוסי משיכה: פחות בקשות, יותר זהות

שום אתר יעד לא הוחזר עם כותרות מטמון או עם robots.txt, ולכן הנימוסים נבנים מהסטנדרט ומשני המקורות שכן נבדקו. בפיד של Microsoft, בקשה מותנית עם `If-Modified-Since` החזירה **304**. ניסיון לשלוח את ה-ETag ב-`If-None-Match` בלי `Accept-Encoding: gzip` החזיר דווקא 200, כי ה-ETag נושא סיומת gzip ([Microsoft](https://www.microsoft.com/en-us/security/blog/feed/)). מכאן הכלל: שולחים את שתי הכותרות, וכל פעם עם אותה הגדרת דחיסה. בקשות מותנות הן הדרך התקנית למשוך בלי להוריד שוב את כל הקובץ ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests)). אלמנט `<ttl>` ב-RSS אומר כמה דקות מותר לשמור את הפיד במטמון ([RSS 2.0](https://www.rssboard.org/rss-specification)). מושכים מכל אתר בנפרד ולא במקביל. כשמגיע 403 או 429 מגדילים את ההמתנה בהדרגה, ואחרי כמה כישלונות ברצף משביתים את הפיד ושולחים התראה למנהל. ה-User-Agent צריך להיות מזהה וכנה, עם כתובת קשר, למשל `HakiraNewsBot/1.0 (+https://<domain>/bot)`.

| מקור | תדירות מומלצת (הערכה, אלא אם צוין) |
|---|---|
| RSS/Atom של חדשות | כל 1–3 שעות. שלוש השעות הנוכחיות בסדר |
| KEV | כל שעה בימי חול, או פעם ביום. השוואה לפי `cveID` ומעקב אחרי `catalogVersion` |
| NVD | כל שעתיים, לפי המלצת NVD, עם מפתח API ומראה מקומי |
| EPSS | פעם ביום, בקבוצות של 100 |
| Wordfence v3 | פעם ביום |
| Graph Message Center / Service Health | כל 1–3 שעות לכל טננט מחובר |
| HIBP breaches | פעם ביום |
| gov.il | 2–4 פעמים ביום, בלי עקיפת חסימות |

**הצעד הראשון בכל התוכנית הוא סקריפט בדיקה שרץ פעם אחת מהשרת של Hakira** ובודק כל כתובת בטבלאות. לכל כתובת רושמים קוד HTTP, סוג תוכן, מספר פריטים, תאריך הפריט החדש ביותר, אם יש `content:encoded` (טקסט מלא), אם יש ETag או Last-Modified, ואת ערך `<ttl>`. רק מקורות שעוברים את הבדיקה נכנסים למוצר. כל מקור שעבר עולה לרמה A.

## החוק מתיר כותרת וקישור; הסיכון האמיתי הוא בתנאי האתרים ובתרגום

### חוק זכות יוצרים הישראלי נוטה לטובת כותרת, תקציר וקישור

שלושה עקרונות בחוק זכות יוצרים, התשס"ח-2007, תומכים במודל של Hakira. **סעיף 5** מוציא מההגנה עובדות, נתונים ו"חדשות היום", ומגן רק על הניסוח ([WIPO Lex](https://www.wipo.int/wipolex/en/text/202010)). **סעיף 19 (שימוש הוגן)** בנוי לפי המודל האמריקאי. זו בדיקה פתוחה שמונה בין השאר דיווח עיתונאי, ציטוט וביקורת ([Pearl Cohen](https://www.pearlcohen.com/israeli-ministry-of-justice-opines-on-fair-use-of-copyrighted-content-for-ai-ml-training/)). כותרת, תקציר קצר וקישור מתאימים לה: המטרה אינפורמטיבית, החלק קטן, והקישור מביא תנועה לאתר ולא מחליף אותו. **בפסיקה**, בעניין ALIS נ' רוטר קבע בית המשפט המחוזי בתל אביב שקישור לתוכן מפר אינו הפרה ישירה. אחריות תורמת עשויה לקום רק כשיש ידיעה בפועל או "פורום אסור" שמעודד הפרה ([Stanford WILMap](https://wilmap.stanford.edu/node/30244); [2jk.org](https://2jk.org/english/?p=305)). בעניין אופלדורף נ' News1 (שלום פתח תקווה, 2013) נקבע ש-News1 לא הפרה כשפרסמה פריטים מפיד RSS של בלוגר. בית המשפט ראה בפרסום פיד מלא רישיון משתמע, News1 ציינה את המקור והסירה את התוכן מיד כשהתבקשה ([JPost](https://www.jpost.com/national-news/posting-rss-feed-items-not-copyright-infringement); [Eric Goldman](https://blog.ericgoldman.org/archives/2013/02/israeli_court_s.htm)). זה פסק דין של בית משפט שלום, ולכן הוא לא מחייב. בית משפט פדרלי לערעורים בארה"ב פסק הפוך ב-2021: אין רישיון משתמע להעתקת RSS ([PlagiarismToday](https://www.plagiarismtoday.com/2021/03/08/11th-circuit-no-implied-license-for-rss-scraping/)). ויש גבול. בעניין FAPL נ' פלוני (בית המשפט העליון, 2012) לא הוכר שימוש הוגן לאתר שהציג פרסומות, העביר את היצירה כמו שהיא ופגע בהכנסות של בעליה ([Stanford WILMap](https://wilmap.stanford.edu/node/30236)). המסקנה: **ככל שהתוכן של Hakira מחליף את הכתבה במקום להפנות אליה, הסיכון עולה.**

**תרגום הוא המקום שבו החוק מפסיק לעזור.** בין הזכויות הבלעדיות של היוצר נמצאת "עשיית יצירה נגזרת" ([WIPO Lex](https://www.wipo.int/wipolex/en/text/202010)), ותרגום הוא הדוגמה הקלאסית ליצירה נגזרת. תרגום אוטומטי של כתבה שלמה מ-BleepingComputer לעברית דורש אישור. **סיכום קצר שמספר את העובדות במילים חדשות** ("מה קרה, את מי זה מסכן, מה עושים") בטוח בהרבה, כי סעיף 5 משאיר את העובדות חופשיות. חוות הדעת של משרד המשפטים מדצמבר 2022 קבעה שאימון מודלים על יצירות מוגנות מותר בדרך כלל כשימוש הוגן. אבל היא **לא עוסקת בפלט**, ולכן לא נותנת הגנה לסיכומים ([Herzog](https://herzoglaw.co.il/en/news-and-insights/ministry-of-justice-opinion-on-the-use-of-copyrighted-works-for-machine-learning-purposes/)). לפי מדריך של Legal 500 מ-2026, בישראל עדיין אין רגולציית AI מחייבת ([Legal 500](https://www.legal500.com/guides/wp-content/uploads/sites/1/2026/08/Israel-AI.pdf)). לא נמצא פסק דין ישראלי על אגרגטורים של כותרות, על מסגור (framing) או על סיכומים שנכתבו ב-LLM.

### תנאי השימוש של האתרים מחמירים יותר מהחוק

המגבלות הקשות לא באות מחוק זכות יוצרים אלא מתנאי השימוש של האתרים. לפי התנאים של **Ynetnews**, ה-RSS הוא "a free service offered by Ynetnews to individuals for private, non-commercial use". התנאים מחייבים ייחוס ואוסרים דף ביניים בין הקישור לכתבה ([Ynetnews](https://www.ynetnews.com/article/bkh7s3p7t)). התנאים של **ynet.co.il**, שנראו רק בקטעים, אוסרים רובוטים וזחלנים, אוסרים ליצור בעזרתם "לקט, אוסף או מאגר" של תוכן ynet, ואוסרים מסגור ([ynet](https://www.ynet.co.il/article/bkswwa3sn)). **BleepingComputer** מחייבת אישור בכתב ל-"publication, sale, or redistribution" ([BleepingComputer](https://www.bleepingcomputer.com/user-agreement/)). **אתרים ממשלתיים ישראליים** שומרים על זכויות היוצרים של המדינה, אבל מתירים "ציטוט סביר" עם ציון המקור ואוסרים עיוות ([מבקר המדינה](https://www.mevaker.gov.il/En/Pages/Termsofuse.aspx); [ביטוח לאומי](https://www.btl.gov.il/About/Pages/תנאי%20שימוש.aspx)). התנאים של gov.il עצמו לא נמצאו. לא ברור אם תנאי שימוש מחייבים שרת שרק קורא כתובת RSS (הסכם "browsewrap"), וזו שאלה פתוחה לעורך דין. מנגד, חלק מהמקורות הכי שימושיים הם גם הכי נקיים משפטית: KEV (CC0), NVD (ציבורי), HIBP (CC BY 4.0 עם ייחוס) ו-Wordfence (חינם לשימוש מסחרי).

| סוג מקור | מה מותר לשמור ולהציג | מה לא עושים | בסיס |
|---|---|---|---|
| נתונים פתוחים (KEV, NVD) | הכול, כולל תרגום מלא ושילוב בדוחות | | CC0, ציבורי |
| HIBP | הכול, עם "מקור: Have I Been Pwned" וקישור גלוי | הצגה בלי ייחוס | [HIBP ToU](https://haveibeenpwned.com/TermsOfUse) |
| Wordfence | שימוש במוצר מסחרי | העברה, מכירה או רישוי משנה של המפתח | [Wordfence](https://www.wordfence.com/wordfence-intelligence-terms-and-conditions/) |
| ממשלתי (CISA, NCSC, מערך הסייבר) | כותרת, ציטוט קצר, סיכום משלכם, קישור, "מקור: מערך הסייבר הלאומי" | העתקת PDF שלם, ניסוח שמעוות את המקור | תנאי אתרים ממשלתיים |
| חדשות מסחריות (BleepingComputer, THN, גלובס, גיקטיים) | כותרת, סיכום של 1–3 משפטים במילים של Hakira שנכתב מתוך תקציר הפיד בלבד, שם המקור, קישור ישיר | טקסט מלא (גם כשהוא בפיד), תרגום מלא, מסגור או הטמעה, דף ביניים, קריאה אוטומטית של הכתבה המלאה | s.5, s.19, ALIS, תנאי האתרים |
| ynet ו-Ynetnews | עד שיש אישור: כותרת וקישור בלבד, או לוותר | שימוש מסחרי ובניית "מאגר" | [Ynetnews](https://www.ynetnews.com/article/bkh7s3p7t) |

ההגדרה הנוכחית של Hakira (כותרת, סיכום קצר וקישור) היא כבר הדפוס השמרני, עם שתי בדיקות. הראשונה: מאיפה בא "הסיכום הקצר". אם הוא העתק של תיאור ה-RSS של האתר, כדאי לקצר אותו מאוד, או להחליף אותו בסיכום של Hakira. גם הבלוג של Microsoft שולח טקסט מלא, ואותו לא שומרים. השנייה: להוסיף כתובת ונוהל להסרה מהירה לפי בקשה, כמו שעשתה News1. לפגישה עם עורך הדין כדאי להביא חמש שאלות. האם תנאי ynet ו-Ynetnews מחייבים שרת שקורא RSS. האם תקציר הפיד עצמו מותר להצגה. איך לנסח את תווית ה-AI. האם יש חובת סימון לתוכן שנוצר ב-AI, שאלה שלא נחקרה. והאם כדאי לבקש רישיון סינדיקציה מ-ynet ומגלובס.

### סיכום בעברית ב-AI זול, אם מייצרים אותו פעם אחת לכל פריט

הכלל הארכיטקטוני הוא **לייצר את התרגום והסיכום פעם אחת לכל פריט חדשות, לא פעם לכל לקוח.** את ההתאמה האישית ("רלוונטי לכם כי האתר שלכם רץ על WordPress 6.x, זוהה ב-28.11.2026") כותב קוד רגיל, לא המודל. כך העלות לא גדלה עם מספר הלקוחות. גם נגד "הזיות" של המודל יש כללים פשוטים. המודל מקבל רק את הכותרת ואת תקציר הפיד, יחד עם עובדות מובנות: מספר CVE, "הפעולה הנדרשת" מ-KEV, דגל הכופרה, ספק ומוצר. ההנחיה אומרת להשתמש רק בעובדות מהקלט, ולכתוב "לא צוין במקור" במקום לנחש גרסאות, תאריכים, קורבנות או תיקונים. הפלט הוא JSON בסכמה קבועה, עם השדות `title_he`, `summary_he`, `summary_en`, `smb_impact_he`, `action_he` ו-`mentions_cves[]`, דרך structured outputs. בקוד בודקים שכל CVE וכל מוצר שהמודל כתב מופיעים בקלט, ופריט שנכשל בבדיקה נפסל. ההמלצה "מה לעשות" נשארת כללית ובטוחה (לעדכן, להפעיל MFA, לבדוק עם ספק ה-IT), אלא אם KEV או הודעת היצרן נותנים פעולה ספציפית. לצד הטקסט העברי מוצגים הכותרת המקורית, הקישור והתווית "תורגם וסוכם אוטומטית ב-AI. ראו מקור". פריטים בתגית "ישראל" או בחומרה גבוהה עוברים בדיקה אנושית לפני שהם נשלחים במייל. נשמרים יומנים של המודל, של גרסת ההנחיה ושל hash הקלט. שימו לב: תכונת Citations של Claude לא עובדת יחד עם structured outputs, ולכן הבדיקה בקוד היא המנגנון.

| מודל | מחיר קלט/פלט למיליון טוקנים | לפריט (הערכה) | 6,000 פריטים בחודש (הערכה) | עם Batch API (חצי מחיר) |
|---|---|---|---|---|
| Claude Haiku 5.5 | $0.10 / $0.50 | כ-$0.0003 | כ-$1.7 | כ-$0.9 |
| Claude Sonnet 5.5 | $2 / $10 | כ-$0.006 | כ-$34 | כ-$17 |
| Claude Opus 5.5 | $4 / $20 | כ-$0.011 | כ-$68 | כ-$34 |

המחירים לקוחים מטבלת המחירים של Anthropic כפי שנשמרה ב-3.11.2026 ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)). ההנחות: כ-1,100 טוקני קלט וכ-350 טוקני פלט לפריט, ובערך 20 פידים עם 10 פריטים ביום כל אחד. ב-Haiku 5.5 ה"חשיבה" פועלת כברירת מחדל ברמת מאמץ בינונית, והיא מחויבת גם כשלא מוצגת. לכן כדאי להגדיר `effort: low` למשימה הפשוטה הזאת. לא נמדד כמה טוקנים נוספים העברית צורכת. Batch API מתאים כאן, כי משיכה כל שלוש שעות לא דורשת תשובה מיידית. ההחלטה בין Haiku ל-Sonnet צריכה לבוא מבדיקה קטנה: 20–50 פריטים שדובר עברית קורא ומדרג. Sonnet כנראה יכתוב עברית טבעית יותר. גם במקרה הזה העלות היא עשרות דולרים בחודש.

## יסודות האמון והחובות המסחריות חוסמים מכירה יותר מכל פיצ'ר

### אמון: ספק אבטחה בלי אימות דו-שלבי נכשל כבר בשאלון הראשון

עבור ספק אבטחה, אימות דו-שלבי וכניסה אחודה (SSO) הם כבר תנאי בסיס. התחייבות Secure by Design של CISA, שעליה חתמו גם Sophos, Snyk ו-Bugcrowd, דורשת ש-MFA ו-SSO יהיו זמינים "at no extra cost" ([CISA](https://www.cisa.gov/securebydesign/pledge); [Sophos](https://www.sophos.com/en-us/blog/sophos-provides-progress-on-its-pledge-to-cisas-secure-by-design-initiative)). תקן NIST SP 800-63B-4, שפורסם בגרסה סופית ב-31.7.2025, מכניס passkeys מסונכרנים להנחיות המרכזיות ([NIST](https://csrc.nist.gov/pubs/sp/800/63/b/4/final)). גם Google מלמדת בעלי עסקים קטנים, ברשימת הבדיקה בעברית שלה, להפעיל אימות דו-שלבי ([Google](https://knowledge.workspace.google.com/admin/security/security-checklist-for-small-businesses-1-100-users?hl=he)). מוצר שמטיף ל-MFA ולא מציע אותו מעורר חשד מיידי. ההתחייבות של CISA מבקשת גם מדיניות גילוי פגיעויות (VDP) עם הבטחה לא לתבוע חוקרים בתום לב ([CISA](https://cisa.gov/news-events/news/cisa-announces-secure-design-commitments-leading-technology-providers)). קובץ security.txt, לפי RFC 9116, דורש רק שני שדות חובה, Contact ו-Expires ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)). עמוד סטטוס עולה בין 0 ל-20 דולר בחודש, למשל במסלול החינמי או ב-Pro של Instatus ([Dupple](https://dupple.com/learn/best-status-page-services)). ההנחיה של מערך הסייבר לעסקים קטנים מזהירה שארגונים קטנים מגלים רק אחרי אירוע שאין להם מאיפה לשחזר ([INCD](https://www.gov.il/BlobFolder/generalpage/smb_backup/he/%D7%93%D7%92%D7%A9%D7%99%D7%9D%20%D7%9C%D7%9E%D7%93%D7%99%D7%A0%D7%99%D7%95%D7%AA%20%D7%92%D7%99%D7%91%D7%95%D7%99%20%D7%91%D7%A2%D7%A1%D7%A7%D7%99%D7%9D%20%D7%A7%D7%98%D7%A0%D7%99%D7%9D%20%D7%91%D7%A8%D7%90%D7%99%20%D7%94%D7%92%D7%A0%D7%AA%20%D7%94%D7%A1%D7%99%D7%99%D7%91%D7%A8%20v1.4.pdf)). Hakira צריכה לעשות בעצמה את מה שהיא ממליצה ללקוחות.

| # | פריט אמון | ערך | מאמץ (הערכה) | עלות (הערכה) |
|---|---|---|---|---|
| 1 | TOTP עם קודי שחזור. חובה לבעלים, למנהלים ולאנשי MSP | גבוה מאוד | 3–5 ימים | 0 |
| 2 | אימות כתובת דוא"ל, ואימות בעלות על דומיין ב-DNS TXT או בדוא"ל ל-admin@ | גבוה מאוד | 2–3 ימים | 0 |
| 3 | רשימת סשנים ומכשירים, ניתוק, התראה על מכשיר חדש, הגבלת ניסיונות כניסה, אימות מחדש לפעולות רגישות | גבוה | 3–5 ימים | 0 |
| 4 | security.txt, עמוד /security דו-לשוני (הצפנה במנוחה, scrypt, CSP, הרשאות M365 המדויקות, מיקום אחסון, ספקי משנה) ו-VDP | גבוה | 1–2 ימים | 0–5,000 ₪ לבדיקה משפטית |
| 5 | גיבוי מוצפן לספק או לאזור אחר, עותק שאי אפשר למחוק, תרגול שחזור רבעוני, RPO/RTO מפורסמים ותוכנית תגובה לאירוע בעמוד אחד | גבוה | 2–3 ימים | 20–100 ₪ לחודש |
| 6 | ניטור זמינות חיצוני ועמוד סטטוס | בינוני | חצי יום | 0–70 ₪ לחודש |
| 7 | יומן ביקורת שהלקוח רואה (כניסות, תפקידים, חיבור M365, ייצוא) | גבוה ל-MSP | 2–4 ימים | 0 |
| 8 | Passkeys | בינוני-גבוה | 5–10 ימים | 0 |
| 9 | כניסה עם Microsoft ו-Google | בינוני | 3–7 ימים | 0 |
| 10 | מבדק חדירה חיצוני (grey-box), מבדק חוזר ומכתב אישור | גבוה מול MSP | 2–3 שבועות של הספק | 15,000–45,000 ₪ |
| 11 | ביטוח E&O וסייבר ל-Hakira | גבוה לחוזי MSP | זמן של סוכן | 4,000–15,000 ₪ לשנה |
| 12 | ISO 27001 או SOC 2 | נמוך עכשיו | 4–9 חודשים | 60,000–150,000 ₪ בשנה הראשונה |

ארבע הערות על המספרים. פריטים 1–7 הם כ-3–4 שבועות פיתוח ופחות מ-10,000 ₪, וזה כל מה שעסק קטן או MSP ישראלי ישים לב אליו בפועל (הערכה). מבדק חדירה בינלאומי לאפליקציה קטנה עולה בין 3,400 דולר במחיר קבוע ([Pentest-Tools](https://pentest-tools.com/services/web-app-penetration-testing)) לבין 5,000–15,000 דולר בדרך כלל ([Bright Defense](https://www.brightdefense.com/resources/penetration-testing-pricing)). לא נמצא מחירון ישראלי, ולכן הטווח בשקלים הוא הערכה. המבדק צריך לכסות הפרדה בין דיירים, הסלמת תפקידים, הטיפול בטוקנים של M365, ושימוש לרעה בסריקה החינמית (SSRF). ביטוח E&O ל-SaaS עולה בארה"ב בממוצע 1,094–1,516 דולר לשנה ([TechInsurance](https://www.techinsurance.com/technology-business-insurance/saas-companies/cost); [Insureon](https://www.insureon.com/technology-business-insurance/saas-companies/cost)), והחציון של Vouch לסטארטאפים הוא 3,700 דולר ([Vouch](https://www.vouch.us/insurance101/tech-errors-and-omissions-insurance-cost)). פרמיות ישראליות לא נמצאו. **לא נמצאה עדות שעסקים קטנים בישראל מבקשים ISO 27001 או SOC 2.** מכון התקנים מאשר ת"י 27001 ולא מפרסם מחירים ([SII](https://www.sii.org.il/he/iso-27001)). מי שישאלו הם MSPs, מבטחים ולקוחות בינוניים, והם יתחילו בשאלון. עמוד /security, מכתב ממבדק חדירה ושאלון מוכן עונים על רוב הבקשות האלה בפחות מ-10% מעלות ההסמכה (הערכה). תוכנית bug bounty בתשלום, שהחציון שלה ב-Intigriti הוא כ-42,500 דולר לשנה ([CostBench](https://costbench.com/software/bug-bounty-pentest/intigriti/)), מוקדמת מדי.

### החובות המסחריות והמשפטיות בישראל: עוסק, חשבונית, סליקה, מסמכים ונגישות

**מבנה עסקי.** תקרת המחזור של עוסק פטור ב-2026 היא 122,833 ₪ ([כל-זכות](https://www.kolzchut.org.il/he/עוסק_פטור)). עוסק פטור לא יכול להוציא חשבונית מס, ולקוחות עסקיים רוצים חשבונית מס כדי לקזז מע"מ. המע"מ עומד על 18% מאז 1.1.2025 ([Herzog](https://herzoglaw.co.il/en/news-and-insights/vat-updates-for-2025-vat-rate-increase-israel-invoices-reform-and-the-economic-plan-bill/)). ההמלצה, שרואה חשבון צריך לאשר: לפתוח עוסק מורשה עכשיו, ולעבור לחברה בע"מ לפני חוזים גדולים או חוזי MSP. בחברה, ההגבלה של האחריות האישית חשובה במיוחד למוצר אבטחה שלקוח עלול להאשים אחרי פריצה. רישום חברה עולה כ-2,559 ₪ ברישום מקוון לפי טבלת 2025 ([רשם החברות](https://www.gov.il/BlobFolder/reports/companies-fee-rates-2020/he/companies-fee-rates-2025.pdf)). האגרה השנתית היא 1,338 ₪ בתשלום עד 31.3 או 1,777 ₪ אחרי 1.4.2026 ([gov.il](https://www.gov.il/he/service/company_partnership_annual_payment)).

**חשבונית עם מספר הקצאה.** מאז 1.6.2026, חשבונית מס מעל **5,000 ₪ לפני מע"מ** דורשת מספר הקצאה מרשות המסים, אחרת הלקוח העסקי לא יכול לקזז את המע"מ. הסף היה 10,000 ₪ מינואר 2026 ו-20,000 ₪ ב-2025 ([gov.il](https://www.gov.il/he/service/request-assignment-number-for-tax-invoice); [Herzog](https://herzoglaw.co.il/en/news-and-insights/vat-updates-for-2025-vat-rate-increase-israel-invoices-reform-and-the-economic-plan-bill/)). מנוי חודשי נשאר מתחת לסף. חשבונית שנתית או חשבונית ל-MSP עוברת אותו. לכן תוכנת החשבוניות צריכה לבקש את המספר אוטומטית. Morning עושה את זה ([Morning](https://www.greeninvoice.co.il/israel-invoice/)), ולפי מקור לא רשמי ה-API שלה דורש מסלול "Best" ומעלה, ו-webhooks דורשים מסלול "Extra" ([skillsmp](https://skillsmp.com/skills/skills-il-accounting-green-invoice-skill-md)).

**סליקה.** לפי גלובס, Stripe "does not operate in Israel" ולא יכולה להעביר כסף לחשבון בנק ישראלי ([Globes](https://en.globes.co.il/en/article-1001381078)). ב-2026 היא מגייסת Country Manager לישראל, אבל זה לא מוכיח שהשירות זמין ([Stripe](https://stripe.com/jobs/search?gh_jid=8267857)). לפי השוואות צד שלישי מ-2026, Grow גובה 0.75% לעסקה ו-59 ₪ לחודש, או 1% ו-29 ₪ במסלול Light. Cardcom גובה כ-1.2–1.8% ו-49–59 ₪ לחודש. PayPlus גובה 0.9–1.3% ו-0–150 ₪ לחודש ([arbiter.co.il](https://arbiter.co.il/credit-card-clearing-comparison)). המחירים פתוחים למשא ומתן. כדאי לשאול כל ספק אם האחוז כולל את עמלת חברת האשראי (ישראכרט, מקס, כאל), כי בישראל יש לעיתים שתי שכבות עמלה (ידע מוקדם). עמוד תשלום מתארח וטוקנים לחיוב חוזר משאירים את Hakira מחוץ לרוב דרישות PCI. **ללקוחות הראשונים מספיקים העברה בנקאית, חשבונית ידנית וקוד הרישיון הידני שכבר קיים.** Paddle ו-Lemon Squeezy מתאימים רק למכירות לחו"ל, כי עסק ישראלי מצפה לחשבונית מס עברית מספק ישראלי.

**מסמכים משפטיים.** תיקון 13 לחוק הגנת הפרטיות נכנס לתוקף ב-14.8.2025 ([Library of Congress](https://www.loc.gov/item/global-legal-monitor/2025-11-17/israel-amendment-to-privacy-protection-law-goes-into-effect/)). בסבב האכיפה הראשון, ביולי–ספטמבר 2026, **נקנס גם עסק פנאי קטן, בגלל הודעת פרטיות חלקית באתר** ([StarAudit](https://staraudit.org/news/israel-s-first-administrative-fines-under-amendment-13-a-new-enforcement-era-for-privacy-c)). בנתונים של לקוחותיה (M365, דוא"ל, ממצאים) Hakira היא "מחזיק". **תקנה 15** לתקנות אבטחת המידע, 2017, מחייבת הסכם עם כל גורם חיצוני שמקבל גישה למידע אישי, כולל חובת דיווח על אירועים ([IAPP](https://iapp.org/news/a/the-new-israeli-data-security-regulations-a-tutorial); [נוסח רשמי](https://www.gov.il/BlobFolder/legalinfo/data_security_regulation/en/5777%E2%80%932017.pdf)). חבילת המסמכים כוללת תנאי שימוש, מדיניות פרטיות בעברית ובאנגלית, הסכם עיבוד עם רשימת ספקי משנה, ומסמכי אבטחה בסיסיים לפי התקנות. תנאי השימוש צריכים לכסות: הצהרה של הלקוח שהוא מורשה לסרוק כל דומיין שהוא מוסיף, אימות בעלות, "אין אחריות שנמצא כל ליקוי", תקרת אחריות, תנאי מנוי, היקף ההרשאה ל-M365 וחוק ישראלי. מחיר של עורך דין לחבילה כזאת לא נמצא במקור. ההערכה היא 8,000–25,000 ₪. נקודת פתיחה מתבנית SaaS מוכרת, עם התאמה ובדיקה של עורך דין ישראלי, זולה יותר. ממונה הגנת פרטיות (DPO) כנראה לא נדרש בשלב ההשקה, ועורך הדין צריך לאשר.

**נגישות.** אתרים ואפליקציות שנותנים שירות לציבור חייבים לעמוד בת"י 5568 ברמה AA, שמבוסס על WCAG 2.0, ולפרסם הצהרת נגישות לפי תקנה 35ה ([תקנות](https://in.bgu.ac.il:443/logistics/DocLib/Pages/accessibility/accessibility-adjustments.pdf)). אפשר לתבוע **פיצוי של עד 50,000 ₪ בלי להוכיח נזק** ([כל-זכות](https://www.kolzchut.org.il/he/הנגשת_אתרי_אינטרנט_ואפליקציות_לאנשים_עם_מוגבלות)), ותביעות ייצוגיות נפוצות ([Maariv](https://www.maariv.co.il/news/law/article-1027996)). לפי מקורות משניים יש פטור לעסק עם מחזור ממוצע של עד 100,000 ₪ ([User-A](https://user-a.co.il/en/legislation/website-accessibility-exemptions-israel-are-you-eligible)). אבל צריך להוכיח אותו, והוא נעלם עם הצמיחה. האתר השיווקי, הסריקה החינמית, ההרשמה והתשלום בוודאות בתוך התחולה. אם גם הממשק אחרי הכניסה בתוכה, זו שאלה לעורך דין. ווידג'ט נגישות לבדו לא נחשב מספיק (ידע מוקדם).

**דיוור.** לפי חוק הספאם (סעיף 30א לחוק התקשורת), פרסומת בדוא"ל או ב-SMS בלי הסכמה מראש חושפת לפיצוי של **עד 1,000 ₪ לכל הודעה** בלי הוכחת נזק ([כל-זכות](https://www.kolzchut.org.il/he/פיצוי_בגין_משלוח_דברי_פרסומת_ללא_הסכמה_של_הנמען_%28חוק_הספאם%29)). מותר לשלוח לעסק הודעה אחת שמבקשת הסכמה לקבל פרסומות, בתנאי שההודעה עצמה אינה פרסומת ([law.co.il](https://www.law.co.il/en/news/2016/08/19/israeli-anti-spam-law-amended-for-first-time/)). בפועל: תיבת הסכמה לא מסומנת מראש בהרשמה ובסריקה החינמית, תיעוד ההסכמה, המילה "פרסומת" בכותרת, קישור הסרה, והתראות שירות בלי תוכן שיווקי.

| # | חובה מסחרית או משפטית | ערך | מאמץ | עלות |
|---|---|---|---|---|
| 1 | עוסק מורשה, רו"ח, מע"מ ומס הכנסה | חוסם | 1–2 שבועות קלנדריים | רישום בחינם. רו"ח כ-300–800 ₪ לחודש (הערכה) |
| 2 | תוכנת חשבוניות עם API ומספר הקצאה אוטומטי | חוסם לעסקאות שנתיות ול-MSP | 2–5 ימי חיבור (הערכה) | עשרות עד מאות ₪ לחודש (לא אומת) |
| 3 | גבייה: העברה בנקאית עכשיו, וספק סליקה מקומי עם טוקנים אחר כך | חוסם | 0, ואחר כך 1–2 שבועות | 0.75–1.8% ועוד 0–150 ₪ לחודש |
| 4 | תנאי שימוש, מדיניות פרטיות ו-DPA לפי תקנה 15 | חוסם | 2–4 שבועות עם עו"ד | 8,000–25,000 ₪ (הערכה) |
| 5 | מסמכי אבטחת מידע לפי תקנות 2017 | גבוה | 2–4 ימים | 0, או יועץ |
| 6 | נגישות AA בעמודים הציבוריים והצהרת נגישות | גבוה (סיכון תביעה) | כשבוע | כמה אלפי ₪ לבדיקה מקצועית (הערכה) |
| 7 | הסכמת דיוור ותיוג "פרסומת" | גבוה | 1–2 ימים | 0 |
| 8 | חברה בע"מ | בינוני, וגבוה לפני חוזי MSP | | כ-2,559 ₪ ועוד 1,777 ₪ לשנה |
| 9 | מענק תנופה של רשות החדשנות | אופציונלי | בקשה | 200,000–250,000 ₪ ב-80% ([IIA](https://innovationisrael.org.il/en/calls_for_proposal/venture-incubators-2025/)) |

## הפיצ'רים והערוצים שיביאו את הלקוחות הראשונים

### ארבעה פיצ'רים זולים עונים על השאלות שהמבטח והרגולטור כבר שואלים

**מוכנות לביטוח.** טופסי הבקשה של מבטחי סייבר לעסקים קטנים שואלים בעיקר אותן שאלות. Coalition שואלת היכן נאכף MFA: בדוא"ל, בגישה מרחוק (VPN, RDP) ובחשבונות מנהל, והאם יש גיבוי שבועי לפחות, מנותק או ברשת נפרדת ([Coalition application mapper](https://cyber-application-mapper.theartofservice.com/carriers/coalition/)). טופס של CFC שואל באיזה אחוז מהמחשבים אין EDR ([Managed Nerds](https://www.managednerds.tech/blog/cyber-insurance-mfa-edr-questions)). At-Bay מבטיחה חיסכון של עד 15% בפרמיה למי שמפעיל בקרות M365 חשובות ([At-Bay](https://at-bay.com/?p=2952)). חלק מהתשובות Hakira כבר יודעת לתת עם ראיה: MFA במשתמשים ובמנהלים, כללי העברת דואר ו-DMARC. את השאר הלקוח ממלא בעצמו: גיבוי עם צילום מסך, EDR ותדירות עדכונים. התוצר הוא "חבילת ביטוח" ב-PDF בעברית ובאנגלית. **לא נמצא מבטח שמקבל רשמית דוח סריקה של צד שלישי במקום הסריקה שלו**, ולכן הניסוח הוא "מוכן כדי לעזור לענות על שאלות נפוצות. השאלון והסריקה של המבטח גוברים". טופסי הבקשה של מבטחים ישראליים לא נמצאו בפומבי.

**מיפוי לתיקון 13 ולמערך הסייבר.** הקנס על עסק הפנאי הקטן, בגלל הודעת פרטיות חלקית, מראה שגם ליקוי שנראה באתר נאכף ([StarAudit](https://staraudit.org/news/israel-s-first-administrative-fines-under-amendment-13-a-new-enforcement-era-for-privacy-c)). מכאן בדיקה פסיבית חדשה וזולה: האם יש בעמוד הבית או בתחתית האתר קישור ל"מדיניות פרטיות", והאם היא בעברית. מדווחים רק על קיום ולא על איכות. את הממצאים הקיימים אפשר למפות לרמה הבסיסית של תקנות אבטחת המידע ([Melnik](https://www.melnik.org.il/database-security-level-israel/)) ול"7 כללי הברזל" של מערך הסייבר לעסקים קטנים ([gov.il](https://www.gov.il/he/pages/iron_rules_for_cyber_protection_for_small_and_businesse)). הנוסח המוצע, שעורך דין צריך לבדוק: "ממצאים אלה עשויים לשמש ראיה טכנית תומכת לחלק מהדרישות. אינם מהווים חוות דעת משפטית או אישור עמידה". לעולם לא כותבים "עומד בדרישות".

**דליפות פרטי התחברות.** HIBP מוכרת מסלולי Pro "designed for MSPs and organisations managing customer domains". המחיר מתחיל ב-**379 דולר לחודש ל-50 דומיינים** בתשלום שנתי, וכל מסלולי Pro כוללים stealer logs ([HIBP](https://haveibeenpwned.com/Subscription); [HIBP support](https://support.haveibeenpwned.com/hc/en-au/articles/7627506052111-We-re-an-MSP-can-we-monitor-the-domains-of-other-organisations-we-provide-services-to)). מסלול Core לא מתיר חיפוש עבור צד שלישי ([HIBP ToU](https://haveibeenpwned.com/TermsOfUse)). ב-2025 HIBP אמרה שתאסור כנראה על משווקים חוזרים ([The Register](https://www.theregister.com/2025/02/13/hibp_reseller_ban/)). החשבון: 379 דולר ל-50 דומיינים הם כ-25 ₪ לדומיין בחודש. לכן Pro 1 משתלם רק מכ-20 דומיינים משלמים ומעלה (הערכה). עד אז אפשר להשתמש בבדיקה החינמית של Hudson Rock, שמחזירה רק ספירות, כ"טיזר" בסריקה החינמית. קודם צריך לוודא שהתנאים מתירים שימוש מסחרי ([Hudson Rock](https://www.hudsonrock.com/free-api-key)). אף פעם לא שומרים או מציגים סיסמאות.

**DMARC מנוהל.** Gmail החריפה את האכיפה מנובמבר 2025 ([Google](https://support.google.com/a/answer/14229414)). Microsoft דורשת SPF, DKIM ו-DMARC משולחים של יותר מ-5,000 הודעות ביום מאז 5.5.2025 ([Microsoft](https://techcommunity.microsoft.com/blog/exchange/exchange-online-to-require-authentication-for-high-volume-senders/4399730)). לפי מדגם שאינו מייצג, ל-75.8% מהדומיינים הישראליים לא היה DMARC אפקטיבי ביולי 2026 ([dmarcdkim](https://dmarcdkim.com/dmarc-adoption/israel/july-2026)). מקלט בסיסי לדוחות RUA הוא 2–4 שבועות עבודה (הערכה). הספרייה הפתוחה parsedmarc כבר יודעת לפרסר את הדוחות ([parsedmarc](https://pypi.org/project/parsedmarc/8.3.0/)). מדלגים על דוחות RUF, שמכילים תוכן של הודעות.

| # | פיצ'ר | ערך | מאמץ (הערכה) | עלות שוטפת | סיכון משפטי |
|---|---|---|---|---|---|
| 1 | עמוד חדשות דו-שכבתי עם התאמת KEV (שלבים 1–3 בתוכנית) | גבוה | 3–5 שבועות בשלבים | 0 לנתונים. AI כ-$1–35 לחודש | נמוך |
| 2 | תצוגת מוכנות לביטוח וחבילת PDF | גבוה | כ-2 שבועות | 0 | נמוך, בתנאי שלא כותבים "מאושר" |
| 3 | מיפוי לתיקון 13 ולמערך הסייבר, ובדיקת "מדיניות פרטיות קיימת" | גבוה בישראל | כ-2 שבועות ועו"ד | 0 | בינוני (ניסוח) |
| 4 | תוספות לקונסולת MSP: קליטת CSV, דוח גיוס ממותג, אימות דרך admin@, קבלת סיכון עם תפוגה, webhook לכרטיסי PSA | גבוה ל-MSP | 3–4 שבועות | 0 | נמוך |
| 5 | Message Center ו-Service Health של M365 | בינוני-גבוה | כשבוע | 0 | נמוך |
| 6 | דליפות: Hudson Rock כטיזר, ואחר כך HIBP Pro | גבוה | 1–2 שבועות | $379 לחודש מ-Pro 1 | בינוני-גבוה (stealer logs) |
| 7 | מקלט DMARC RUA | בינוני-גבוה | 2–4 שבועות | נמוכה | נמוך |
| 8 | התראות WhatsApp (תבניות utility), Slack ו-Teams | בינוני | 1–2 שבועות | כ-$0.0053, בערך 2 אגורות, להודעה ([QuickWA](https://quickwa.com/blog/whatsapp-business-api-pricing-israel)) | נמוך, אם נשלחות רק הודעות תפעוליות למי שהסכים |
| 9 | דוח PDF חודשי, היסטוריה של 24 חודשים, API ו-webhooks | בינוני | 2–3 שבועות | אחסון | נמוך |
| 10 | Google Workspace בהרשאות Admin SDK לקריאה בלבד | תלוי ביקוש | 3–6 שבועות | אימות רגיל לוקח 3–5 ימי עסקים. הרשאות Gmail מוגבלות מחייבות CASA ([Google](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification)) | נמוך |
| לא | סימולציית פישינג ואיסוף מהדארקנט | | מאמץ גבוה מאוד | | גבוה: פרטיות עובדים (הלכת איסקוב), ושוק עברייני |

### ספקי IT ראשונים, רואי חשבון אחריהם, מבטחים וחברות תקשורת בסוף

בישראל היו ב-2024 כ-685,000 עסקים. ל-30.4% מהם יש 1–4 עובדים, ל-9.9% יש 5–19, ול-2.6% יש 20–99 ([OECD](https://www.oecd.org/en/publications/financing-smes-and-entrepreneurs-2026_075d8058-en/full-report/israel_e39ce641.html)). בסקר של משרד הכלכלה שכלל 902 עסקים, העסקים עם 5–20 עובדים היו החשופים ביותר למתקפות (11%) ([ICE](https://www.ice.co.il/digital-140/news/article/997997)). רוב העסקים הקטנים קונים סייבר כתוספת זולה מחברת התקשורת. Cybiz של HOT מתחילה ב-49 ₪ לחודש וכוללת גם סריקת אתר ודוא"ל ([Calcalist](https://www.calcalist.co.il/shopping/article/bkigt44vjx)), ו-Cybiz Defense עולה 119 ₪ לחודש ([kamaze](https://www.kamaze.co.il/Companies/7494/Hot/Business)). Coro גובה 6.99–8.99 דולר למשתמש ([Capterra](https://www.capterra.com/p/182368/Coronet/pricing/)). לא נמצא שובר או סבסוד ממשלתי לסייבר בעסקים קטנים. **ההמלצה היא לתמחר לפי דומיין או טננט, לא לפי משתמש**, כדי לא להיכנס להשוואה ישירה עם חבילות endpoint. ההשערות שעלו במחקר נעות בין 49–79 ₪ לחודש לדומיין במסלול בסיסי ו-149–249 ₪ במסלול "עסק" עם M365 ודוח ראיות, לבין השערה גבוהה יותר של 99–199 ₪ לניטור ו-299–499 ₪ למסלול עסק. ל-MSPs ההשערה היא מחיר מחירון של 79–149 ₪ לטננט, עם 20–35% הנחה לפי דרגה. לא נמצא סקר ישראלי על נכונות לשלם, ולכן **את הטווח הזה צריך להכריע בשיחות עם לקוחות, לא בדוח.**

**הערוץ הראשון הוא ספקי ה-IT (MSPs).** לפי Kaseya, כ-71% מה-MSPs דיווחו ב-2026 על צמיחה בהכנסות מסייבר, הגבוהה מכל קטגוריית שירות ([Kaseya](https://www.kaseya.com/wp-content/uploads/dlm_uploads/2026/04/Kaseya_2026-State-of-the-MSP_report_2026.pdf)). אבל "client apathy", אדישות הלקוח, הפכה ב-2025 למכשול מספר אחת במכירת אבטחה ([Kaseya](https://www.kaseya.com/blog/key-findings-from-kaseyas-2025-global-msp-benchmark-report/)). לכן ה-MSP צריך כלי שכנוע, לא עוד בדיקות. Guardz נותנת ל-MSPs רישיון חינמי לשימוש פנימי, דוחות "Cyber Risk Prospecting" לגיוס לקוחות ועמלת הפניה של עד 1,000 דולר ([MSSP Alert](https://msspalert.com/news/guardz-builds-msp-business-with-no-cost-community-shield-plan); [Channel Futures](https://channelfutures.com/security/guardz-rolls-out-growth-hub-for-msps)). Coro נותנת 25%, 30% ו-35% הנחה ממחיר המחירון לפי דרגה ([Coro](https://coro.net/partners/msps)). אצל Hakira, **הדוח הממותג לגיוס לקוחות הוא "פיצ'ר הרוצח"**: סריקה חינמית של דומיין של לקוח פוטנציאלי, בעברית, עם הלוגו של ה-MSP, שהוא מביא לפגישת מכירה. זה כמעט קיים כבר, כי הסריקה החינמית ודוח הראיות כבר בנויים. **הערוץ השני הוא רואי חשבון ועורכי דין**, דרך וובינרים על תיקון 13 עם לשכות המסחר ולה"ב. **השלישי הוא סוכני ביטוח ומבטחים.** יש לזה תקדימים: Sayata הישראלית סורקת עסקים מבחוץ עבור חתמים ושיתפה פעולה עם AXA ([Insurance Journal](https://insurancejournal.com/news/international/2019/03/28/521827.htm)), והפניקס השקיעה ב-Guardz ([CTech](https://www.calcalistech.com/ctechnews/article/me21lhfo7)). חברות התקשורת באות אחרונות, כי מחזורי הרכש שלהן ארוכים.

יעדי המשפך הם הערכות שנגזרו מנתוני השוואה. במודל freemium ב-B2B נחשבים 3–5% המרה לתשלום "טוב" ו-8–12% "מצוין", והחציון ב-2026 הוא 8% ([ChartMogul](https://chartmogul.com/reports/saas-conversion-report/)). היעדים ל-Hakira: 10–20% מהסריקות החינמיות הופכות לחשבון. 40–60% מהחשבונות "מופעלים" בתוך 24 שעות, כלומר מאמתים דומיין, מפעילים ניטור ובמקרה הטוב מחברים M365. ו-8–15% מהמופעלים משלמים בתוך 60 יום. **מדד הצפון (North Star, המדד האחד שכל הצוות מכוון אליו) צריך להיות "תיקונים מאומתים בחודש לכל טננט פעיל"** ולא מספר הסריקות, כי זה הערך שהמוצר מבטיח. באתר הציבורי אפשר להשתמש ב-Plausible בלי עוגיות, מ-9 דולר לחודש ([Seline](https://seline.com/blog/plausible-analytics-pricing)), ובאפליקציה לשלוח אירועים מהשרת ל-PostHog, בלי הקלטת מסכים בעמודים שמציגים ממצאים ([PostHog](https://posthog.com/pricing)). דף הנחיתה צריך לכלול מחירים בשקלים עם ציון אם המע"מ כלול, רצועת אמון (2FA, הצפנה, הרשאות M365 לקריאה בלבד, תאריך מבדק חדירה, קישור ל-/security ולעמוד הסטטוס), דוח לדוגמה, עמוד ל-MSPs, הסבר על תיקון 13, כפתור וואטסאפ והצהרת נגישות.

## תוכנית הפעולה: 19 צעדים לפי סדר, מהבדיקה מהשרת ועד השותפים

הסדר נקבע לפי שלושה עקרונות. קודם מה שזול וחוסם מכירה, אחר כך מה שהופך את עמוד החדשות לערך, ורק אחר כך מה שמרחיב את השוק. כל המאמצים והעלויות בטבלה הם הערכות, חוץ מעמלות הסליקה והאגרות שמצוטטות למעלה. סך הפיתוח בשורות 1–13 הוא כ-9–15 שבועות עבודה של מפתח אחד (הערכה). לכן העמודה "מתי" קובעת סדר ולא לוח זמנים מחייב. אם הזמן קצר, שורות 1–9 הן המינימום שכדאי להשלים לפני שמוכרים.

| # | מתי | מה עושים | מי | מאמץ (הערכה) | עלות (הערכה) | איך יודעים שהצליח |
|---|---|---|---|---|---|---|
| 1 | שבוע 1 | סקריפט שבודק מהשרת כל כתובת בדוח ורושם קוד, סוג תוכן, מספר פריטים, תאריך אחרון, טקסט מלא או תקציר, ETag ו-ttl | מפתח | חצי יום עד יום | 0 | טבלה עם תוצאה לכל כתובת. רק מה שעבר נכנס |
| 2 | שבוע 1 | יישור עמוד החדשות למדיניות המשפטית: כותרת, סיכום קצר משלכם, שם מקור וקישור ישיר. בלי טקסט מלא, עם תווית AI וכתובת להסרה. פיצול ICS של CISA. User-Agent מזהה ובקשות מותנות | מפתח | 1–2 ימים | 0 | אין פריט עם יותר מכ-300 תווים מהמקור |
| 3 | שבוע 1 | פתיחת עוסק מורשה, רו"ח ותוכנת חשבוניות. גבייה בהעברה בנקאית עם קוד רישיון | מייסד ורו"ח | 1–2 שבועות קלנדריים | כ-300–800 ₪ לחודש לרו"ח | חשבונית מס ראשונה יוצאת כחוק |
| 4 | שבועות 1–3 | אמון: 2FA, אימות דוא"ל ודומיין, ניהול סשנים, הגבלת ניסיונות ויומן ביקורת | מפתח | 10–17 ימים | 0 | כל המנהלים עם 2FA |
| 5 | שבועות 1–3 | security.txt, /security, VDP, עמוד סטטוס, גיבוי מחוץ לספק עם תרגול שחזור, ותוכנית תגובה לאירוע | מפתח | 4–6 ימים | 20–170 ₪ לחודש | שחזור מוצלח מתועד |
| 6 | שבועות 1–4 | עורך דין: תנאי שימוש, פרטיות, DPA, נוסח "ראיה תומכת", חמש השאלות על החדשות, גבולות הסריקה החינמית, הסכמת דיוור והצהרת נגישות | מייסד ועו"ד | 2–4 שבועות קלנדריים | 8,000–25,000 ₪ | מסמכים מפורסמים באתר |
| 7 | שבועות 3–5 | שכבה עליונה, גרסה 1: משיכת KEV, "חדש השבוע", התאמה ברמת ספק לטכנולוגיות שזוהו (רמת "מידע"), מייל רק על התאמות וסיכום שבועי לשאר | מפתח | 3–5 ימים | 0 | לקוחות עם רכיב קצה מקבלים התראה ביום שהפגיעות נוספה |
| 8 | שבועות 3–5 | מקורות חדשים שעברו בדיקה (Microsoft, NCSC, Check Point Research, Israel Defense, פידים עבריים), מילות מפתח בעברית והשבתה אוטומטית של פיד שנכשל | מפתח | 3–5 ימים | 0 | יש פריטים בעברית כל שבוע |
| 9 | שבועות 4–6 | צנרת סיכום עברי: Haiku 5.5 ב-Batch, פלט מובנה, בדיקת CVEs, תווית ותור בדיקה. הערכה על 20–50 פריטים עם דובר עברית | מפתח | 5–10 ימים | כ-$1–35 לחודש | 0 פריטים עם CVE שלא היה בקלט |
| 10 | שבוע 4 | פנייה למערך הסייבר לפיד רשמי או הלבנה. פנייה ל-ynet וגלובס אם רוצים תקצירים | מייסד | כמה שעות | 0 | תשובה בכתב |
| 11 | חודש 2 | התאמה מדויקת: מראה NVD, טבלת CPE, Wordfence v3, EPSS וארבע רמות ביטחון. התראה רק ל"מאומת" ול"סביר" שנמצאים ב-KEV | מפתח | 2–3 שבועות | 0 | אחוז ההתראות שהלקוח מסמן כשגויות |
| 12 | חודש 2 | Message Center ו-Service Health ב-Graph, בסבב ההסכמה הבא | מפתח | כשבוע | 0 | הודעות טננט מופיעות בשכבה העליונה |
| 13 | חודש 2 | נגישות AA בעמודים הציבוריים, דף נחיתה עברי עם מחירים, ו-15–20 שיחות עם עסקים ו-5–10 עם MSPs | מפתח ומייסד | 1–2 שבועות פיתוח ו-3 שבועות שיחות | כמה אלפי ₪ לבדיקת נגישות | טווח מחיר מוכרע ושאלת M365 מול Google מוכרעת |
| 14 | חודשים 2–3 | סליקה מקומית עם טוקנים, וחשבונית ב-API עם מספר הקצאה | מפתח | 1–2 שבועות | 0.75–1.8% ועוד 0–150 ₪ לחודש | חיוב חודשי אוטומטי עם חשבונית |
| 15 | חודשים 2–3 | מוכנות לביטוח, מיפוי לתיקון 13 ולמערך הסייבר, ובדיקת מדיניות פרטיות | מפתח ועו"ד | 2–3 שבועות | 0 | MSP או סוכן משתמש בחבילה בפגישה |
| 16 | חודשים 2–4 | תוספות לקונסולת MSP, ו-5–10 שותפי עיצוב עם רישיון חינמי ודוח ממותג | מפתח ומייסד | 3–4 שבועות | 0 | MSP משלם אחרי הפיילוט |
| 17 | חודש 3 | מבדק חדירה עם מכתב אישור, וביטוח E&O וסייבר | ספקים | 2–3 שבועות קלנדריים | 15,000–45,000 ₪, ועוד 4,000–15,000 ₪ לשנה | מכתב מפורסם ב-/security |
| 18 | חודשים 3–6 | דליפות (Hudson Rock, ואחרי כ-20 דומיינים משלמים HIBP Pro), DMARC RUA, WhatsApp, Slack ו-Teams, passkeys ו-SSO | מפתח | 7–12 שבועות | מ-$379 לחודש ל-HIBP | תיקונים מאומתים בחודש לטננט עולים |
| 19 | חודשים 6–12 | Google Workspace לפי ביקוש, חברה בע"מ, דוח נתונים ישראלי לתקשורת, פיילוט עם מבטח או סוכן, ISO 27001 רק לפי דרישה | כולם | | | מכתב כוונות עם שותף |
| לא | — | לא בונים: טקסט מלא או תרגום מלא של כתבות, עקיפת Cloudflare ב-gov.il, סימולציית פישינג, איסוף מהדארקנט, ציון "אתם פגיעים" על סמך כותרת שרת | | | | |

## מסקנה

התובנה המרכזית היא שעמוד החדשות של Hakira הוא לא ערוץ תוכן. הוא הרחבה של מנוע מסלולי התקיפה. כל רשומה חדשה ב-KEV שמתאימה למוצר שזוהה היא קשת חדשה בגרף, והתיקון האחד שמנתק אותה מגיע עם ראיה ועם רמת ביטחון. הכותרות הן רק המעטפת. מה שמצדיק תשלום הוא ההודעה "זה נוגע לכם, וזה מה שעושים". יש כאן גם התאמה נדירה בין ערך לבין ביטחון משפטי. המקורות שהכי שווים ללקוח (KEV, NVD, Wordfence, Graph) הם גם הנקיים ביותר משפטית, ואילו המקורות המסוכנים יותר, אתרי החדשות המסחריים, תורמים בעיקר עניין וקידום. לכן ההחלטה המשפטית הזהירה, כותרת וקישור בלבד, כמעט לא עולה כלום במוצר.

שני דברים השתנו בהבנה. הראשון: מערך הסייבר הוא גם מקור וגם שותף פוטנציאלי. החסימה ב-Cloudflare היא לא בעיה טכנית לעקוף. היא סיבה לפנות אליו. והפורטל החינמי שהמערך השיק בנובמבר 2026 הופך סריקה חד-פעמית ליתרון זמני בלבד, כך שהחפיר האמיתי הוא ניטור רציף, התאמה בעברית והוכחת תיקון. השני: מה שמפריד היום בין Hakira לבין הלקוח המשלם הראשון אינו טכנולוגיה. מספיקים כחודש של יסודות זולים: 2FA, חשבונית עם מספר הקצאה, DPA והצהרת נגישות. מוצר אבטחה שנכשל בבדיקת האמון של עצמו לא יגיע אף פעם לשלב שבו הלקוח רואה את סיפורי התקיפה.
