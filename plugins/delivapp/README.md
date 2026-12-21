# DelivApp for Claude

Set up online ordering and delivery for your restaurant, then run it, in a conversation with Claude.

## What you can do

- Build or update your menu: categories, dishes, prices, extras and pictures.
- Set delivery zones, delivery fees, minimum order and delivery times.
- Run promotions and coupons.
- Ask about sales, orders and couriers.
- Build your restaurant's website: pages, the menu bar and the footer, photos, a contact form, and publish them.

## Getting started

1. Install the plugin. In the Claude app: Customize → Plugins → Add marketplace → `parshim/delivapp-claude-plugin`.
   In Claude Code: `/plugin install delivapp --marketplace parshim/delivapp-claude-plugin`.
2. When Claude first uses DelivApp, it asks you to connect. Sign in with your DelivApp account, or choose
   **Create a DelivApp account** on the sign-in page.
3. Ask, in Hebrew or English. For example, "set up delivery to Herzliya for 25 ₪, minimum order 100 ₪".

Claude confirms with you before it changes anything, and you can see each change in the DelivApp admin and its
history.

## Access

What Claude may see and change is what your DelivApp user may: the same roles as in the admin. The account owner
decides which users may connect an AI assistant.

The website is edited by the account owner's role, with the access "AI: website" allowed for the user. Its Site
Builder is switched on for the site by DelivApp (on a plan account, a plan that includes the website).

## More than one account

Claude works on one DelivApp account at a time: the one you signed in to. To work on another restaurant, sign out
of DelivApp and sign in again with that account's user (`user@account`):
- Claude Code: `/mcp` → `delivapp` → Re-authenticate.
- Claude app or claude.ai: Settings → Connectors → disconnect DelivApp and connect it again.

Ask "which account am I in?" at any time.

## Pictures

Pictures that are already online (your old site, your online menu, a link you send) need nothing: DelivApp
copies them from their address.

To upload a picture from a file you attach, Claude needs `ai.delivapp.com` allowed for code execution, in Claude's
settings (Capabilities). On a Team or Enterprise plan, the organisation's admin sets it. Without it, upload those
pictures in the DelivApp admin.

---

# DelivApp ל-Claude

הקימו הזמנות אונליין ומשלוחים למסעדה, ונהלו אותם בשיחה עם Claude.

## מה אפשר לעשות

- לבנות ולעדכן תפריט: קטגוריות, מנות, מחירים, תוספות ותמונות.
- להגדיר אזורי משלוח, דמי משלוח, מינימום הזמנה וזמני משלוח.
- להפעיל מבצעים וקופונים.
- לשאול על מכירות, הזמנות ושליחים.
- לבנות את אתר המסעדה: עמודים, תפריט עליון ותחתית, תמונות וטופס יצירת קשר, ולפרסם אותם.

## איך מתחילים

1. מתקינים את התוסף.
2. בפעם הראשונה ש-Claude פונה ל-DelivApp, הוא יבקש להתחבר. נכנסים עם חשבון DelivApp, או בוחרים
   **Create a DelivApp account** בדף הכניסה.
3. שואלים בעברית או באנגלית, למשל: "תגדיר משלוח להרצליה ב-25 ₪, מינימום הזמנה 100 ₪".

Claude מאשר איתכם לפני כל שינוי, וכל שינוי מופיע בממשק הניהול של DelivApp ובהיסטוריה שלו.

## יותר מחשבון אחד

Claude עובד על חשבון DelivApp אחד בכל פעם: החשבון שאליו התחברתם. כדי לעבוד על מסעדה אחרת, מתנתקים מ-DelivApp
ומתחברים שוב עם המשתמש של החשבון האחר (`user@account`):
- Claude Code: `/mcp` ← `delivapp` ← Re-authenticate.
- אפליקציית Claude או claude.ai: Settings ← Connectors ← מנתקים את DelivApp ומחברים מחדש.

אפשר לשאול בכל רגע "באיזה חשבון אני?".

## תמונות

תמונות שכבר נמצאות ברשת (האתר הקודם, התפריט אונליין, קישור ששלחתם) לא דורשות שום הגדרה: DelivApp מעתיק אותן
מהכתובת שלהן.

כדי להעלות תמונה מקובץ שצירפתם, Claude צריך ש-`ai.delivapp.com` יהיה מותר להרצת קוד, בהגדרות של Claude
(Capabilities). בתוכנית Team או Enterprise, מנהל הארגון מגדיר את זה. בלי זה, מעלים את התמונות האלה בממשק
הניהול של DelivApp.
