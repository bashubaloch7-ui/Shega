# Mess Ledger v8 — Publish Guide (Roman Urdu)

Ye aap ka **purana v7 version hi hai** — wohi screens, wohi labels, wohi
hisaab kitab. Naya kuch nahi add kiya, sirf:

1. **Thora professional dashboard style** — saaf logo/icons (emoji khatam),
   behtar cards, stat tiles, sidebar/topbar, loading screen.
2. **Calendar se roz ke days** — admin roz ka day enter karta jaye.
3. **Live time/date dashboard par** aur **Add Expense mein date + time**.
4. **Settle + auto Previous** — jo settle na ho, dues agle mahine
   Previous mein khud aa jate hain.
5. **Advance** — admin ke paas para member ka advance dues se minus.
6. **Hisaab admin ke through** — member apna expense add kar sakta hai,
   approve admin karega; baaki sab sirf admin, members dekh sakte hain.
7. **Invisible security fixes** — jo nazar nahi aate lekin data mehfooz
   rakhte hain.

Purana data (groups, members, expenses) waisa hi chalega — Firebase project
aur data model same rakha hai.

## Calendar days kaise kaam karte hain

- Statement → **Days & Previous Balance** mein har member ke days par tap
  karein, calendar khul jayega. Jis din member mess mein tha, wo date tap
  karein (present ho jayegi), dobara tap karne se absent.
- **“Aaj ka day”** wali row se roz aaj ki hazri ek tap mein lag jati hai.
- **Sab present** = mahine ki aaj tak ki saari dates present.
  **Clear** = saari dates absent.
- Aane wali (future) dates band hain — roz ka day usi din ya baad mein
  lagayein.
- Days ka count wohi purane hisaab mein jata hai: total mess ÷ total days
  × member ke days. Discount, Bills tick, previous balance, Bought, Net,
  Received — sab purana tareeqa.
- Purane months jahan sirf total number likha tha, wo waisay hi chalte
  rahenge. Pehli dafa calendar kholne par purana total pehle utne din
  present dikhayega — save karne se pehle dates check kar lein.
- “Set all to 30 days” aur “Copy last month's days” purane button bhi hain;
  ye calendar dates bhi saath set kar dete hain. February mein din mahine
  ke dinon (28/29) tak hi lagenge.

## Mahina 1 se 30/31 tak

**Mahina 1 se 30/31 tak. Mahina khatam to hisaab band, agla mahina
1 tareekh se naya hisaab shuru. Purana mahina sirf admin reopen kar
sakta hai.**

- Calendar mein utni hi dates aati hain jitne din ka mahina hai
  (Jan 31, Apr 30, Feb 28/29 leap year ke hisaab se).
- Mahina guzar jaye to wo mahina band (read-only) ho jata hai: days,
  bills aur expenses us mahine mein change nahi honge. Statement dekh
  sakte hain, PDF/CSV bhi nikal sakta hai.
- Naya mahina fresh shuru hota hai: days 0 se, admin roz hazri lagata
  jaye. Bills/days khud copy nahi hote. Discount purane tareeqe se aage
  chalta hai. Previous balance ab auto aata hai (neeche dekhein); purane
  months jahan admin ne khud Previous likha tha, wo waisay hi rahenge,
  auto unhein nahi chherega.
- Agar purane mahine mein kuch theek karna ho to admin Statement mein
  ja kar **Reopen this month** dabaye, kaam karke phir **Close this
  month** kar de.
- Admin jab naye mahine mein app kholta hai to pichla mahina khud band
  (locked) save ho jata hai, aur pichle mahine ka unsettled balance naye
  mahine ke Previous mein auto add ho jata hai.
- Dues ki payment purane mahine ki bhi record ho sakti hai (paisa baad
  mein milta hai), ye band nahi hai.

## Live time/date aur expense time

- Dashboard (Summary) ke sab se upar **live date aur time** hai — din ka
  naam, poori date aur seconds ke saath time, har second update hota hai.
  Time aap ke phone ke time ke hisaab se hai.
- **Add Expense** mein Date ke saath **Time** bhi hai. Form khulte hi aaj
  ki date aur abhi ka time khud aa jata hai; chahein to badal lein.
  Save ke baad form dobara aaj ki date/time par aa jata hai.
- Expense lists mein date ke saath time bhi dikhta hai, maslan
  “11 Dec 2026 · 9:45 PM”. Purane expenses jin mein time nahi tha, un
  mein sirf date dikhegi.
