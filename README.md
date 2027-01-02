# HostelNest — Girls & Boys Student Hostels in Bahawalpur

**Live app: https://callmeahsanzafar.github.io/hostelnest/**

Bahawalpur mein girls hostel ya boys hostel dhundna hai? HostelNest mein **102 student hostel** (48 girls hostel, 54 boys hostel) aur **4 private apartments** naam, ilaqay aur phone number ke saath hain — Islamia University Bahawalpur, Railway Campus, Satellite Town, Faisal Colony, Goheer Town, Riaz Colony, Model Town aur Cantt ke qareeb. Seedha malik se rabta karo.

Find a student hostel in Bahawalpur, Punjab, Pakistan — search by hostel name or area, filter by facilities (AC, mess, transport, WiFi), and call the owner directly.

Bahawalpur (Punjab) ke students ke liye app: student pehle profile banata hai (boy/girl, naam, university/college), apni location lagata hai (maslan Railway Campus Bahawalpur, Islamia University Abbasia Campus, Baghdad-ul-Jadeed Campus, Model Town, Satellite Town, Cantt), aur phir us ilaqay ke hostel nazar aate hain.

## Aam apps jaisa asaan istemal (29 Dec 2026)

- Neeche 5-tab navigation: **Home, Hostels, Register, Owner, Safety** — har ek ke saath nishan aur naam, select hua tab ubhra dikhta hai. Hostel detail par bhi Hostels tab select rehta hai.
- Upar **sticky search bar** har screen par nazar aata hai; kahin se bhi naam/ilaqa likho, seedha hostel list khul jati hai. Search saaf karne ka ✕ button bhi hai.
- Hostel list aam app jaisi hai: number/avatar, naam, location, rating wali pill aur › nishan; dabane se detail, detail par saaf **← Back** button.
- Buttons baray hain (kam az kam 48px), dabane par foran rang badalta hai, aur screen badalne/search par upar chhota loading ishara aata hai.
- Girls/Boys switch, filter chips aur Card/List toggle baray aur saaf hain.
- Pehli screen par 3 qadam saaf likhe hain: hostel dhoondo, tafseel/rasta dekho, malik se rabta karo.
- Kisi mashhoor app ka design, naam, rang ya cheez copy nahi ki — sirf aam pehchanay hue tareeqay istemal hue hain. Raftaar barqarar hai, koi bhaari library nahi lagi.
- QC: asal Chromium mobile (390x844), saare 5 navigation button, sticky search, search/clear, Girls/Boys, Card/List, filter, detail se Back, Urdu RTL — console errors 0. Screenshots: `test-screenshots/35-home-familiar.png` se `38-urdu-nav.png`.

## Asal hostel data (29 Dec 2026)

- App mein **20 asal Bahawalpur hostel** dale gaye hain: **12 girls hostel aur 8 boys hostel**.
- Source: Google/places data (`data/places-raw.json`, kul 22 hostel mile thay). Sirf wohi likha hai jo data mein tha: **hostel ka naam, pata/ilaqa aur phone number**. Call aur WhatsApp button asal number par kaam karte hain.
- Har asal hostel par nishan hai: **"Google par mojood — malik se tasdeeq baqi"**. Kisi ko Verified badge nahi diya gaya.
- Kiraya, advance, facilities, security (CCTV/guard/biometric/warden/gate timing), khaali seats, menu, rules aur tasveer data mein nahi thay — in sab ke liye saaf **"Malik se confirm karo"** likha hai, kuch ghada nahi gaya. Tasveer ki jagah placeholder hai, asal tasveer malik dega.
- Rating shuru mein **"Abhi koi rating nahi"** hai — koi jhooti rating ya comment nahi dala gaya.
- **2 hostel abhi list se bahar rakhe hain** kyun ke naam se girls/boys wazeh nahi tha: **Jamshaid Hostel** aur **Zahoor Palace Hostel** ("Boys/Girls confirm karo" — malik se tasdeeq ke baad sahi list mein dalenge, andaza nahi lagaya gaya).
- **Jameel Hostel for Boys** ka phone number data mein mojood nahi tha, is liye us par number ki jagah "Number mojood nahi — malik se confirm karo" likha hai.
- Sample hostel hata diye gaye hain; sirf "Malik Test Misal" ek sample listing banata hai jo saaf sample naam ke saath aati hai.
- Tasdeeq baqi hai: har hostel ke malik se phone par kiraya, facilities, security, seats aur tasveer confirm karke phir Verified badge dena.

**Banaya:** Muhammad Ahsan Zafar, Bahawalpur — Bachelor in Artificial Intelligence, Islamia University Bahawalpur.

## Kya karta hai

1. **Profile screen** — boy/girl chuno, naam aur university/college likho, location chuno. Girls ko sirf girls hostel aur boys ko sirf boys hostel nazar aate hain.
2. **Hostel list** — chuni hui location ke ilaqay walay pehle. Har card par asal naam, pata, phone, "Google par mojood — malik se tasdeeq baqi" ka nishan, aur kiraya/facilities ki jagah "Malik se confirm karo".
3. **Hostel detail** — tasveer ki jagah (gallery placeholder), pata, phone, Call / WhatsApp button asal number par, security checklist aur facilities mein "Malik se confirm karo", aur "Report karo" button.
4. **Filter** — kiraya ki hadd (Rs 8,000 / 12,000 / 18,000 tak) aur facility chip: AC, Apna Mess, Transport, WiFi, Generator/UPS, Attached Bath, High Security. Card/List view aur naam/ilaqa search bhi hai (tafseel neeche walay hisse mein).
5. **Hifazat screen** — girls ki privacy, number chhupana, sirf verified student ko asal number, Verified Hostel badge ka matlab aur report system samjhaya gaya hai.
6. **Test Misal Chalao** — ek click mein Girl profile + Railway Campus Bahawalpur set hokar asal girls hostel ki list aa jati hai (Railway Road walay pehle).

## Kaise chalaye

`index.html` ko kisi bhi browser mein kholo (phone ya computer). Internet ki zaroorat nahi, koi library/CDN istemal nahi hua. Mobile-first design hai, app ki tarah chalta hai.

## Demo ki hadd (saaf baat)

- Hostel ke naam, patay aur phone asal hain (Google/places se), lekin **malik se tasdeeq baqi hai** — number band ya badla hua ho sakta hai, call karke confirm kar lo.
- Tasveer ki jagah rang-daar CSS placeholder hai, asal photo nahi — asal tasveer malik dega.
- Login, ID verification aur report system abhi sirf samjhaya gaya hai, asal mein kaam nahi karta. Rating ke usool demo buttonon se test hote hain.
- Filter (kiraya/khana/AC/security) asal hostelon par nahi lagega kyun ke ye maloomat abhi confirm nahi — filter lagane par asal hostel nazar nahi aayenge, app ye wajah bata deti hai.

## Asal version mein kya hoga

- Har hostel ke malik se phone par tasdeeq: kiraya, facilities, security, seats — phir Verified badge dena. Jamshaid Hostel aur Zahoor Palace Hostel ka girls/boys confirm karke list mein dalna.
- Asal tasveerein hostel malik ki ijazat se.
- Student login aur university ID / admission slip se verification — asal number sirf verified student ko, student ka number hostel walon se chhupa rahega.
- Hostel malik ka panel: apni listing, kamray khaali/bharay, kiraya update karna.
- Report system asal mein: report par listing rokna aur jaanch karna.
- Map par hostel ki asal jagah aur asal distance, reviews sirf verified rehne walon ke.

## Paisay kaise aayenge

- Hostel malik se **listing fee** (mahina ya saal ki) — student ke liye app muft.
- **Featured listing**: jo hostel upar nazar aana chahe, wo zyada fee de.
- Verified badge ki jaanch ki fee.
- Aage chal kar dusre shehron (Multan, Lahore, Rahim Yar Khan) mein yehi model.

## Hostel Malik aur Rating (baad mein add hua)

- **Hostel Malik screen:** malik apna hostel add karta hai — naam, girls/boys, ilaqa, kiraya, advance, khaali kamray/seats, facilities, security checklist, khane ka menu/timing, gate timing, rules, warden ka naam, sample contact aur tasveer ka rang. Listing foran students ki list mein aa jati hai, aur malik "Meri Listing" se apni listing dekh aur badal sakta hai. "Malik Test Misal Chalao" ek click mein sample listing bana deta hai.
- **Verified Hostel badge:** asal version mein pehle jaanch (pata, malik ki pehchan, security) hogi, phir badge milega. Demo ki nayi listing par "Ghair-tasdeeq-shuda" likha aata hai.
- **Rating aur comments:** har hostel par 5-star rating, kul ratings ki tadaad, comments par "Verified Resident"/"Visitor" nishan, tareekh aur report button.
- **Fake comment ki rok (demo mein):** ek student ek hostel par ek hi rating aur ek hi comment de sakta hai; gaali/spam walay alfaaz wala comment wajah ke saath ruk jata hai; dohraaye gaye comment par "Shak hai" ka nishan lagta hai. Asal version mein sirf verified stay wala student rating dega, malik apne hostel ko khud rating nahi de sakega, aur report par comment jaanch tak chhup jayega.
- **Google par rating do** button Google ka page kholega jahan student khud rating dega — app se rating khud-ba-khud Google par nahi jaati.

## Rating usool, malik ka bharosa, gallery (baad mein add hua)

- Rating/comment sirf wohi de sakega jis ki asal (authentic) Gmail app mein registered aur verified ho.
- Naya user aate hi bad rating nahi de sakega: rating tab khulegi jab student ne hostel select karke le liya ho aur malik/warden ne tasdeeq kar di ho (naya usool, tafseel aakhri hisse mein).
- Purane, ache aur active user ki rating ka wazan zyada; naye user ki rating pehle jaanch mein jayegi, foran gin-ti mein nahi aayegi. Demo mein Gmail verify, "Hostel le liya — confirm karo" aur purana/naya user ke demo button hain, aur shart poori na ho to wajah likhi aati hai.
- **Rating ke Usool** Hifazat screen par Roman Urdu mein samjhaye gaye hain.
- Malik har comment ka jawab de sakta hai (jawab comment ke neeche dikhta hai), rating par aitraaz/dispute ka button hai, listing baghair wajah nahi hatayi jayegi, aur pehli listing bilkul free hogi taake malik khud hostel, tasveerein aur tafseel dalen.
- Har hostel ki **gallery** (4 tasveer placeholder) detail screen mein app ke andar hi buttons se dekhi jati hai.
- **Qareebi Khana — jald aa raha hai** ka hissa rakha hai; abhi sirf hostel par kaam hai.

## UI/UX redesign aur 3D (29 Dec 2026)

Market research (hostelcloud.app aur staezy.pk ke Bahawalpur pages dekhe): bare tasveer walay card, Girls/Boys badge, ilaqa aur rating ek nazar mein, facilities ke chhote nishan, aur seedha contact — ye pattern student ke liye sab se tez hai. Sirf ye aam pattern seekha gaya; kisi ka design, naam, rang ya content copy nahi kiya. Apna design rakha: gehra teal/sabz + garam sunehra palette, Roman Urdu, aur bharose par zor (tasdeeq baqi badge, rating usool, hifazat screen) jo competitors par is saaf shakal mein nahi hai.

- **3D imarat (Home):** CSS 3D transforms se bani hostel building, khud ahista ghumti hai aur ungli/mouse drag se bhi ghumti hai.
- **3D card:** har hostel card par chhota 3D kamra (deewar, bistar, khirki), hostel ke pehle harf wala badge, aur card par ungli/mouse ghumane se tilt/depth. Call/WhatsApp button card par hi.
- **3D kamra preview (detail):** gallery mein drag se ghumne wala 3D kamra (bistar, khirki, desk, lamp), saaf likha hai ye namuna manzar hai, asal tasveer malik dega. Call/WhatsApp button detail mein apni jagah par hain, chipke hue nahi (30 Dec 2026 se).
- **App jaisa frame:** neeche floating bottom navigation (Home, Hostel, Malik, Hifazat) 3D ubhray active button ke saath, search box (naam/ilaqa), filter chips, dark mode button, halki animation, sab offline aur baghair CDN ke.
- Data aur usool wohi hain: 20 asal hostel, "Google par mojood — malik se tasdeeq baqi", kiraya/facilities/security par "Malik se confirm karo", rating Gmail + number verify aur hostel confirm ke baghair nahi khulti.

## List view, ilaqa search, facility filter aur Transport (29 Dec 2026)

- **Card / List view:** hostel screen par "▦ Card" aur "☰ List" button hain. List view mein ek line mein hostel ka naam, ilaqa, rating aur Call button nazar aata hai; upar "12 hostel mile" jaisi gin-ti bhi dikhti hai. Dono view mein hostel dabane se detail khulti hai.
- **Naam aur ilaqa search:** naam likhne se wohi hostel aata hai (maslan "Welcome"). Ilaqa likhne se us ilaqay ke hostel pehle aur qareebi ilaqay walay us ke baad aate hain — Satellite Town, Faisal Colony, Railway Road/Campus, Model Town, Cantt, Gulberg Colony, Goheer Town, University Chowk, One Unit Chowk, Muhammadia Colony, Darbar Road, Bus Stand, Wapda Ground. Mashhoor mukhtalif spelling bhi chalte hain (maslan "satelite town", "gohir town", "railway rd", "cantonment"). Ilaqay ki pehchan hostel ke naam/area/patay se hoti hai; qareebi wali tartib sirf list ki tartib ke liye hai, asal distance map walay version mein aayegi.
- **Facility select filter:** AC, Apna Mess (khana), Transport, WiFi, Generator/UPS, Attached Bath, High Security aur kiraya ki hadd ke chip hain. Jo cheezein select karo, sirf wohi hostel aayenge jin mein wo sab hon. "🧹 Saaf karo" button filter aur search dono saaf kar deta hai.
- **Sachai:** asal 20 hostelon ki facilities abhi malik se tasdeeq baqi hain, is liye facility filter lagane par list khaali hogi aur app wajah saaf batati hai (select ki gayi cheezein bhi likh kar) aur filter saaf karne ka button deti hai. Malik ki apni lagayi listing par filter asal mein kaam karta hai.
- **Transport:** hostel detail mein "🚌 Transport (university/college aanay janay)" ki line hai — asal hostel par "Malik se confirm karo", malik ki listing par hai/nahi, kis university/college tak aur timing. Malik panel mein Transport ka chip aur route/timing ke khaanay hain taake malik khud bhare. "Malik Test Misal" wali sample listing mein AC + Apna Mess + Transport hai, is liye teeno filter lagane par wo akeli nazar aati hai.
- **QC (29 Dec 2026):** asal Chromium is dafa nahi chal saka (browser download ki approval time par nahi mili aur system Chromium policy ki wajah se start nahi hota), is liye QC Node DOM harness mein asal button-handler clicks se hua: Test Misal 12 girls card, List view 12 linein pehli Al Ghazi (Call tel:+923017707553), naam search "Welcome" 1 card, ilaqa search "satelite town" pehla Bint ul Nisa phir Premium (qareebi), AC+Mess+Transport filter asal par khaali wajah ke saath, saaf karne par 12 wapas, malik listing ke baad 13 aur teeno filter par sirf Sample Al-Noor, detail mein transport route/timing, asal hostel detail mein "Malik se confirm karo", console errors 0 — PASS. Screenshots (08-list-view, 09-area-search, 10-filter-empty, 11-filter-match) rendered snapshots hain, asal phone/Chromium par visual check baqi hai.

## HostelNest naam, English/Urdu, 3D sway, WhatsApp OTP aur dusra batch (29 Dec 2026)

- App ka naam **HostelNest** hai, tagline **"Find Your Student Hostel"**. Bahawalpur sheher ke tor par rehta hai.
- **Main zuban English hai** — app English mein khulti hai (Home, Hostels, Owner, Safety). Upar **"اردو / English"** button se poora interface Urdu script + right-to-left ho jata hai; chuni hui zuban localStorage mein yaad rehti hai. Hostel ke asal naam aur number dono zubanon mein wohi rehte hain.
- **3D hostel ab palat-ta nahi:** pehle poora ghumta tha aur ulta ho jata tha. Ab sirf saamne ki taraf halka jhoolta hai (rotateY takreeban -24° se +24°, rotateX halka sa), drag karne par bhi hadd rotateY -25°..+25° aur rotateX -18°..-4° hai — ulta kabhi nahi hota. Baqi design waisa hi hai; home hero mein **Find a Hostel** aur **List Your Hostel** ke tez button add hain.
- **WhatsApp OTP verification (demo):** profile mein "Verify your number" — WhatsApp number likho, "Send code on WhatsApp" dabao, 6 hindsay ka code dalo, sahi ho to **WhatsApp Verified** badge. Neeche dusri priority: "No WhatsApp? Get the code by SMS". Demo mein asal WhatsApp/SMS nahi jata — screen par saaf likha hai aur test code wahi dikhaya jata hai. Usool: code 5 minute, 3 ghalat koshish par ruk jata hai, dobara bhejne ke liye 60 second, ek number ek account, number dusre studenton ko nazar nahi aayega, sirf verified student ko hostel ka asal number milega, rating ke liye Gmail + number dono verified.
- **Dusra batch — kul 37 asal hostel (24 girls, 13 boys):** `data/places-batch2.json` se 17 aur hostel add hue (12 girls: Almadina, Khadija Hall, Iram, Rabia Hall, Zainab Hall, D. Zee, University Girls, City Girls, Luxury Girls do alag jagah Rafi Qamar Road aur Noor ul Haq Colony, Ideal Girls, Executive Girls; 5 boys: Hero Boys, Unique Hostels for Boys, Hanif Boys Branch 3, Umar Hall, Uni Hostel). Sirf naam/ilaqa/phone liye gaye; kiraya/facilities/security "Confirm with owner", badge "Listed on Google — owner verification pending", rating khaali, tasveer placeholder.
- **Dohraaye gaye number — malik se confirm karne walay hain:** Rabia Hall ka number data mein Al Hijab Girls Hostel jaisa hai, aur Unique Hostels for Boys ka number Bilal Manzil Boys Hostel jaisa hai. Data jaisa tha waisa rakha hai; ye number malik se confirm karne walay hain. Umar Hall aur Almadina Girls Hostel ka number data mein nahi tha, wahan "Number mojood nahi — malik se confirm karo" likha hai.
- Home ke stats asal gin-ti dikhate hain: 37 hostel, 24 + 13 girls/boys.

## Girls/Boys testing switch (29 Dec 2026)

- Hostel list ke upar saaf **"👧 Girls Hostels (24) | 👦 Boys Hostels (13)"** switch hai. Ek dabane se dusra hissa foran aa jata hai, profile dobara banaye baghair. Jo select ho wo ubhra hua (teal, utha hua saaya) dikhta hai, aur gin-ti dono ki asal hai (malik ki nayi listing lagne par gin-ti khud update ho jati hai).
- Switch ke neeche note likha hai: *"Testing switch: in the real version, a girl profile will only see girls hostels and a boy profile will only see boys hostels. This switch is only for testing."* Urdu option mein yehi note aur switch ke naam Urdu script mein aate hain.
- Profile mein bhi boy/girl badalna asaan hai: badalte hi list aur switch dono foran badal jate hain (switch profile ke saath sync rehta hai).
- Search aur facility filter switch ke saath kaam karte hain — maslan boys hisse mein "Ajwa" search par 1 hostel, AC filter par khaali list wajah ke saath, saaf karne par 13 wapas.
- **QC (29 Dec 2026):** asal Chromium, mobile 390×844, asal clicks — Test Misal se girls list 24 card (switch par Girls ubhra, gin-ti 24/13), Boys switch dabane par 13 boys card aur profile bhi Boy select, boys mein "Ajwa" search 1, saaf karne par 13, AC filter 0, wapas Girls switch par 24, profile mein Boy badalne par list 13, Urdu mein note/labels Urdu script + RTL, wapas English theek, console errors 0 — **PASS**. Screenshots: `test-screenshots/19-gender-switch-boys.png`, `20-gender-switch-girls.png`; tafseel `qc-results.json` ke `genderSwitch` hisse mein hai.

## Teesra batch — kul 44 asal hostel (28 girls, 16 boys) (29 Dec 2026)

- **Teesra batch ChatGPT ki list aur dusre zariyon se aaya, phir Google par cross-check hua:** naam ChatGPT ki list/dusre zariyon se mile, aur har hostel ka naam, pata aur phone Google/places (`data/places-batch3.json`) se confirm karke hi add kiya gaya. Jo Google par confirm na ho, wo add nahi hota.
- 7 naye hostel add hue — **girls (4):** Eman Girls Hostel (Shadab Colony), Divine Group of Girls Hostel (Riaz Colony), The Girls Dorm (Muslim Town), The Palace Girls Hostel (Riaz Colony/Faisal Colony, Wapda Ground ke qareeb); **boys (3):** Hamza Boys Hostel (Satellite Town), Awan Boys Hostel (Goheer Town), Sultan Boys Hostel (Multan Road, Islampura).
- Usool wohi hai: sirf naam/ilaqa/phone, kiraya/facilities/security "Confirm with owner", badge "Listed on Google — owner verification pending", rating khaali ("No ratings yet"), tasveer placeholder. Kuch ghada nahi gaya.
- Home ke stats aur Girls/Boys switch ki gin-ti asal hai: **44 hostel, 28 + 16 girls/boys**.

## Tasveerein, naya rating usool, chhupa number, PWA aur asaan registration (29 Dec 2026)