- Edit expense mein bhi date + time dono badal sakte hain.
- Time ka hisaab par koi asar nahi — mahina sirf date se banta hai.
  Expenses date, phir time ke order mein lagte hain.
- Expenses wali CSV mein Time ka column bhi hai; PDF ki purchase list
  mein date ke saath time aata hai. Statement wali table bilkul purani
  hai.

## Settle, auto Previous aur Advance

**Settle (is mahine ke dues):** Dues & Payments mein har member ke saamne
**Settle** button hai. Jis ne paisay clear kar diye hon, admin Settle
dabaye, confirm kare — poora remaining aaj ki date/time ke saath payment
record ho jata hai, Remaining 0, aur agle mahine Previous 0 aayega.
Thora paisa aaya ho to **+ Partial payment** use karein.

**Auto Previous:** Jo member settle na kare, us ke bache hue dues agle
mahine ke **Previous** mein khud add ho jate hain. Admin ko kuch likhna
nahi parta. Jis ka paisa lena hai (receivable/advance bacha hua), us ka
Previous minus (credit) mein aata hai. Statement mein Previous wala
khana ab auto dikhta hai — wahan type nahi karna.

**Previous settle karna:** Naye mahine mein Dues ke neeche **Previous
dues** wala hissa aata hai. Paisay jama ho jayein to admin **Settle
Previous** dabaye — payment **pichle mahine** mein record hoti hai aur
Previous **0** ho jata hai. Double count nahi hota: naya mahina sirf
utna hi kam hota hai jitna Previous tha. Thora paisa aaya ho to
**+ Partial previous** — Previous utna hi kam ho jayega. Credit
(minus Previous) wapas/adjust ho jaye to bhi Settle Previous se 0 ho
jata hai.

**Advance:** Agar kisi member ka advance admin ke paas para hai, to
Dues ke neeche **Advance (admin ke paas)** mein **+ Add Advance** se
amount, date, time aur note add karein. Wo paisay us member ke hisaab
se **minus** ho jate hain: dues 700 hon aur advance 1000 ho to
Remaining 0 aur bacha hua 300 agle mahine Previous mein credit (minus)
auto aayega. Advance 400 ho to Remaining 300 rahega. Statement ke
Received khane mein payments + advance dono shamil hain.

**Hisaab admin ke through — member expense approve admin karega:**
Member **Add Expense** mein apna expense (date + time, item, category,
amount; Paid by usi ka naam locked) bhej sakta hai. Wo expense
**Waiting for approval** mein rehta hai aur **approve honay tak hisaab
mein shamil nahi hota**. Admin wahan **Approve** kare to hisaab mein aa
jata hai, **Reject** kare to kabhi shamil nahi hota. Member apni pending
entry edit/delete kar sakta hai, lekin approve honay ke baad nahi, aur
band (closed) mahine mein expense nahi bhej sakta. Admin ka apna add
kiya expense direct approved hota hai.
Calendar days, bills, payment, advance aur settle sirf admin enter
karta hai. **Shared Bills mein admin jo bill add karay, usay Edit
(modify) aur Delete bhi kar sakta hai** — Edit par naam, amount, type
(shared sab / selected members / personal), selected members aur Paid by
badal sakta hai, save karte hi hisaab dobara ban jata hai. Delete par
confirm ke baad bill hisaab se nikal jata hai. Band (closed) mahine
mein bill edit/delete nahi hota, pehle admin Reopen karay. Members
Summary, Statement, Shared Bills ki list, Dues, Records, Reports,
Members aur Help dekh sakte hain, lekin bill add/modify/delete nahi
kar sakte; admin wale page member ke liye nahi khulte. Rules bhi yahi pabandi lagate hain: member sirf apna
pending expense likh sakta hai, approve khud nahi kar sakta.

## Security fixes (invisible)

- Join codes ki list band hai — sirf exact code check hota hai. Join code
  sirf group owner/admin bana sakta hai.
- Har collection par data validation hai (amount, date, time, calendar
  days 1–31, waghera).
- Purana hard-coded admin email aur personal WhatsApp number hata diya.
- PDF library sirf report mangne par load hoti hai, app tez khulti hai.
- Double-tap se duplicate expense na bane, is liye Save par “Saving…”
  aata hai.