- **Tasveerein app ke andar:** har hostel ki detail mein bara saaf gallery hissa hai ("📷 Tasveerein — [hostel ka naam]"), 3D kamra namuna manzar, neeche Kamra/Study Room/Bistar/Khirki ke button aur Pehli/Agli. Saaf note hai ke asal tasveerein malik dega to yahin isi gallery mein lagen gi, student ko bahar jaane ki zaroorat nahi. **Google par tasveerein wala button nahi lagaya** — Ahsan ka faisla hai ke student Google par gaya to wahan se seedha contact kar lega aur app ka maqsad khatam ho jayega. Google ki tasveerein malik ki hain, copy bhi nahi ki jateen. Malik panel mein "📷 Hostel ki tasveerein yahan lagao" ki wazeh jagah hai (kamra, bistar, washroom, kitchen, bahar ka manzar); asal version mein yahan se photo upload hogi, demo mein rang chuna jata hai.
- **Naya rating usool (30 din wala usool khatam):** rating tab khulegi jab student ne wo hostel select karke le liya ho aur confirm ho jaye ke student ne hostel le liya hai, malik/warden ki tasdeeq ke saath. Demo mein "🏠 Hostel le liya — confirm karo (demo)" ka qadam hai; baghair confirm rating/comment wajah ke saath band rehta hai. Gmail + number (WhatsApp OTP) dono verify wala usool barqarar hai aur ab rating/comment par laagu bhi hota hai. Home stat mein "Confirm / Rating usool" hai. Usool ka text English aur Urdu dono mein update hai.
- **Number chhupa hai:** hostel ka phone number screen par kahin nahi dikhaya jata (na card par, na detail mein) — sirf Call aur WhatsApp button hain, taake rabta app ke zariye hi ho. WhatsApp par pehle se likha message jata hai: *"Assalamualaikum, main HostelNest app se aaya hoon. Mujhe aap ke hostel [naam] ke baare mein maloomat chahiyein."* Call button ke saath note hai ke call par malik ko batao ke HostelNest app se aaye ho. Malik panel mein note hai ke apni listing search karke dekho aur jo cheez purani/ghalat ho yahin update karo.
- **App, website nahi:** app ke andar jahan "website" likha tha wahan "app" kar diya hai, WhatsApp message aur malik note samait.
- **Install honay wali app (PWA) + Google par bhi mile:** `manifest.json` (naam HostelNest, display standalone, theme teal), app icon `icon-192.png` aur `icon-512.png` (teal pas-e-manzar, sunehri chhat, safed hostel imarat), `sw.js` service worker (page pehle internet se fresh, internet na ho to saved copy), aur profile screen par **"📲 App install karo"** button — jahan browser install ki ijazat de wahan seedha install khulta hai, warna Chrome menu se "Install app / Add to Home screen" ki hidayat aati hai. Link aur Google wali pehchan (title, meta description, structured data, sitemap) barqarar hai, taake Google par search karne se bhi yehi app mile.
- **Registration bilkul asaan:** ek hi screen par naam, boy/girl aur location chuno, ek button ("Qareebi Hostel Dikhao") dabao aur hostel ki list aa jati hai — kul 4 qadam, koi lamba form nahi (university/college wala khaana hata diya). WhatsApp number verification alag qadam hai, button ke neeche, aur registration ko nahi rokta; rating ke liye number verify zaroori hoga.
- **QC (29 Dec 2026):** asal Chromium, mobile 390×844, asal clicks, local HTTP server par — registration 4 qadam mein list (28 girls card, OTP baghair), phir OTP verify badge, detail gallery heading, Google button mojood nahi, list/detail dono mein number nazar nahi aaya, WhatsApp link mein pehle se likha message sahi (hostel naam samait), call note mein "HostelNest app", gallery button par 3/4, Gmail verify ke baad baghair confirm rating wajah ke saath band, confirm ke baad rating lag gayi (5.0/5, kul 1), malik note aur tasveer wali jagah mojood, manifest link/theme/icon 192+512 (HTTP 200), install button nazar aaya, service worker register ho gaya, Urdu mein naya usool aur 30 din wali baat nahi, console errors 0 — **PASS**. Screenshots: `test-screenshots/26-gallery-detail.png`, `27-rating-confirm.png`, `28-owner-photo.png`, `29-install-register.png`.
- **Push mein ye files jayen gi:** `index.html`, `README.md`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` (robots.txt aur sitemap.xml pehle se live hain). Icon PNG binary files hain — push ke tareeqay mein in ka khayal rakhna hoga.

## Directions / Rasta (29 Dec 2026)

- Har hostel ki detail par **"🧭 Directions / Rasta Dekho"** hissa hai: student jahan khada hai wahan se hostel tak ka rasta app ke andar hi Google map mein dikhta hai, bahar jaane ki zaroorat nahi.
- **"📍 Directions from my location"** dabane par browser location ki permission maangta hai; mil jaye to usi jagah se rasta banta hai. Permission na mile to student apni jagah/ilaqa khud likh sakta hai (maslan Railway Campus, Satellite Town, One Unit Chowk) aur wahan se rasta banta hai.
- Teen mode hain: **🚶 Walking (Paidal)**, **🏍️ Bike** (Google cycle/motorcycle wala rasta jahan available ho) aur **🚗 Car (Gaari)**. Mode badalne se map ka rasta badal jata hai.
- Map Google Maps embed hai, API key nahi chahiye. Hostel ke exact coordinates hamare paas nahi, is liye jhooti pin nahi lagayi gayi — hostel ka **naam + pata/ilaqa + Bahawalpur** query istemal hoti hai, pin hostel ke qareeb hoga, exact darwaza malik se confirm karo (ye baat app mein saaf likhi hai).
- Labels English (default) aur Urdu toggle dono mein hain. Number chhupana, gallery, rating usool aur WhatsApp message barqarar hain.
- QC (29 Dec 2026): asal Chromium, mobile 390×844, asal clicks — Test Misal se 28 girls card, pehle hostel (Al Ghazi Girls Hostel) ki detail par Directions hissa, manual start "Railway Campus" se map src sahi (saddr/daddr/dirflg=d), Walking par dirflg=w, Bike par dirflg=b, geolocation (test location) se saddr coordinates, khaali manual par wajah wala message, Urdu toggle par heading/mode Urdu script + RTL, WhatsApp link aur number chhupa hona barqarar, console/page errors 0. Map ki asal tasveer is test mahol mein load nahi ho saki (sandbox browser ko bahar ka internet nahi milta), lekin embed URL curl se check hua: teeno mode par HTTP 200 aur sahi travel mode (walking/bicycling/driving). Asal phone par live link se map load hona Ahsan ke phone test mein confirm hoga.


## Chautha batch — kul 47 asal hostel (29 girls, 18 boys) (29 Dec 2026)

- Hourly check mein 3 naye hostel naam/ilaqa/phone cross-check karke add hue (`data/places-batch4.json`): Student Safe Zone Girls Hostel (Muslim Town), Khan Executive Boys Hostel (Band Road), Rehmat Boys Hostel (Goheer Town / Darbar Road). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Atta Elahi Girls, Imperial Girls aur Munawar Boys ke naam mile lekin phone confirm na hua, is liye add nahi kiye.

## Paanchwa batch — kul 50 asal hostel (30 girls, 20 boys) (29 Dec 2026)

- Hourly check mein 3 naye hostel naam/ilaqa/phone cross-check karke add hue (`data/places-batch5.json`): Student Safe Zone Bahawalpur Boys Hostel (Gulberg Colony), Amber Boys Hostel (Fareed Gate), Almuhafiz Girls Hostel (DC Chowk). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Ravish Boys (ilaqa mukhtalif sources mein alag), Munawar Boys aur Imperial Girls (phone confirm nahi), VIP Boys (sirf ek directory), Elite Hostel (shayad band) — add nahi kiye.
- QC: gin-ti 50 (30 girls, 20 boys), naye naam search mein mile, JS syntax theek.

## Chhata batch — kul 55 asal hostel (33 girls, 22 boys) (29 Dec 2026)

- Hourly check mein 5 naye hostel naam/ilaqa/phone cross-check karke add hue (`data/places-batch6.json`): Rehman Girls Hostel (University Chowk), Jada e Rehman Girls Hostel Bahawalpur (Noor Ul Haq Colony), Girls Hostel QAMC (Cantt), Star Boys Hostel 2 (Gulshan Colony), Star 1 Boys Hostel (Bahawalpur). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Shahida Girls aur Al Noor Girls (shayad band), Elite Boys, Atta Elahi Girls aur Imperial Girls (phone/ilaqa confirm nahi), VIP Boys (sirf ek directory) — add nahi kiye.

## Saatwa batch — kul 57 asal hostel (33 girls, 24 boys) (29 Dec 2026)

- Hourly check mein 2 naye hostel naam/ilaqa/phone cross-check karke add hue (`data/places-batch7.json`): City Executive Hostel (Saddar Pulli, boys), Sohail Boys Hostel (Goheer Town). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Ravish Boys (ilaqa sources mein mukhtalif), Munawar Boys, Imperial Girls aur Woman Hostel (phone confirm nahi), Elite Hostel/EXECUTIVE Boys/Al Noor Girls (shayad band), VIP Boys (sirf ek directory) — add nahi kiye.
- QC: gin-ti 57 (33 girls, 24 boys), naye naam search mein mile, JS syntax theek.

## Aathwa batch — kul 58 asal hostel (33 girls, 25 boys) (29 Dec 2026)

- Hourly check mein 1 naya hostel naam/ilaqa/phone places par cross-check karke add hua (`data/places-batch8.json`): Ravish Boys Hostel (52-C Commercial, boys). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Baqi ummeedwar add nahi hue: phone confirm nahi (Atta Elahi, Munawar, Abbas Manzil), band/shayad band (Executive Boys, Elite), ya dusre sheher ke nikle (Imperial, 110 Girls, Hamdard, Chohan).
- QC: gin-ti 58 (33 girls, 25 boys), naya naam data mein mojood, JS syntax theek.

## Nawa batch — kul 59 asal hostel (33 girls, 26 boys) (29 Dec 2026)

- Hourly check mein 1 naya hostel naam/ilaqa/phone cross-check karke add hua (`data/places-batch9.json`): Rashid Minhas Boys Hostel GCT BWP (Satellite Town). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Baqi ummeedwar add nahi hue: Munawar Boys, Abbas Manzil, Shan Boys, Bahawal Boys (phone confirm nahi), Al Noor Girls aur Elite (shayad band), VIP Boys (sirf ek directory), khan hostal (Khan Executive wala hi number — dohra).
- QC: gin-ti 59 (33 girls, 26 boys), naya naam data mein mojood, JS syntax theek.

## Daswa batch — kul 62 asal hostel (33 girls, 29 boys) (29 Dec 2026)

- Hourly check mein 3 naye hostel naam/ilaqa/phone places par cross-check karke add hue (`data/places-batch10.json`): Hanif Boys Hostel (Goheer Town), Hasilpur Boys Hostel (Commercial Area), Passban Boys Hostel (Hasilpur Road). Kiraya/facilities/security malik se confirm, rating khaali, tasveer placeholder.
- Baqi ummeedwar add nahi hue: Atta Elahi Girls, Imperial Girls, Munawar Boys, Galaxy Boys, Elite Boys (phone confirm nahi), Shahida Girls aur Al Noor Girls (shayad band), VIP Boys (ilaqa/phone mukhtalif sources mein alag).
- QC: gin-ti 62 (33 girls, 29 boys), naye naam data mein mojood, JS syntax theek.

## Gyarahwa batch — kul 65 asal hostel (34 girls, 31 boys) (29 Dec 2026)

- Naye 3 hostel places/web cross-check ke baad add hue: Boys Hostel... Goheer Town (Goheer Town, boys), Fatima Al Zahra Hall (Islamia University Baghdad-ul-Jadeed Campus, girls — IUB ki official girls hostels list se bhi confirm), Mazhar Hostel (Satellite Town, boys).
- Sirf naam/ilaqa/phone dala gaya; kiraya, facilities, security "Malik se confirm karo", rating khaali, tasveer placeholder.
- Jo naam phone/gender wazeh na hone ya band hone ki wajah se nahi liye gaye: Bahawal Boys Hostel (phone nahi), Al Noor Girls Hostel (shayad band), EXECUTIVE boys hostel (shayad band), Saima/Shagufta girls hostel (phone nahi), Galaxy Boys Hostel (phone confirm nahi), VIP Boys Hostel (sirf directory, places par confirm nahi).
- QC: gin-ti 65 (34 girls, 31 boys), naye naam data mein mojood, JS syntax theek.

## Home list, browse-first, tutorial aur raftaar (29 Dec 2026 raat)

- **Home page par saare hostelon ki numbered list:** pehla, dusra, teesra… number ke saath har hostel ka naam aur location/ilaqa. Girls (34) / Boys (31) switch se list badalti hai, kisi row par click karne se us hostel ki detail khulti hai.
- **Register pehle majboor nahi:** user pehle app, list, detail aur rasta baghair register dekh sakta hai. "Register / Login" button home par saaf dikhta hai. Call/WhatsApp ke liye register (naam, boy/girl, location) maanga jata hai wajah ke saath; rating ke liye pehle walay usool (Gmail + number verify + hostel confirm) barqarar hain.
- **Tutorial:** pehli dafa aane walay ko teer (⬆️) ke saath 5 qadam — list dekho, hostel chuno, rasta dekho, register karo, malik se rabta karo. "Agla" aur "Band karo" button hain, band/khatam karne par dobara nahi aata (localStorage mein yaad rehta hai), aur home par "Tutorial dobara dekho" ka button hai.
- **Raftaar:** susti ki sab se bari wajah tarjumay wala nizam tha — har text par poori fehrist dobara banti aur sort hoti thi; ab cache hai. Is ke ilawa: default view halki List hai (bhaari 3D card sirf Card view mein), card/list animation aur tilt hata diye, 3D imarat ki musalsal animation band (ungli se ghumti hai), backdrop-blur hataya, search mein chhota waqfa (debounce), ilaqa pehchan cache, aur lambi list par content-visibility taake phone sirf nazar aane walay hisse banaye.
- English main + Urdu toggle dono mein naye labels/tutorial.
- QC (asal Chromium, mobile 390×844, asal tap): tutorial pehli dafa aaya, 5 qadam ke baad band, reload par dobara nahi aaya; home list girls 34 / boys 31, number + naam + location; row click se detail baghair register; Call baghair register ruka wajah ke saath aur register hisse par le gaya, naam likhne ke baad Call/WhatsApp link theek; switch/list jawab taqreeban 130ms ke andar; Urdu RTL + Urdu tutorial theek; console errors 0. Screenshots: `test-screenshots/32-tutorial.png`, `33-home-list.png`, `34-home-urdu.png`.

## Barahwa batch — kul 68 asal hostel (36 girls, 32 boys) (29 Dec 2026 raat)

- Goheer Town/Saddar Pulli ki deep search se 3 naye hostel add hue: Imperial Girls Hostel (House No. 8-A, Goheer Town Street No. 1, Near Point Place, girls), Decent Girls Hostel (Bahawalpur, girls), Hometown Boys Hostel BWP (Near Abu Bakar Hall, IUB Old Campus, Bahawal Chowk, boys). Pehle check kiya gaya ke ye teeno pehle se app mein nahi thay.
- Sirf naam/ilaqa/phone dala gaya; kiraya, facilities, security "Confirm with owner / Malik se confirm karo", badge "Listed on Google — owner verification pending", rating khaali, tasveer placeholder.
- Gin-ti har jagah update: kul 68, girls 36, boys 32 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma).
- QC: data mein teeno naam search se mile, gin-ti 68 (36 girls, 32 boys), id unique, JS syntax theek; asal headless Chromium (390×844) mein page khula, nayi gin-ti aur naam nazar aaye, koi JS error nahi. Screenshot: `test-screenshots/39-batch-imperial-home.png`.

## Terahwa batch — kul 72 asal hostel (39 girls, 33 boys) (29 Dec 2026 raat)

- Facebook/Instagram ads se 4 naye hostel add hue: Sir Sadiq Girls Hostel (Near National Bank, University Chowk, girls), Apna Girls Hostel (Near University Chowk, girls), Marhaba Boys Hostel (Bankers Colony, Near Faisal Colony, Jail Road, boys), Roshan Luxury Girls Hostel (Riaz Colony Street No. 1, girls). Pehle check kiya gaya ke ye chaaron pehle se app mein nahi thay (duplicate nahi).
- Source ad hai, is liye in chaaron ka badge alag hai: "Maloomat Facebook/Instagram ad se li — malik se tasdeeq baqi" (English: "Details taken from a Facebook/Instagram ad — owner verification pending", Urdu tarjuma bhi hai). Data mein `"source": "ad"` likha hai.
- Sirf naam/ilaqa/phone dala gaya; kiraya, facilities, security "Confirm with owner / Malik se confirm karo", rating khaali, tasveer placeholder.
- Gin-ti har jagah update: kul 72, girls 39, boys 33 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma). Upar walay note mein source Google/places ke saath Facebook/Instagram ads bhi likh diya hai.
- QC: gin-ti 72 (39 girls, 33 boys), id 69–72 unique, chaaron naam data mein ek ek dafa, JS syntax theek; asal headless Chromium (390×844, maqami HTTP) mein page khula, nayi gin-ti aur naam nazar aaye, console errors 0 (sirf PWA install banner ki info line). Screenshot: `test-screenshots/40-batch-ad-hostels-home.png`.

## Chaudahwa batch — kul 73 asal hostel (40 girls, 33 boys) (30 Dec 2026)

- Facebook ad se 1 naya hostel add hua: Zainab Girls Hostel (Street No. 6, Model Town A, girls). Duplicate check pehle kiya gaya — Zainab Hall alag hostel hai, ye naam/number pehle se app mein nahi tha.
- Source ad hai, badge: "Maloomat Facebook/Instagram ad se li — malik se tasdeeq baqi", data mein `"source": "ad"`.
- Sirf naam/ilaqa/phone dala gaya; kiraya, facilities, security "Confirm with owner / Malik se confirm karo", rating khaali, tasveer placeholder.
- Model Town aur Railway Campus/Railway Road search mein ye hostel milta hai (dono ilaqay qareebi fehrist mein jod diye gaye hain).
- Gin-ti har jagah update: kul 73, girls 40, boys 33 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma).
- QC: gin-ti 73 (40 girls, 33 boys), id 73 unique, naam data mein ek dafa, JS syntax theek; asal headless Chromium (390×844) mein page khula, "73 asal Bahawalpur hostel" aur Zainab Girls Hostel render hue, koi JS console error nahi. Screenshot: `test-screenshots/41-batch-zainab-home.png`.

## Pandrahwa batch — kul 74 asal hostel (41 girls, 33 boys) (30 Dec 2026)

- Facebook ad se 1 naya hostel add hua: Shaheen Girls Hostel (Near Women University, Riaz Colony, girls). Duplicate check pehle kiya gaya — ye naam/number pehle se app mein nahi tha.
- Source ad hai, badge: "Maloomat Facebook/Instagram ad se li — malik se tasdeeq baqi", data mein `"source": "ad"`.
- Sirf naam/ilaqa/phone dala gaya; kiraya, facilities, security "Confirm with owner / Malik se confirm karo", rating khaali, tasveer placeholder.
- Gin-ti har jagah update: kul 74, girls 41, boys 33 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma).
- QC: gin-ti 74 (41 girls, 33 boys), id 74 unique, naam data mein ek dafa, JS syntax theek; asal headless Chromium (390×844) mein page khula, "74 asal Bahawalpur hostel" aur Shaheen Girls Hostel render hue, koi JS console error nahi. Screenshot: `test-screenshots/42-batch-shaheen-home.png`.

## Personal theme — Girl / Boy ke hisaab se poori app (30 Dec 2026)

- **Girl select** karne par poori app ladkiyon ke liye bani lagti hai: naram gulabi/rose + sunehra theme — header, hero, buttons, cards/list, navigation, 3D imarat, sab usi rang mein. Alfaz bhi usi hisaab se: "Safe Girls Hostels, made for you", "Girls Hostels — List", aur safety/warden/gate timings wali baat sab se aage, saath ye note ke number kisi ko nazar nahi aayega.
- **Boy select** karne par gehra neela + teal theme — header, hero, buttons, cards/list, navigation sab usi rang mein. Alfaz: "Boys Hostels, made for you", "Boys Hostels — List", kiraya/mess/transport/fasla wali baat aage.
- Naam likha ho to salaam naam ke saath aata hai ("Assalamualaikum, Fatima 👋" / "السلام علیکم، Fatima 👋"), aur hero mein likha hai ke app usay zehen mein rakh kar banayi gayi hai.
- Girls/Boys switch (home aur list, dono) dabane se theme foran badal jata hai. Pasand aur naam localStorage (`hostelnest-gender`, `hostelnest-name`) mein yaad rehte hain — dobara khulne/reload par wahi theme aur naam aata hai.
- English + Urdu (RTL) dono mein personal alfaz badalte hain. Dark mode dono theme ke saath kaam karta hai (girl dark = gehra rose, boy dark = gehra neela), koi takrao nahi. Sirf CSS variables/classes badle hain, koi bhaari cheez nahi lagi, raftaar barqarar.
- QC (asal Chromium, mobile 390×844, asal click): girl theme + 41 rows, boy switch par boy theme + 33 rows, naam ke saath salaam, reload par boy theme + naam yaad, dark boy/girl theek, Urdu RTL girl alfaz theek, console errors 0. Screenshots: `test-screenshots/43-girl-theme.png`, `44-boy-theme.png`, `45-boy-dark.png`, `46-girl-urdu.png`.

## Logo / favicon (30 Dec 2026)

- Pyara sa logo banaya: teal gol-konon walay dabbe mein sunehri ghonsla-numa chhat, safed hostel imarat, sunehri khirkiyan aur teal mehraab-dar darwaza. Chhoti size (Chrome tab) mein bhi saaf dikhta hai.
- `icon.svg` behtar kiya gaya; `index.html` mein favicon links lage hain: pehle `icon.svg`, phir `icon-192.png` / `icon-512.png` fallback, aur `apple-touch-icon`. Tab ka naam: "HostelNest — Girls & Boys Student Hostels in Bahawalpur".
- App ke header mein bhi wahi logo "HostelNest" naam ke saath dikhta hai (40px, gol konay).
- Phone home screen ke liye `manifest.json` icons: `icon.svg` (any), `icon-192.png` (192x192), `icon-512.png` (512x512, any maskable). Dono PNG naye logo se dobara banaye gaye hain.
- QC: asal Chromium (mobile 390x844) mein header logo + naam screenshot, title aur favicon link check, console errors 0. Screenshots: `test-screenshots/47-logo-header.png`, `48-logo-icon.png`.
- Note: `icon-192.png` / `icon-512.png` binary files hain; text-only snapshot push se nahi jayengi. `icon.svg` + `manifest.json` + `index.html` push honay se tab/header/home-screen logo chalega; PNG fallback ke liye alag tareeqa chahiye hoga.

## Splash logo animation (30 Dec 2026)

- App/web khulte hi beech mein HostelNest logo aur naam halki animation ke saath aata hai: logo ubharta hai, sunehri chhat upar se banti hai, imarat aur naam aate hain, neeche chhoti sunehri loading patti chalti hai. Kul taqreeban 1 second (950ms par fade shuru), phir app khul jati hai. Screen dabane se foran band ho jata hai.
- Pehli dafa aane walay ko asal overall theme dikhta hai: greenish/teal pas-e-manzar aur sunehra logo/naam. Girl/boy theme tab badalta hai jab user select kare; agar pasand pehle se yaad hai (`hostelnest-gender`) to splash usi theme mein khulta hai (girl = gulabi, boy = neela).
- Sirf CSS animation aur chhota inline script hai, koi bhaari cheez nahi, raftaar par asar nahi. Laptop aur mobile dono par beech mein theek dikhta hai. Reduced-motion walay user ke liye animation taqreeban band ho jati hai.
- QC: asal headless Chromium, mobile 390x844 aur desktop 1280x800, animation ke darmiyan screenshots, splash 1 second ke andar gayab (dump-dom mein 1.6s par splash maujood nahi), console errors 0. Screenshots: `test-screenshots/49-splash-teal-mobile.png`, `50-splash-teal-desktop.png`.

## Neutral greenish start — theme sirf select karne par (30 Dec 2026)

- Masla ye tha ke app khulte hi girl wala pink theme aa jata tha, kyun ke default gender "girl" tha aur init par wohi pasand localStorage mein save bhi ho jati thi.
- Ab naye user ko pehle **overall greenish/teal theme** dikhta hai — splash bhi aur app bhi. Koi Girls/Boys button pehle se select nahi hota, aur home list mein saare **74 hostel (41 girls + 33 boys)** Girls/Boys label ke saath dikhte hain, taake dono option saaf nazar aayein aur list kisi ek taraf majboor na kare.
- Theme tab badalta hai jab user khud select kare: **Girl = gulabi/rose theme + 41 girls hostel**, **Boy = neela theme + 33 boys hostel**. Sirf khud select ki hui pasand save hoti hai (`hostelnest-gender` ke saath `hostelnest-gender-selected=1`), aur dobara khulne/reload par wahi theme aur splash aata hai.
- Purani auto-save hui "girl" pasand (jis ke saath explicit-selection marker nahi) ab qabool nahi hoti aur saaf kar di jati hai, warna jin users ne kabhi select hi nahi kiya tha un ko pink theme aata rehta. Aise user ko ek dafa khud Girl/Boy select karna hoga, phir pasand yaad rahegi.
- English aur Urdu dono mein neutral alfaz hain ("Girls & Boys Hostels, one app" / "گرلز اور بوائز ہاسٹل، ایک ہی ایپ میں").
- QC (asal Chromium, mobile 390x844, saaf localStorage): splash aur home greenish/teal, koi theme class nahi, koi switch preselect nahi, home rows 74; Girl click par pink theme + 41 rows; Boy click par neela theme + 33 rows; reload par boy theme/splash yaad raha; legacy auto-saved girl neutral par wapas aayi aur saaf ho gayi; console/page errors 0. Screenshots: `test-screenshots/51-neutral-splash-greenish.png`, `52-neutral-greenish-home.png`, `53-girl-selected-pink.png`, `54-boy-selected-blue.png`. QC tafseel `test-screenshots/qc-results.json` ke `neutralThemeStart` hisse mein hai.

## Solahwa batch — kul 75 asal hostel (42 girls, 33 boys) (30 Dec 2026)

- 1 naya hostel add hua: **Ammarah Girls Hostel** (Bahawalpur, girls, id 75). Duplicate check pehle kiya gaya — ye naam/number pehle se app mein nahi tha.
- Rabta naam: **Uncle Rashid** (detail mein "Rabta: Uncle Rashid" dikhta hai). Number screen par nazar nahi aata, sirf Call/WhatsApp button hain.
- Exact location pin **29.391365, 71.654300** data mein `lat`/`lng` ke tor par save hai aur Directions mein yahi coordinates destination bante hain. Coordinates se ilaqa pakka confirm nahi hua, is liye area/address sirf **Bahawalpur** likha hai — koi ilaqa guess nahi kiya.
- Usool wohi: rent/facilities/security/seats/menu/rules "Malik se confirm karo", badge "Malik se tasdeeq baqi" (source `owner` — Google/ad wala badge nahi), rating khaali ("No ratings yet"), tasveer placeholder.
- Gin-ti har jagah update: kul 75, girls 42, boys 33 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma).
- QC: asal headless Chromium, mobile 390x844, asal click — search "Ammarah" par hostel mila, row click par detail khula (naam, Uncle Rashid, badge, confirm wali baatein, rating khaali, number screen par nahi, Call/WhatsApp href theek), manual Directions (Satellite Town) par map ka destination exact coordinates `29.391365,71.6543` bana; console/page errors 0. Screenshot: `test-screenshots/55-ammarah-detail.png`.

## Satrahwa batch — kul 77 asal hostel (44 girls, 33 boys) (30 Dec 2026)

- Google Maps screenshots se mile 2 naye hostel add hue, duplicate check pehle kiya gaya — dono naam/number pehle se app mein nahi thay. Welcome, Al Ghazi, Zainab, Imperial, Iram, Maryum, Decent aur QAMC pehle se thay, un ke duplicate nahi banaye. Huma Stay Safe possibly temporarily closed hai, add nahi kiya.
- **Noor Mehal Girls Hostel** (id 76, girls) — Noor Mahal Road, adjacent to Agile and Ladies Lounge, Bahawalpur — 0309 5155338.
- **Ruksana Girls Hostel** (id 77, girls) — Bahawalpur — 0300 6808081.
- Usool wohi: sirf naam/area/number; rent/facilities/security/seats/menu/rules "Malik se confirm karo"; badge "Google par mojood — malik se tasdeeq baqi"; rating khaali ("No ratings yet") — Google rating ko app ki rating nahi banaya; tasveer placeholder; number screen par nazar nahi aata, sirf Call/WhatsApp button hain.
- Gin-ti har jagah update: kul 77, girls 44, boys 33 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma).
- QC: asal headless Chromium, mobile 390×844, asal search + click — dono hostel search mein mile, detail khula (naam, Google badge, confirm wali baatein, rating khaali, number screen par nahi, Call/WhatsApp href theek), gin-ti 77 (44 girls, 33 boys) render hui; console/page errors 0. Screenshot: `test-screenshots/56-noor-mehal-detail.png`.

## Aresh Girls Hostel — malik se rabta, facilities confirm (30 Dec 2026)

- Malik ne WhatsApp par confirm kiya, is liye Aresh Girls Hostel (id 3) ki listing update hui: **biometric gate access**, **solar backup**, **female warden 24/7 support**, aur **2, 3 aur 4 seater kamray**. Area/address: Street No 1, Girls College Road, **Faisal Colony Sharqi**, Bahawalpur.
- Badge ab hai: **"Malik se rabta ho gaya — facilities confirm"** (data mein `ownerContacted: true`; list, card aur detail teeno par). Ye Verified badge nahi hai — jaanch wala Verified badge abhi kisi ko nahi mila.
- Rent/advance, khaali seats, photos aur baqi facilities abhi confirm nahi, is liye wo **"Malik se confirm karo"** hi rehte hain. Rating khaali hai, number screen par nazar nahi aata.
- Detail mein Instagram ka button **nahi** hai — Ahsan ke kehne par hata diya gaya hai (30 Dec 2026). Ahsan khud pictures/videos download karke dega, phir wo app ke andar lagengi; student ko bahar Instagram par nahi bhejna.
- QC (button hatane ke baad): asal headless Chromium, mobile 390×844, "Aresh" search karke row click par detail khola — detail mein Instagram ka na text hai na link; badge "Malik se rabta ho gaya — facilities confirm", Solar Backup / Biometric Gate Access / Female Warden chips, 2/3/4 seater kamray, rent "Confirm with owner", Call/WhatsApp button theek, number chhupa hua, rating khaali; console/page errors 0. Screenshot: `test-screenshots/59-aresh-no-instagram.png`.

## Aresh gallery — tasveeron ki jagah tayyar (30 Dec 2026)

- Instagram embed **nahi** lagaya gaya. User video se screenshot tasveerein (kamra, wardrobe, washroom) dega, wo gallery mein lagengi.
- Aresh Girls Hostel ki gallery mein 3 jagah tayyar hain: **Kamra, Wardrobe, Washroom** (data mein `photoSlots`). Screenshot aane par inhi jagahon par asal tasveerein lagengi; abhi 3D namuna manzar hi dikhta hai.
- QC: asal headless Chromium, mobile 390×844, Aresh detail khola — gallery 1/3 Kamra, buttons Kamra/Wardrobe/Washroom, Washroom par 3/3, koi iframe/embed nahi; console/page errors 0. Screenshot: `test-screenshots/60-aresh-photo-slots.png`.

## Aresh Girls Hostel asal tasveerein (30 Dec 2026)

- Aresh ki gallery mein 3 asal tasveerein lag gayi hain: kamra (3 bistar), wardrobe aur washroom — `photos/aresh-room.jpg`, `photos/aresh-wardrobe.jpg`, `photos/aresh-washroom.jpg`.
- Ye tasveerein hostel ki apni video ke frames se li gayi hain (malik se rabta ho chuka hai, facilities confirm hain).
- Gallery mein Kamra / Wardrobe / Washroom button dabane se tasveer badal jati hai. Baqi hostelon par namuna 3D manzar hi hai, asal tasveer malik dega.
- QC: asal Chromium mobile (390x844), teeno tasveerein load huin, console errors 0. Screenshots: `test-screenshots/61-aresh-gallery-room.png`, `61-aresh-gallery-wardrobe.png`, `61-aresh-gallery-washroom.png`.

## Aresh tasveerein base64 embed (30 Dec 2026)

- Aresh ki 3 tasveerein (kamra, wardrobe, washroom) ab `index.html` ke andar base64 data URI ke tor par embed hain, taake GitHub text push se hi live ho jayen — alag photo files push karne ki zaroorat nahi. Asal files `photos/` mein mehfooz hain.
- Gallery waisi hi chalti hai: Kamra / Wardrobe / Washroom button se tasveer badalti hai.
- QC: asal headless Chromium, mobile 390×844, Aresh detail khola — tasveer load hui (natural size 336×552), gallery heading aur tasveer screenshot mein saaf nazar aayi, console/page errors 0. Screenshot: `test-screenshots/63-aresh-gallery-base64.png`.

## Atharahwa batch — kul 79 asal hostel (44 girls, 35 boys) (30 Dec 2026)

- Facebook ad se mile 2 naye boys hostel add hue, duplicate check pehle kiya gaya — dono naam/number pehle se app mein nahi thay.
- **Khan Boys Hostel** (id 78, boys) — Opposite Maily Gali, Baghdad Uni Road, Bahawalpur (doosri branch Fareed Gate) — 0304 6382929.
- **Wagi Boys Hostel** (id 79, boys) — Near One Unit Chowk, Muslim Town, Bahawalpur — 0300 7387592.
- Usool wohi: sirf naam/area/number; rent/facilities/security/seats/menu/rules "Malik se confirm karo"; badge "Maloomat Facebook/Instagram ad se li — malik se tasdeeq baqi" (source `ad`); rating khaali ("No ratings yet"); tasveer placeholder; number screen par nazar nahi aata, sirf Call/WhatsApp button hain.
- Gin-ti har jagah update: kul 79, girls 44, boys 35 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma).
- QC: asal headless Chromium, mobile 390x844 — home par gin-ti 79 render hui, dono hostel list/detail mein mile (ad badge, confirm wali baatein, rating khaali, number screen par nahi); console/page errors 0. Screenshot: `test-screenshots/64-khan-wagi-detail.png`.

## Call/WhatsApp button chipke hue nahi (30 Dec 2026)

- Detail page par Call/WhatsApp bar pehle sticky tha — scroll karne par tasveer ke upar chipka rehta tha. Ahsan ke kehne par sticky hata diya: ab button apni asal jagah par hi rehte hain, user scroll karke neeche aaye to hi dikhte hain, aage scroll par upar chale jate hain.
- WhatsApp prefilled message waisa hi hai: "Assalamualaikum, main HostelNest app se aaya hoon. Mujhe aap ke hostel [naam] ke baare mein maloomat chahiyein." — taake malik ko pata chale user HostelNest app se aaya hai. Call ke saath note bhi waisa hi hai.
- QC: asal headless Chromium, mobile 390×844, "Aresh" search karke detail khola — contact bar ki position `static`, detail ke upar (scroll 0) bar screen se neeche (top ~2597px), scroll karke bar tak aane par apni jagah dikha, aage scroll par upar nikal gaya (chipka nahi); WhatsApp href mein prefilled message hostel ke naam ke saath theek; console/page errors 0. Screenshots: `test-screenshots/65-detail-contactbar-top.png`, `65-detail-contactbar.png`.

## Gallery scroll + neeche wali bar fix (30 Dec 2026)

- Gallery mein Next/Previous ya Room/Wardrobe/Washroom dabane par pehle poora detail page dobara banta tha aur page start par chala jata tha. Ab sirf gallery wala hissa badalta hai, scroll position wahi rehti hai. Tasveer ki height bhi fix kar di taake load par page na hile.
- Scroll karte waqt neeche wali bar (Home/Hostels/Register/Owner/Safety) neeche slide hokar hide ho jati hai, scroll rukne ke ~380ms baad wapas aa jati hai. Page ke sab se upar bar hamesha dikhti hai.
- Bar ka background sirf hostel detail page par halka transparent hai (rgba safed 0.55 + blur, dark mode mein gehra transparent) taake peeche wali cheez nazar aaye; icon aur naam waisay hi hain. Home page par bar aam (solid) rehti hai.
- QC: asal headless Chromium, mobile 390×844, Aresh detail — scroll 700 par Washroom dabane ke baad scroll 700 hi raha, count 3/3 Washroom; scroll ke dauran bar hidden, rukne par wapas; detail par bar background rgba(255,255,255,0.55); console/page errors 0. Screenshot: `test-screenshots/66-gallery-nav-fix.png`.

## Start screen, student/owner aur Private Apartments (30 Dec 2026)
- App khulne par pehli dafa sawal: student hain ya hostel owner? "Pehle dekho" skip se bina register hostel dekh sakte hain.
- Student form: naam, number, university ya job wala option, girls/boys, area — phir us area ke hostel. Profile is phone par save (demo).
- Owner form: Hostel ya Private Apartment type, naam, kamray, area/address, number, rent, tasveerein upload preview, facilities/security tick, Google Maps naam/link. Listing is phone par save (demo), reload par bhi rehti hai.
- Hostels / Private Apartments tabs home aur list dono par. Apartment khaali ho to saaf note: pehla apartment owner add kare, koi jhooti listing nahi.
- 4 asal ad wali apartment listings: Rooms & Apartments (Civil Hospital Road, boys), Private Room (Rafi Qamar Road, students, Rs 15,000 ad mein), Upper Portion Muslim Town near One Unit Chowk (female students/family, Rs 16,999 ad mein), Upper Portion Model Town B near Fateh Chowk (students/jobians, Rs 17,000 ad mein). Badge: ad se maloomat, malik se tasdeeq baqi. Number screen par nazar nahi aata, sirf Call/WhatsApp. Tasveerein placeholder, malik apni dega.

## Unneeswa batch — kul 83 asal hostel (46 girls, 37 boys) (30 Dec 2026)

- Hourly check mein 4 naye hostel add hue, duplicate check pehle kiya gaya — naam/number pehle se app mein nahi thay. Sirf wohi add hue jinka naam, ilaqa aur phone cross-check ho gaya; number na milne / band lagne walay (maslan Elite Hostel possibly closed, Munawar/Atta Elahi phone nahi mila) nahi dalay.
- **Guardian Girls Hostel** (id 84, girls) — Baghdad Road, Yasrab Town, Bahawalpur — 0300 9687877.
- **Working Women Hostel Bahawalpur** (id 85, girls/jobians) — Library Chowk, Near Boby Plaza, Sanatzar, Bahawalpur — 062 9250148.
- **Ayan Boys Hostel** (id 86, boys) — Madni Town, Bahawalpur — 0304 8882050.
- **Zahoor Palace Hostel** (id 87, boys) — Gulshan Colony, Bahawalpur — 0304 2828477. (Pehle gender wazeh na honay par roka gaya tha; ab boys-only listing se wazeh ho gaya.)
- Usool wohi: sirf naam/area/number; rent/facilities/security/seats/menu/rules "Malik se confirm karo"; badge "Google par mojood — malik se tasdeeq baqi"; rating khaali; tasveer placeholder. Source tafseel `data/places-batch12.json` mein hai.
- Gin-ti har jagah update: kul 83, girls 46, boys 37 (home stats, upar wala note, meta/SEO tafseel, Urdu/English tarjuma). Private Apartments 4 hi hain.

## Decent Girls Hostel — malik data update (30 Dec 2026)

- Malik se rabta ho gaya, badge: "Malik se rabta ho gaya — facilities confirm" (`ownerContacted: true`). Ye Verified badge nahi hai.
- Rent malik ne confirm kiya: **Rs 15,000 / mahina 2 time mess ke saath**, **without mess Rs 6,500 / mahina** (`rent: 15000`, `rentNote` detail aur card par dikhta hai). Advance abhi confirm nahi — "Advance: Malik se confirm karo".
- Mess: 2 time (`menu` mein likha hai, facilities mein Apna Mess chip).
- Facilities confirm: WiFi, Apna Mess, Laundry, Attached Bath (fac chips) + Fridge, Heater, Kitchen, Microwave Oven, Washing Machine, Iron, Iron Table (`extraFac` chips, `facHtml` mein generic support). Baqi facilities "Malik se confirm karo" hi hain.
- 5 asal tasveerein gallery mein (Bistar, Wardrobe, Kamra, Kamra 2, Kamra 3): compress karke (640px, quality 65, kul ~170 KB) base64 data URI embed, Aresh ki tarah text push se live hongi. Asal compressed files `photos/decent-*.jpg` mein mehfooz hain.
- Gallery note ki wording aam kar di: "hostel ki asal tasveerein app ke andar hi hain" (pehle kamra/wardrobe/washroom likha tha jo har hostel par durust nahi tha).
- Rating khaali, number screen par nazar nahi aata, sirf Call/WhatsApp.
- QC: asal headless Chromium, mobile 390×844, Decent detail khola — gallery 1/5 Bistar, 5 photo button, badge, Rs 15,000 + without mess Rs 6,500, saari facilities chips, mess 2 time, number chhupa; console/page errors 0. Screenshot: `test-screenshots/74-decent-detail.png`.

## Bint-e-Hawa Girls Hostel — malik se mila (31 Dec 2026)

- Duplicate check pehle: naam/number pehle se app mein nahi thay (Bint ul Nisa Girls Hostel alag hai).
- **Bint-e-Hawa Girls Hostel** (id 95, girls) — Gali Number 2, Satellite Town, Bahawalpur — 0300 2601195.
- Badge: "Maloomat malik se mili — tasdeeq baqi" (source `owner`; English/Urdu tarjuma bhi jod diya). Ye Verified badge nahi hai.
- Rent/advance, facilities, security, rooms/seats/menu/rules: "Malik se confirm karo". Rating khaali, tasveer placeholder, number screen par nazar nahi aata, sirf Call/WhatsApp.
- Gin-ti update: kul **91 hostel (47 girls, 44 boys)**, private apartments 4 hi hain (home stats, upar wala note, meta/SEO, Urdu/English tarjuma; stats mein purana 83 bhi theek kar diya).
- QC: asal headless Chromium, mobile 390×844 — "Bint-e-Hawa" search par list mein mila, row click par detail khula (badge, Gali Number 2 Satellite Town, rent/facilities/security confirm wali baatein, number screen par nahi, Call/WhatsApp href theek); console/page errors 0. Screenshot: `test-screenshots/75-bint-e-hawa-detail.png`.
- Rabta/contact naam detail se hata diya (31 Dec 2026): sirf Call/WhatsApp button hain, naam kahin nahi dikhta.
- GitHub upload nahi kiya — push parent karega.

## Owner form — Hostel / Private Apartment alag alag (31 Dec 2026)

- Pehle owner type Private Apartment select karne par bhi form hostel wala hi rehta tha ("Hostel name", "Hostel photos" waghera). Ab form type ke hisaab se badal jata hai.
- **Private Apartment select karo to:** Apartment name, **House number / Apartment number** (naya field, sirf apartment par dikhta hai), "How many rooms in the apartment?", "Who can stay? Girls / Boys", area, full address, mobile/WhatsApp number, monthly rent, Apartment photos, facilities/security tick, Google Maps apartment name/link. Misal (placeholder) bhi apartment wali: "e.g. Green View Apartment", "e.g. House 12-A / Apartment 3-B", "e.g. 2 rooms, 1 washroom, kitchen".
- **Hostel select karo to:** Hostel name, rooms, Girls/Boys hostel, area, address, number, rent, Hostel photos, facilities/security, Google Maps hostel name/link — house/apartment number wala field chhup jata hai.
- Apartment listing ke liye house/apartment number lazmi hai; na bharo to saaf error aata hai. Save honay par number listing ke address ke shuru mein lag jata hai (maslan "Apartment 3-B, Street 2, Satellite Town") aur `houseNumber` mein bhi save hota hai.
- English + Urdu dono: Urdu mein "اپارٹمنٹ کا نام"، "مکان نمبر / اپارٹمنٹ نمبر"، "اپارٹمنٹ میں کمرے کتنے ہیں؟"، "اپارٹمنٹ کی تصویریں" aur type button "پرائیویٹ اپارٹمنٹ" / "ہاسٹل". Pehla sawal bhi aam kar diya: "Are you a student or an owner?" / "آپ طالب علم ہیں یا مالک؟" taake apartment owner bhi shamil ho.
- QC: asal headless Chromium, mobile 390×844, localhost par — hostel form (unit field chhupa), apartment form (unit field + apartment labels), khaali/bina unit submit par apartment error, apartment bhar kar save (kind apartment, houseNumber + address theek), wapas hostel form aur hostel save, Urdu apartment form RTL; console/page errors 0. Screenshots: `test-screenshots/77-owner-hostel-form.png`, `78-owner-apartment-form.png`, `79-owner-apartment-urdu.png`.
- GitHub upload nahi kiya — push parent karega.

## New Arish Hostel — malik se mila (31 Dec 2026)

- Duplicate check pehle: "New Arish Hostel" naam aur exact pin 29.401026,71.696926 pehle se app mein nahi thay. Maujooda Aresh Girls Hostel alag listing hai.
- **New Arish Hostel** (id 96, girls) — Street 1, Faisal Colony Sharqi, Bahawalpur. Directions destination exact pin `29.401026,71.696926` hai.
- Rabta number maujooda Aresh listing wala hi istemal kiya gaya hai; rabta/contact naam nahi likha. Number screen par nazar nahi aata, sirf Call/WhatsApp button mein hai.
- Badge: "Maloomat malik se mili — tasdeeq baqi" (source `owner`). Ye Verified badge nahi hai.
- Rent/advance, facilities, security, rooms/seats/menu/rules: "Malik se confirm karo". Purani Aresh facilities copy nahi ki gayin. Rating khaali, tasveer placeholder.
- Gin-ti update: kul **92 hostel (48 girls, 44 boys)**, private apartments 4 hi hain (home stats, upar wala note, meta/SEO aur English/Urdu tarjuma).
- QC: asal headless Chromium, mobile 390×844, localhost par — "New Arish" search par list mein mila, row click par detail khula (badge, Street 1 Faisal Colony Sharqi, rent/facilities/security confirm wali baatein, rabta naam nahi, number screen par nahi, Call/WhatsApp href theek, rating khaali); manual start "Satellite Town" se Directions iframe ka `daddr=29.401026,71.696926` confirm; console/page errors 0. Screenshot: `test-screenshots/80-new-arish-detail.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — pehla batch check (1 Jan 2027)

- Ahsan ki hidayat: jin malikon ne call par kaha ke Google location par lagi tasveerein utha kar laga lo, un ki tasveerein gallery mein lagani hain, har gallery ke neeche chhota note dono zabanon mein: "یہ تصویریں اس ہاسٹل کی Google لوکیشن سے لی گئی ہیں / These photos were taken from this hostel's Google location".
- Note ka system gallery mein lag gaya hai: jis hostel ke data mein `photoSource: "google"` hoga aur `photos` mein tasveerein hongi, us ki gallery ke neeche ye note khud aa jayega. Aresh/Decent (malik ki di hui tasveerein) par ye note nahi aata.
- Pehle 12 hostel jin ke paas asal tasveer nahi thi (list order, Aresh/Decent chhod kar) naam/ilaqa/phone se Google place se match confirm kiye gaye, lekin places gallery mein in 12 ki koi tasveer nahi mili (gallery khaali, hero/thumbnail bhi nahi), is liye is batch mein koi tasveer nahi lagi — ghalat ya dusri site ki tasveer nahi lagayi gayi:
  1. Al Ghazi Girls Hostel (id 1, Railway Road) — place_id 1137196181373416
  2. Al Hijab Girls Hostel (id 2, Street No 2 near Wapda Ground) — place_id 1024678779444923
  3. Ayesha Women Hostel (id 4, Street No 1 Riaz Colony) — place_id 578811985034664
  4. Bint ul Nisa Girls Hostel (id 5, Satellite Town) — place_id 1046180440856589
  5. Bwp Girls Hostel (id 6, Muhammadia Colony) — place_id 1358196479448923
  6. Gulshan-e-Amna Girls Hostel (id 7, Noor Ul Haq Colony) — place_id 1641080506526111
  7. Jinnah Girls Hostel (id 8, Cantt) — place_id 2098446737273904
  8. Maryum Girls Hostel (id 9, East Street No 1 Faisal Colony) — place_id 3641642629413602
  9. Premium Girls Hostel (id 10, near One Unit Chowk Shadab Colony) — place_id 2309836306067023
  10. Ume Muhammadia Girls Hostel (id 11, Street No 1 Riaz Colony) — place_id 1336099370728257
  11. Welcome Girls Hostel (id 12, 25-A Railway Road) — place_id 2388060528198894
  12. Ajwa Boys Hostel (id 13, Plot 284 C Satellite Town) — place_id 1318948075898278