Jo cheezein **nahi** add ki gayin (aap ne mana kiya tha): settle-up,
recurring bills, receipt photo, invite link/QR, search, notifications,
neeche wali navigation, install button. Sidebar aur screens bilkul
purane wale hain.

## Files

Update package **`mess-ledger-v8-update.zip`** mein ye 10 files hain.
Zip khol kar files waisi hi upload karni hain:

| File | Kahan jayegi |
|---|---|
| `index.html` | GitHub (poori app, v8) |
| `manifest.webmanifest` + `icon.svg` + `icon-192.png` + `icon-512.png` | GitHub (phone par app icon/install) |
| `sw.js` | GitHub (tez load / offline cache) |
| `privacy.html` + `terms.html` | GitHub (Privacy Policy aur Terms pages) |
| `firestore.rules` | **GitHub par nahi** — Firebase Console → Firestore → Rules mein paste karke Publish |
| `README-PUBLISH.md` | Sirf parhne ke liye, upload zaroori nahi |

`check_v8.py` (test script) aur `TEST-REPORT.md` zip mein nahi hain,
wo sirf check karne ke liye hain.

**Privacy/Terms contact:** `privacy.html` aur `terms.html` mein developer
contact lag gaya hai — Mubasher Habib, bashubaloch7@mail.com,
WhatsApp +966554317612. Upload se pehle kuch likhne ki zaroorat nahi.

## Publish karne ke steps (isi order mein)

1. **Backup pehle:** purani app mein admin login karke
   Backup → Download Full Backup kar lein. Purani `index.html` aur purane
   rules ki copy bhi alag rakh lein (rollback ke liye). Nayi files
   daalne se purana data khatam nahi hota — data Firebase mein hai,
   file mein nahi.
2. **GitHub par files upload karein:** zip khol kar ye 8 files purani
   files ki jagah upload/replace kar dein: `index.html`,
   `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`,
   `sw.js`, `privacy.html`, `terms.html`. Commit kar dein.
   (`firestore.rules` GitHub par upload nahi karni.)
3. **Firebase rules lagayein:** Firebase Console → Firestore Database →
   Rules → purane rules hata kar `firestore.rules` ka poora content
   paste karein → **Publish**. Files aur rules ek hi waqt mein lagayein.
4. **Hard refresh karein:** website khol kar hard refresh karein
   (computer par Ctrl+Shift+R; phone par site band karke dobara kholein,
   zaroorat pare to browser cache clear karein) taake nayi file aaye,
   purani cache wali na chale.
5. **Test karein (lazmi) — admin aur ek member login dono se:**
   - Admin login → dashboard par live time/date chal raha hai?
   - Neeche **Privacy Policy** aur **Terms of Use** link khol kar dekhein,
     dono pages khulte hain? Help mein bhi ye link hain.
   - Statement → kisi member ke days par tap karke calendar kholein,
     kuch dates present/absent karke Save karein, hisaab check karein.
   - “Aaj ka day” se aaj ki hazri lagayein.
   - Add Expense mein date + time dekh kar ek expense save karein, list
     mein date ke saath time aaya?
   - Member login → **Add Expense** khulna chahiye; apna expense
     (date + time) bhej kar dekhein, wo **Waiting for approval** mein
     aaye aur hisaab mein abhi shamil na ho. Phir admin login →
     Add Expense mein pending entry **Approve** karein → ab hisaab mein
     shamil ho jaye. Ek aur member expense **Reject** karke dekhein ke
     wo hisaab mein nahi aata. Member ko Shared Bills ki list sirf
     dekhni chahiye — bill add/Edit/Delete, payment, advance, settle aur
     calendar days change nahi karne chahiyein. Admin login se Shared
     Bills mein ek bill **Edit** karke amount/type badlein, hisaab
     (Statement ka Other/Bought) update check karein, phir ek test bill
     **Delete** karke dekhein ke hisaab se nikal gaya.
   - Dues mein kisi member ka **Add Advance** karke dekhein: dues se
     minus hua? Phir **Settle** karke Remaining 0 check karein.
   - Previous dues wale member ka **Settle Previous** karke dekhein:
     Previous 0 hua aur is mahine ka hisaab double count to nahi hua?
   - Naya test account bana kar join code se request bhejein → admin
     approve kare. Ek naya test group bhi bana kar dekhein.
   - Pichle mahine ki statement kholein — band (CLOSED) hai? Admin
     Reopen karke phir Close karke dekhein.
   - PDF report aur CSV download karke dekhein, PDF **Share** bhi
     karke dekhein.
   - Settings → Payment list se ek payment aur ek advance add karke
     dekhein, member ko dues clear / advance balance nazar aaya?
   - Settings → Language Urdu aur Pashto karke dekhein, phir wapas
     English kar dein.
   - Dues mein WhatsApp button se ek member ko detail message bhej kar
     dekhein.
   - Phone par site khol kar sidebar menu check karein.