- Agla qadam: in 12 ki Google Maps location khol kar wahan ki tasveerein screenshot karke lagana (front/building pehle, phir kamra, 1-3 har hostel), compress 640px quality ~65, `photos/` mein save + base64 embed + `photoSource: "google"` + `photoSlots` labels. Gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai, app ki logic change nahi hui.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — pehla batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots se tasveerein crop karke (Maps UI/kaale kinare kaat kar), max width 640, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **7 hostelon par kul 10 tasveerein lagin:**
  1. Al Ghazi Girls Hostel (id 1) — 1 tasveer (Front). Neeche Faraz Motors showroom tha, sirf upar wala hostel hissa crop kiya, showroom saaf kat gaya. File: `photos/al-ghazi-front.jpg`.
  2. Al Hijab Girls Hostel (id 2) — 1 tasveer (Kamra). File: `photos/al-hijab-kamra.jpg`.
  3. Ayesha Women Hostel (id 4) — 2 tasveerein (Front, Kamra). Files: `photos/ayesha-front.jpg`, `photos/ayesha-kamra.jpg`.
  4. Bwp Girls Hostel (id 6) — 2 tasveerein (Kamra, Kamra 2). Files: `photos/bwp-kamra.jpg`, `photos/bwp-kamra2.jpg`.
  5. Gulshan-e-Amna Girls Hostel (id 7) — 2 tasveerein (Front, Kamra). Files: `photos/gulshan-e-amna-front.jpg`, `photos/gulshan-e-amna-kamra.jpg`.
  6. Maryum Girls Hostel (id 9) — 1 tasveer (Front). File: `photos/maryum-front.jpg`.
  7. Ume Muhammadia Girls Hostel (id 11) — 1 tasveer (Front). File: `photos/ume-muhammadia-front.jpg`.
- **5 hostelon par Google par tasveer nahi mili, is liye kuch nahi laga:** Bint ul Nisa Girls Hostel (id 5), Jinnah Girls Hostel (id 8), Premium Girls Hostel (id 10), Welcome Girls Hostel (id 12), Ajwa Boys Hostel (id 13). In par placeholder hi hai, ghalat/dusri tasveer nahi lagayi.
- QC: asal headless Chromium, mobile 390×844 — saatoon hostelon ki gallery kholi, har tasveer load hui (natural size check), 2 tasveer walon par Next se dusri tasveer bhi load hui, har gallery ke neeche Google note nazar aaya, gin-ti 97 (48 girls, 49 boys) + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/82-al-ghazi-google-photo.png`, `83-ayesha-google-photo.png`, `84-gulshan-e-amna-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — dusra batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots (browser snapshots) ko tartib se match confirm karke tasveerein crop ki gayin (Maps UI, side panel, buttons aur kaale kinare kaat kar), har hostel ki zyada se zyada 2 behtareen tasveerein (front pehle, phir kamra/corridor), max width 640, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **10 hostelon par kul 18 tasveerein lagin:**
  1. Al hadi boys hostel (id 14, Gulberg Colony) — 2 (Kamra, Corridor). Files: `photos/al-hadi-kamra.jpg`, `photos/al-hadi-corridor.jpg`.
  2. Al-Hafiz Boys Hostel (id 15, Darbar Road) — 2 (Kamra, Corridor). Files: `photos/al-hafiz-kamra.jpg`, `photos/al-hafiz-corridor.jpg`.
  3. Arbi Boys Hostel (id 16, Bus Stand) — 1 (Kamra). File: `photos/arbi-kamra.jpg`.
  4. Bilal Manzil Boys Hostel (id 17, Goheer Town) — 2 (Front, Corridor). Files: `photos/bilal-manzil-front.jpg`, `photos/bilal-manzil-corridor.jpg`.
  5. Minhas plaza Boys Hostel (id 19) — 2 (Front, Corridor). Files: `photos/minhas-plaza-front.jpg`, `photos/minhas-plaza-corridor.jpg`.
  6. Park View Boys Hostel (id 20) — 2 (Kamra, Kamra 2). Files: `photos/park-view-kamra.jpg`, `photos/park-view-kamra2.jpg`.
  7. Hanif Boys Hostel Branch 3 (id 22) — 2 (Front, Corridor). Files: `photos/hanif-branch3-front.jpg`, `photos/hanif-branch3-corridor.jpg`.
  8. Umar Hall (id 23, IUB) — 2 (Front, Courtyard). Files: `photos/umar-hall-front.jpg`, `photos/umar-hall-courtyard.jpg`.
  9. Ideal Girls Hostel (id 24) — 2 (Front, Kamra). Front wali tasveer saaf ek hi safed building ki thi, is liye laga di. Files: `photos/ideal-front.jpg`, `photos/ideal-kamra.jpg`.
  10. Zainab Hall (id 25, IUB) — 1 (Front). File: `photos/zainab-hall-front.jpg`.