6. Sab theek ho to members ko bata dein ke nayi version live hai.

## Agar kuch ghalat ho jaye (Rollback)

1. Purani `index.html` wapas upload kar dein.
2. Firebase Console → Rules mein purane rules wapas paste karke Publish
   kar dein.
3. Data delete nahi hota. Calendar days ka count purani app mein bhi
   sahi dikhega (days number saath save hota hai), expense/payment ka
   time aur advance ka type purani app ignore kar degi (advance purani
   app mein aam payment jaisa dikhega, hisaab waisa hi rahega).
   Previous auto wala flag bhi purani app ignore kar degi — Previous ki
   rakam save rehti hai.

## Khayal rakhein

- Rules lagane ke baad agar koi bohat purana record edit na ho (maslan
  bohat lamba item name), to pehle TEST-REPORT.md parh lein.
- Ek mahine mein zyada se zyada 100 members ke calendar days save ho
  sakte hain (aam mess group ke liye kaafi hai).

## Member Statement page
Member ko Statement page par Days/Discount wali settings (Days & Previous Balance card, calendar, discount %) nazar nahi aati — ye sirf admin ko dikhti hain. Member ko Monthly Bills (sirf dekhne ke liye) aur sab members ka poora hisaab (Monthly Statement table) nazar aata hai.

## Balance list aur Members list privacy

Dashboard ke Your balance aur My Account mein hisaab ab is list
tarteeb se aata hai (label left, amount right):

```
Previous due            00
Your purchase           000
Your advance balance    000
Your total dues         000
```

Previous due = pichle mahine ka balance, Your purchase = is mahine ki
khareedari, Your advance balance = admin ke paas bacha hua advance,
Your total dues = abhi dena baaki (settle/advance cover ho to 0).

Members page par member ko sirf members ke naam nazar aate hain —
email, number aur days sirf admin dekh sakta hai.

## Dashboard par sirf apna balance

Dashboard se sab members ke "Member balances" hata diye gaye hain.
Ab dashboard par **Your balance** card mein har member ko sirf apna
balance nazar aata hai (Previous due / Your purchase / Your advance
balance / Your total dues) — baaki kisi ka nahi. Admin ko bhi
dashboard par sirf apna balance dikhta hai; sab members ka hisaab
admin Dues & Payments mein dekh sakta hai. Member ko Dues &
Payments mein bhi sirf apna dues/previous/advance nazar aata hai.
Statement table mein sab ka hisaab pehle ki tarah sab ko dikhta hai.
Account member se link na ho to balance ki jagah note aata hai ke
admin se account link karwayein.

## Dashboard purani tarteeb par

Dashboard (Summary) bilkul purani v7 file jaisi tarteeb mein hai:
live date/time clock sab se upar, phir notice ticker, month stepper,
6 stats (Total expenses, Rate per day, You owe / You get back / Paid,
To collect, Received, Remaining), Daily expenses chart, Your balance
(sirf apna — purani Member balances wali jagah par), Category change
vs last month, Spending trend (6 months), Spending by category,
Paid by member, aur Latest expenses. Style professional hai (SVG
icons, saaf cards), baaki sab screens aur hisaab waisa hi hai.

## Settings: Payment list, advance, language (naya)

- **Settings → Payment list** (sirf admin): member chunein, Type
  **Payment** ya **Advance** select karein, amount, date, time aur note
  likh kar save karein. Entry selected month mein save hoti hai (month
  label form ke upar dikhta hai) aur dues/status foran update ho jata
  hai. Neeche us month ki saari payments + advances ki list hai (nayi
  pehle, Payment/Advance badge, date+time, note). Ghalat entry **Edit**
  se theek ya **Delete** se hata sakte hain — hisaab khud recalculate
  ho jata hai. Member ko Settings nahi dikhta; member apna status
  Dues / My balance mein dekhta hai: dues khatam hon to **"Dues clear ✓"**
  aur advance bacha ho to **My advance balance** mein amount nazar aata
  hai. Dues screen ke purane Settle / Partial payment / Add Advance
  buttons bhi pehle ki tarah chalte hain (same data).