- **2 hostelon par usable Google tasveer nahi mili, kuch nahi laga:** Jameel Hostel for Boys (id 18, ek tasveer masjid/gali ki thi, shak wali) aur University Girls Hostel (id 21, University Road, poster/event wali tasveerein). Dono `~/workspace/proactivity/hostelnest-no-photo-list.md` mein jod diye gaye hain taake malikon ko WhatsApp par tasveerein mangne ka message bheja ja sake.
- QC: asal headless Chromium, mobile 390×844 — dason hostelon ki gallery kholi, har tasveer load hui (natural size check), Next se dusri tasveer bhi load hui, har gallery ke neeche Google note nazar aaya, gin-ti 97 (48 girls, 49 boys) + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/85-bilal-manzil-google-photo.png`, `86-ideal-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — teesra batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots (browser snapshots) ko time order/contact sheet se match confirm karke tasveerein crop ki gayin (Maps UI, side panel, buttons aur kaale kinare kaat kar), har hostel ki zyada se zyada 2 behtareen tasveerein (front pehle, phir kamra/corridor), max 640px, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **9 hostelon par kul 17 tasveerein lagin:**
  1. Rabia Hall (id 26) — 1 (Front). File: `photos/rabia-hall-front.jpg`.
  2. City Girls hostel (id 27) — 2 (Front, Kamra). Files: `photos/city-girls-front.jpg`, `photos/city-girls-kamra.jpg`.
  3. Luxury Girls Hostel, Rafi Qamar Road (id 29) — 2 (Front, Kamra). Files: `photos/luxury-rafi-qamar-front.jpg`, `photos/luxury-rafi-qamar-kamra.jpg`.
  4. Iram Girls hostel (id 31) — 2 (Front, Kamra). Files: `photos/iram-front.jpg`, `photos/iram-kamra.jpg`.
  5. Almadina Girls Hostel (id 32) — 2 (Front, Corridor). Files: `photos/almadina-front.jpg`, `photos/almadina-corridor.jpg`.
  6. Khadija Hall (id 33) — 2 (Front, Corridor). Files: `photos/khadija-hall-front.jpg`, `photos/khadija-hall-corridor.jpg`.
  7. Executive Girls Hostel (id 34) — 2 (Front, Kamra). Files: `photos/executive-girls-front.jpg`, `photos/executive-girls-kamra.jpg`.
  8. Uni Hostel (id 35) — 2 (Front, Corridor). Files: `photos/uni-hostel-front.jpg`, `photos/uni-hostel-corridor.jpg`.
  9. D. Zee Girls Hostel (id 36) — 2 (Front, Kamra). Files: `photos/d-zee-front.jpg`, `photos/d-zee-kamra.jpg`.
- **3 hostelon par usable Google tasveer nahi mili, kuch nahi laga:** Hero Boys Hostel (id 28, Satellite Town — Google par sirf Gulberg Colony wala mila, ilaqa match nahi hua), Unique hostels for boys (id 30, sirf video stills text overlay ke saath), Luxury Girls Hostel Noor Ul Haq Colony (id 37, tasveer nahi). Teeno `~/workspace/proactivity/hostelnest-no-photo-list.md` mein jod diye gaye hain taake malikon ko WhatsApp par tasveerein mangne ka message bheja ja sake.
- QC: asal headless Chromium, mobile 390×844 — naun hostelon ki gallery kholi, har tasveer load hui (natural size check), dusri tasveer bhi load hui, har gallery ke neeche Google note nazar aaya, gin-ti 97 hostel + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/87-iram-google-photo.png`, `88-d-zee-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — chautha batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots (browser snapshots) ko time order/contact sheet se match confirm karke tasveerein crop ki gayin (Maps UI, side panel, buttons aur kaale kinare kaat kar), har hostel ki zyada se zyada 2 behtareen tasveerein (front pehle, phir kamra/corridor), max 640px, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **7 hostelon par kul 14 tasveerein lagin:**
  1. Eman Girls Hostel (id 38) — 2 (Front, Kamra). Files: `photos/eman-front.jpg`, `photos/eman-kamra.jpg`.
  2. Divine Group of Girls Hostel (id 39) — 2 (Front, Kamra). Files: `photos/divine-front.jpg`, `photos/divine-kamra.jpg`.
  3. The Girls Dorm (id 40) — 2 (Courtyard, Hall). Files: `photos/girls-dorm-courtyard.jpg`, `photos/girls-dorm-hall.jpg`. Kamray/bathroom wali tasveeron par beech mein bara logo watermark tha jo crop se nahi kat sakta tha, is liye wo nahi lagayin; courtyard wali ke kinare wala watermark hissa crop kar diya gaya.
  4. The Palace Girls Hostel (id 41) — 2 (Front, Kamra). Files: `photos/palace-front.jpg`, `photos/palace-kamra.jpg`.
  5. Sultan Boys Hostel (id 44) — 2 (Kamra, Bathroom). Files: `photos/sultan-kamra.jpg`, `photos/sultan-bathroom.jpg`.
  6. Student Safe Zone Girls Hostel (id 45) — 2 (Front, Kamra). Files: `photos/student-safe-zone-girls-front.jpg`, `photos/student-safe-zone-girls-kamra.jpg`.
  7. Student Safe Zone Bahawalpur Boys Hostel (id 48) — 2 (Corridor, Kamra). Files: `photos/student-safe-zone-boys-corridor.jpg`, `photos/student-safe-zone-boys-kamra.jpg`.
- **5 hostelon par usable Google tasveer nahi mili, kuch nahi laga:** Hamza Boys Hostel (id 42, Google par "Permanently closed" bhi likha hai — listing change nahi ki gayi, sirf note kiya gaya hai), Awan Boys Hostel (id 43), Khan Executive Boys Hostel (id 46, sirf poster), Rehmat Boys Hostel (id 47, sirf logon ki video), Amber Boys Hostel (id 49). Paanchon `~/workspace/proactivity/hostelnest-no-photo-list.md` mein jod diye gaye hain taake malikon ko WhatsApp par tasveerein mangne ka message bheja ja sake.
- QC: asal headless Chromium, mobile 390×844 — saatoon hostelon ki gallery kholi, har tasveer load hui (natural size check), dusri tasveer bhi load hui, har gallery ke neeche Google note nazar aaya, gin-ti 97 hostel + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/89-eman-google-photo.png`, `90-divine-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — paanchwan batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots (browser snapshots) ko time order/contact sheet se match confirm karke tasveerein crop ki gayin (Maps UI, side panel, buttons aur kaale kinare kaat kar), har hostel ki zyada se zyada 2 behtareen tasveerein (front pehle, phir kamra/corridor), max 640px, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **5 hostelon par kul 10 tasveerein lagin:**
  1. Girls Hostel QAMC (id 53) — 2 (Front, Corridor). Files: `photos/qamc-front.jpg`, `photos/qamc-corridor.jpg`.
  2. Star Boys Hostel 2 (id 54) — 2 (Kamra, Kamra 2). Files: `photos/star-boys-2-kamra.jpg`, `photos/star-boys-2-kamra2.jpg`.
  3. City Executive Hostel (id 56) — 2 (Kamra, Kamra 2). Files: `photos/city-executive-kamra.jpg`, `photos/city-executive-kamra2.jpg`. Shakhs wali selfie tasveerein nahi lagayin.
  4. Rashid Minhas Boys Hostel GCT BWP (id 59) — 2 (Front, Garden). Files: `photos/rashid-minhas-front.jpg`, `photos/rashid-minhas-garden.jpg`.
  5. Hanif Boys Hostel (id 60) — 2 (Corridor, Corridor 2). Files: `photos/hanif-corridor.jpg`, `photos/hanif-corridor2.jpg`.