- **My labels (professional English):** balance ab is tarteeb se hai —
  **Previous due / My purchase / My advance balance / My total dues**,
  card ka title **My balance**, dashboard par **My total dues / My
  credit / Dues clear**. "Your purchase / You owe" wali purani wording
  hata di gayi hai.
- **Settings → Language** (sirf admin): **English / اردو (Urdu) /
  پښتو (Pashto)**. Language group mein save hoti hai aur sab members ko
  wahi language dikhti hai; member language change nahi kar sakta.
  Urdu/Pashto mein layout right-to-left ho jata hai, naam aur numbers
  waise hi rehte hain. **Firestore rules dobara publish karna zaroori
  hai** (language field ki validation rules mein add hai).
- **PDF purana tareeqa hi hai:** Monthly Statement PDF (landscape,
  purane 14 columns, purchase details, har member ki alag receipt),
  6-Month Report aur CSVs bilkul purane format mein hain. Language
  Urdu/Pashto ho tab bhi PDF purani English format mein banta hai.
  Ab **Download** ke saath **Share Statement (PDF)** button bhi hai
  (Statement screen aur Reports dono mein; 6-Month Report ka Share bhi
  hai): phone par share sheet khulti hai (WhatsApp waghera). Jahan
  file share support na ho, PDF download ho jata hai aur WhatsApp par
  month ki summary text khul jati hai — PDF attach kar ke bhej dein.
- **WhatsApp details (admin):** Dues & Payments mein har member ke
  saath green **WhatsApp details** button hai. Member ka number saved
  ho (Members page → Phone) to seedha usi number par polite message
  khulta hai: Previous due / My purchase / My advance balance / My
  total dues, due date (agar set ho) aur payment ki request — group ki
  selected language (English/Urdu/Pashto) mein. Dues clear hon to
  message mein "dues clear" aur advance balance aata hai, payment
  request nahi. Number saved na ho to pehle number add karne ko kehta
  hai; cancel karein to WhatsApp contact picker khul jata hai. Member
  ko ye button nahi dikhta aur kisi ka number bhi nahi dikhta.

### Live test checklist (publish se pehle, asal Firebase par)

1. Admin Settings → Payment list se ek Payment add karein — member ke
   Dues/My balance mein dues kam/clear nazar aaye.
2. Admin ek Advance add karein — member ko My advance balance dikhe.
3. Payment list se entry Edit aur Delete kar ke dekhein — hisaab
   recalculate ho.
4. Settings → Language Urdu karein, phir Pashto, phir English — sab
   screens, RTL layout aur member account par bhi check karein; member
   language change na kar sakay.
5. Statement/Reports se PDF Download aur Share dono check karein
   (phone par WhatsApp share; computer par download + WhatsApp text).
6. Dues se WhatsApp details: number walay member, baghair number walay
   member, dues-clear member — teeno message check karein.
7. Updated `firestore.rules` Firebase console mein publish karein.

### My balance — poori detail (naya)

Dashboard ke **My balance** card aur Statement ke **My Account** card
mein ab poori detail isi tarteeb mein aati hai (label left, amount
right):

```
Previous due            100.00 SAR
My mess expense         200.00 SAR
My bills                200.00 SAR
Other charges            80.00 SAR
My purchase             330.00 SAR
My advance balance        0.00 SAR
My total dues           180.00 SAR
```

- **My mess expense** = is mahine ka mess share (discount ke baad).
- **My bills** = rent + electricity + water + Wi-Fi ka share.
- **Other charges** = shared bills / personal charges ka share.
- Hisaab: Previous due + My mess expense + My bills + Other charges
  − My purchase − payments/advance applied = My total dues.
- Labels teeno languages mein hain: English / اردو (میرا میس خرچ،
  میرے بل، دیگر اخراجات) / پښتو (زما د میس لګښت، زما بیلونه،
  نور لګښتونه).

## Firebase FREE (Spark) + GitHub Pages FREE — load kam rakha hai

Ye version free plan ke liye optimize hai. Koi paid cheez nahi:
Cloud Functions nahi, Firebase Storage nahi, koi paid API nahi.
PDF member ke phone/browser mein banti hai, server par load nahi.

### Kya optimize kiya
- Login par sirf **current + previous month** ka data aata hai.
  Purane months sirf tab load hote hain jab aap Records/Reports
  kholein, purane month par jayein, ya Backup lein.
- 6-month trend purane months ke saved total (`messTotal`) se banta
  hai — har dafa purane saare expenses nahi parhne parte. Pehli dafa
  admin app khole to purane totals ek dafa save ho jate hain.
- Firestore offline cache on hai: dobara app kholne par data phone
  se aata hai, server se sirf changes — reads bohat kam lagte hain.
- Ek jaisi value dobara save nahi hoti; bills/days/share/discount
  ki rapid changes ek hi write mein batch ho jati hain.
- Activity log sirf kholne par aata hai (latest 50), WhatsApp
  message kholne par koi write nahi hoti.
- Page halka hai: `index.html` ~188KB, GitHub Pages gzip ke baad
  ~53KB. Koi webfont nahi (phone ka apna font), jsPDF sirf PDF
  banate waqt load hota hai. Service worker app shell cache karta
  hai; Firebase data cache nahi hota.
- GitHub Pages par cache headers set nahi ho sakte — koi baat nahi,
  service worker HTML hamesha fresh lata hai aur icons cache se.

### Andaza istemal (6 members, mahine ke ~100 expenses)
- Pehle: ek login par ~1,000 Firestore reads (8 months ka data).
- Ab: ek login par ~270 reads. Trend totals save honay ke baad
  dobara login par cache ki wajah se is se bhi kam.
- Roz ke writes aam tor par 30 se kam (expenses, payment, days).
- Firebase Spark free limit: roz 50,000 reads, 20,000 writes,
  1GB storage. Ye app us ke andar aaram se rehti hai — saalon ka
  hisaab bhi kuch MB se zyada nahi hoga.
- Backup lete waqt saara purana data ek dafa parha jata hai, is
  liye Backup roz roz na lein, mahine mein ek dafa kaafi hai.

### Tips
- Mahina khatam ho to band rehne dein; purana month sirf zaroorat
  par kholein, us se purana data load nahi hota.
- Members ko kahein app home screen par install kar lein — phir
  page cache se khulta hai, data bhi kam lagta hai.

## Update 13 Dec 2026 — Daily Meal + professional dashboard

Test website mein check ki hui tabdeeliyan ab asal version mein hain:

- **Daily Meal / Common:** gosht/murgi/sabzi jaisa aaj ka khana sirf tick
  kiye hue khane walon mein barabar (masalan Meat 100, 5 khane wale = 20
  each); oil/masalay/chawal Common mein purane days-rate hisaab se.
  Discount sirf Common hisse par. Member sirf apna expense likhta hai,
  Daily Meal/Common aur khane walon ke tick admin approve karte waqt
  chunta hai (calendar present pehle se tick). Auto pehchan naam se
  suggest karti hai, admin badal sakta hai.
- **Purane expenses:** admin unhein bhi edit karke Daily Meal/Common kar
  sakta hai ya delete kar sakta hai. Edit na karein to purana expense
  Common hi rahega aur purana hisaab bilkul nahi badlega. Firebase mein
  save purana data kharab nahi hoga — naye fields (mealType/eaters)
  optional hain.
- **Dashboard:** chhoti Bismillah, salaam header, side par sirf chhoti
  date (time nahi), chhota month pill, pending approval alert, dues
  progress, khula Daily expenses graph (har dandi par paisay, tap par
  detail), month report card, Quick Add button.
- **Professional:** naya Bowl+Ledger logo/branding, top-class login,
  mobile bottom menu, member avatar, halki animation, expense
  search/filter, notification ghanti, pehli 3-step guide.
- **Fast/free:** koi heavy image/font nahi (system fonts), PDF library
  sirf PDF dabane par, charts hisaab ke baad, pehle sirf current +
  previous month ka data, offline cache.

### Is update ko publish karne ke steps

1. **Firebase rules dobara publish karein** (rules badle hain):
   Firebase Console → Firestore Database → Rules → `firestore-rules.txt`
   ka saara text paste karke **Publish**.
2. **GitHub par ye files upload/replace karein:** `index.html`, `sw.js`,
   `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`
   (privacy.html/terms.html waisay hi hain, chahein to dobara upload kar
   dein). Zip khud upload na karein, pehle unzip karein.
3. 1–2 minute baad https://www.chill-grill.com refresh karke check
   karein: login, purane records, ek Daily Meal expense, PDF.