- **7 hostelon par usable Google tasveer nahi mili, kuch nahi laga:** Almuhafiz Girls Hostel (id 50), Rehman Girls Hostel (id 51), Jada e Rehman Girls Hostel (id 52), Star 1 Boys Hostel (id 55), Sohail Boys Hostel (id 57), Ravish Boys Hostel (id 58, Google par ilaqa match nahi hua), Hasilpur Boys Hostel (id 61, sirf ghair mutaliqa video). Saatoon `~/workspace/proactivity/hostelnest-no-photo-list.md` mein jod diye gaye hain taake malikon ko WhatsApp par tasveerein mangne ka message bheja ja sake.
- QC: asal headless Chromium, mobile 390×844 — paanchon hostelon ki gallery kholi, har tasveer load hui (natural size check), Next se dusri tasveer bhi load hui, har gallery ke neeche Google note nazar aaya, gin-ti 97 hostel + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/91-qamc-google-photo.png`, `92-city-executive-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — chhata batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots (browser snapshots) ko time order/contact sheet se match confirm karke tasveerein crop ki gayin (Maps UI, side panel, buttons aur kaale kinare kaat kar), har hostel ki zyada se zyada 2 behtareen tasveerein, max 640px, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **4 hostelon par kul 7 tasveerein lagin:**
  1. Fatima Al Zahra Hall (id 64) — 2 (Front, Courtyard). Files: `photos/fatima-al-zahra-front.jpg`, `photos/fatima-al-zahra-courtyard.jpg`.
  2. Mazhar Hostel (id 65) — 2 (Front, Kamra). Files: `photos/mazhar-front.jpg`, `photos/mazhar-kamra.jpg`.
  3. Imperial Girls Hostel (id 66) — 1 (Front, naam/logo overlay tasveer ka hissa hai). File: `photos/imperial-front.jpg`.
  4. Roshan Luxury Girls Hostel (id 72) — 2 (Kamra, Kitchen). Files: `photos/roshan-luxury-kamra.jpg`, `photos/roshan-luxury-kitchen.jpg`.
- **8 hostelon par usable Google tasveer nahi mili / shak wali thi, kuch nahi laga:** Passban Boys Hostel (id 62), Boys Hostel Goheer Town (id 63, do listings ka shak), Hometown Boys Hostel BWP (id 68, Maps par Bahawal Colony aur banner par girls hostel parha gaya — tasveer shak wali, malik se confirm karna hai, is liye nahi lagayi), Sir Sadiq Girls Hostel (id 69, Google par listing nahi mili), Apna Girls Hostel (id 70, listing nahi mili), Marhaba Boys Hostel (id 71, sirf logo poster), Zainab Girls Hostel Model Town A (id 73), Shaheen Girls Hostel (id 74). Aathon `~/workspace/proactivity/hostelnest-no-photo-list.md` mein jod diye gaye hain taake malikon ko WhatsApp par tasveerein mangne ka message bheja ja sake.
- QC: asal headless Chromium, mobile 390×844 — Fatima Al Zahra aur Roshan Luxury ki gallery kholi, tasveer load hui, gallery ke neeche Google note nazar aaya, gin-ti 97 hostel + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/93-fatima-al-zahra-google-photo.png`, `94-roshan-luxury-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Google tasveerein — saatwan batch lag gaya (1 Jan 2027)

- Google Maps location ke screenshots (browser snapshots) ko time order/contact sheet se match confirm karke tasveerein crop ki gayin (Maps UI, side panel, buttons aur kaale kinare kaat kar), har hostel ki zyada se zyada 2 behtareen tasveerein, max 640px, quality ~65 compress karke `photos/` mein save + `index.html` mein base64 embed + `photoSource: "google"` + `photoSlots` labels. Gallery ke neeche Google note khud aata hai. App logic change nahi hui, gin-ti 97 hostel (48 girls, 49 boys) + 4 private apartments waisi hi hai.
- **7 hostelon par kul 12 tasveerein lagin:**
  1. Noor Mehal Girls Hostel (id 76) — 2 (Front, Kamra). Files: `photos/noor-mehal-front.jpg`, `photos/noor-mehal-kamra.jpg`.
  2. Ruksana Girls Hostel (id 77) — 1 (Front). File: `photos/ruksana-front.jpg`.
  3. Wagi Boys Hostel (id 79) — 2 (Courtyard, Kamra). Files: `photos/wagi-courtyard.jpg`, `photos/wagi-kamra.jpg`.
  4. Ayan Boys Hostel (id 86) — 2 (Kamra, Balcony). Files: `photos/ayan-kamra.jpg`, `photos/ayan-balcony.jpg`.
  5. Zahoor Palace Hostel (id 87) — 2 (Front, Front 2). Files: `photos/zahoor-palace-front.jpg`, `photos/zahoor-palace-front2.jpg`.
  6. Al Noor Boys Hostel (id 89) — 1 (Kamra). File: `photos/al-noor-kamra.jpg`.
  7. Alizai Boys Hostel (id 90) — 2 (Front, Corridor). Files: `photos/alizai-front.jpg`, `photos/alizai-corridor.jpg`.
- **5 hostelon par usable Google tasveer nahi mili / shak wali thi, kuch nahi laga:** Ammarah Girls Hostel (id 75, Google par tasveer nahi), Khan Boys Hostel (id 78, do listings ka shak), Guardian Girls Hostel (id 84, listing nahi mili), Working Women Hostel Bahawalpur (id 85), Malik Boys Hostel (id 88, sirf log/poster/khana). Paanchon `~/workspace/proactivity/hostelnest-no-photo-list.md` mein jod diye gaye hain taake malikon ko WhatsApp par tasveerein mangne ka message bheja ja sake.
- QC: asal headless Chromium, mobile 390×844 — saatoon hostelon ki gallery kholi, har tasveer load hui (natural size check), gallery ke neeche Google note nazar aaya, gin-ti 97 hostel + 4 apartments confirm, console errors 0. Screenshots: `test-screenshots/95-noor-mehal-google-photo.png`, `96-alizai-google-photo.png`.
- GitHub upload nahi kiya — push parent karega.

## Competitor analysis aur naye features (2 Jan 2027)

Ahsan ki hidayat par Play Store / web ki hostel aur property apps dekhi gayin. Kisi ka design, naam, rang ya content copy nahi kiya — sirf feature ke khayal liye aur HostelNest ke hisaab se behtar karke lagaye.

### Competitor mein kya dekha
- **Hostelworld:** wish lists (pasandeeda save karke baad mein muqabla), filters (price, facilities, rating, room type), verified reviews, offline bookings, traveller chats/linkups.
- **Staezy.pk (Pakistan):** verified listings ka daawa, university/budget/facilities/location filters, save favorites, malik se seedha rabta, compare photos/prices/facilities/distance, AI search (English/Roman Urdu), booking aur local payments (JazzCash/Easypaisa).
- **hostelcloud.app (Bahawalpur):** 75+ listings ka daawa, quick comparison table, verified/real photos/direct contact/no brokerage ke daaway, browse by city/university/type, owner dashboard.
- **Booking.com:** saved lists (heart), saved searches, price alerts, recently viewed, map view, category reviews.
- **OYO:** one-tap filters, saved preferences/previous searches, price breakdown, deals/loyalty, pay at hotel.
- **Zameen:** save favourite listings/searches, previously viewed + search history, share on WhatsApp/social, home loan calculator, price index, smart filters.
- **OLX Pakistan:** favourites, saved searches with alerts, in-app chat (number chhupa kar), verified seller badges, personalized recommendations.

### Jo lagaya aur un se behtar kya hai
- **Pasandeeda (favourites):** har list/card/detail par ❤️ ek tap; Favourites filter; home aur tools mein gin-ti. Behtar: baghair account/login ke phone par save, Urdu+English.
- **Muqabla (compare) 2–3 hostel:** table mein type, ilaqa, tasveerein, kiraya, facilities, security, rating. Behtar: jo maloomat confirm nahi wo "malik se confirm karo" rehti hai, andaza nahi lagaya jata.
- **Sort:** recommended, naam, ilaqa, tasveerein pehle, kiraya kam pehle (sirf maloom kiraya), pasandeeda pehle.
- **Tasveerein walay filter + pasandeeda filter:** ek tap chips.
- **Haal hi mein dekhe gaye:** home par chips aur tools mein list.
- **Listing share:** phone ka share menu ya link copy; number share nahi hota.
- **Saved search:** search + filters + girls/boys + sort phone par save, ek tap par wapas. (Alert nahi bhejte — server nahi hai, jhoota waada nahi.)
- **Ilaqa-wise gin-ti:** top 10 ilaqay gin-ti ke saath, tap karne par wohi search.
- **Budget calculator:** kiraya + khana + transport + deegar = maahana andaza, saaf label ke andaza hai, malik se confirm karo. Detail se kiraya seedha calculator mein.
- **Tayyar enquiry message:** naam, university/job, tareekh, room type aur sawal select karke WhatsApp par mukammal message; pehli line mein HostelNest ka naam; number screen par chhupa rehta hai.
- **Emergency card:** Rescue 1122, Police 15, Edhi 115, Fire 16 — ek tap call.

### Hamare apne naye ideas (competitor mein nahi)
- **Walidain ke liye khulasa:** shortlist/compare ka saaf WhatsApp khulasa ghar walon ko — Bahawalpur ke student ke liye faisla aksar ghar walon ke saath hota hai.
- **Visit scorecard:** hostel dekhne ke baad safai, washroom, security, khana, parhai ka mahaul, rawaiya — 1–5 score sirf apne phone par; ye app rating nahi hai, rating usool waisa hi hai.
- **Pasand ke hisaab se tajweez (priority matcher):** ilaqa, budget aur tasveerein ki ahmiyat par top 5 tajweez, wajah ke saath; sirf maloom baaton par, naamaloum kiraya/facilities ka andaza kabhi nahi.
- **Move-in checklist:** dekhne, confirm karne, advance, receipt, emergency number, packing — tick phone par save.
- **Roommate pasand:** ilaqa, budget, routine, khana — sirf phone par save, kuch publish nahi hota; chaaho to khud WhatsApp par share karo.

### Jo nahi lagaya aur kyun
- **Online booking / payment / price alert / in-app chat / AI search:** asal server, malik ki tasdeeq aur payment system chahiye; baghair is ke ye jhoota lagega. Real version mein aayega.
- **Live availability / asal distance / verified badge:** data confirm nahi hai; maujooda usool ke mutabiq "malik se tasdeeq baqi" hi rehta hai.
- **Traveller social chats/linkups:** student hostel ke liye munasib nahi, khaas taur par girls ki hifazat ke hisaab se.

### QC (2 Jan 2027)
Headless Chromium mobile 390×844, console/page errors 0. Asal click test: favourite save, compare 2 hostel + table, sort tasveerein pehle, photo filter (girls mein 30 rows), saved search save/apply, ilaqa chips 10, budget Rs 19,000 hisaab, checklist save, matcher 5 tajweez, visit score 4.5/5, detail action bar + enquiry WhatsApp link (HostelNest naam ke saath), recently viewed, share link copy, favourites filter 1 row, card view 48 cards par action bar, Urdu toggle RTL + tools Urdu. Gin-ti waisi hi: 97 hostel (48 girls, 49 boys) + 4 apartments, 51 par tasveerein, Google note detail mein maujood. Screenshots: test-screenshots/97-list-tools.png se 101-tools-urdu.png.

## Gin-ti theek ki gayi (2 Jan 2027)

- App data dobara gina gaya: kul 106 listings — **102 hostel (48 girls, 54 boys) + 4 private apartments**. Shah G Boys Hostel (id 106, One Unit Chowk, Muslim Town) data mein mojood hai aur gin-ti mein shamil hai.
- Page par stats mein purani gin-ti 99 aur 48 + 51 reh gayi thi, use 102 aur 48 + 54 kar diya. Meta description, Open Graph, JSON-LD, upar wala banner (English/Urdu translation samait) aur SEO hissa pehle hi 102 (48 girls, 54 boys) par thay, dobara mila kar confirm kiye. README ke upar wali intro gin-ti bhi 102 hostel + 4 apartments kar di; neeche purane tareekhi record waisay hi hain.
- GitHub upload nahi kiya — push parent karega.
