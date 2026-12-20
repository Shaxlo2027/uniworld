# UniWorld — haftalik ko‘rib chiqish va ish rejasi

## 2026-yil 23–29-noyabr: holat va baho

### GitHub bo‘yicha tekshirilgan holat

- `home-page-2-foundation` branch’ida jami 24 ta commit bor.
- Eng oxirgi commit 2026-yil 22-noyabr kuni yozilgan. 23–29-noyabr oralig‘ida yangi commit qayd etilmagan.
- Draft Pull Request #1 ochiq qolgan; u `main` branch’iga birlashtirilmagan.
- Shuning uchun oldingi haftalik rejadagi telefon/kompyuter sinovi, qoraqalpoqcha tahrir va backend tanlovi bajarilgan deb hisoblanmaydi.

### Mavjud ishlaydigan asos

- Bosh sahifa va Campus, Discover, Opportunities, Guide, Profile sahifalari HTML/CSS/JavaScript’da yaratilgan.
- Ichki sahifalarda qoraqalpoqcha, o‘zbekcha, inglizcha va ruscha til lug‘atlari mavjud.
- Til tanlovi brauzerda saqlanadi.
- Campus qidiruvi va kategoriya filtri hozircha uchta statik bo‘lim kartasini filtrlab beradi; u haqiqiy postlar bazasini qidirmaydi.
- Guide formasi savolni faqat sahifada tayyorlaydi; AI xizmatiga yubormaydi.
- Haqiqiy akkaunt, post joylash, umumiy izohlar, moderatsiya paneli va AI backend hali ulanmagan.

### Ushbu ko‘rib chiqishda qo‘shilgan ishlar

1. Campus sahifasiga yangi pilot qo‘llanmasi qo‘shildi: talaba loyihasi, kampus tadbiri va talabalar guruhi uchun kerakli ma’lumotlar ko‘rsatiladi.
2. Xavfsizlik eslatmasi qo‘shildi: maxfiy hujjat, parol, shaxsiy telefon raqami va boshqa insonning suratini ruxsatsiz joylamaslik.
3. Yangi qo‘llanma qoraqalpoqcha, o‘zbekcha, inglizcha va ruscha lug‘atlarga qo‘shildi.
4. Campus pilotining ma’lumot maydonlari, moderatsiya bosqichlari va maxfiylik talablari alohida hujjatlashtirildi.

### Qisqa baho

**Ijobiy:** Campus endi faqat uchta bo‘lim kartasidan iborat emas; foydalanuvchiga qanday mazmundagi material foydali bo‘lishi va xavfsiz ulashish qoidalari ham tushuntiriladi. Mavjud HTML/CSS/JavaScript tuzilmasi saqlandi.

**Cheklovlar:** bu hali statik frontend. Haqiqiy postlar va foydalanuvchilar yo‘q. Brauzerda qo‘lda vizual sinov bajarilgani tasdiqlanmagan. Qoraqalpoqcha matnlar til mutaxassisi tomonidan tekshirilishi kerak. Backend tanlovi yakuniy emas.

## 2026-yil 30-noyabr – 6-dekabr: keyingi hafta rejasi

### 1. Campus sahifasini telefon va kompyuterda sinash
**Vaqt:** 30–45 daqiqa.

1. `campus.html` sahifasini oching.
2. Ekran kengligini telefon o‘lchamiga tushiring.
3. Uchta yo‘nalish kartasi va yangi qo‘llanma bir ustunda to‘g‘ri joylashganini tekshiring.
4. Qoraqalpoqcha, o‘zbekcha va inglizcha tillarni almashtiring; ruscha tilni ham saqlab tekshiring.
5. Xatolarni sahifa, til va qurilma bo‘yicha yozib qo‘ying.

**Tayyorlik mezoni:** matn kesilmaydi, kartalar ekran tashqarisiga chiqmaydi, til tanlovi saqlanadi.

### 2. Qoraqalpoqcha matnlarni tekshirish
**Vaqt:** 30 daqiqa.

1. Campus sarlavhalari, filtrlar va yangi qo‘llanmani o‘qing.
2. Imlo va tabiiy iboralarni qoraqalpoq tilini yaxshi biladigan inson bilan tekshiring.
3. Faqat tasdiqlangan o‘zgarishlarni `js/modules-v2.js` fayliga kiriting.

**Tayyorlik mezoni:** asosiy Campus matnlari tushunarli va tabiiy.

### 3. Campus pilotida sinovdan o‘tadigan kontentni tayyorlash
**Vaqt:** 45 daqiqa.

1. Haqiqiy talaba loyihasi uchun bitta tavsif tayyorlang.
2. Haqiqiy tadbir bo‘lsa, tashkilotchi va rasmiy manbani tekshiring.
3. Talabalar guruhi haqida yozishda shaxsiy telefon raqamlarini kiritmang.
4. Har bir material uchun muallif roziligi va rasmga foydalanish huquqini tekshiring.

**Tayyorlik mezoni:** backendga kiritish uchun kamida bitta haqiqiy, rozilik olingan sinov materiali tayyor; mavjud bo‘lmasa, soxta material yaratilmadi.

### 4. Backend variantini solishtirish
**Vaqt:** 45–60 daqiqa.

1. Supabase nima ekanini o‘rganing: tayyor autentifikatsiya, PostgreSQL baza, fayl saqlash va xavfsizlik siyosatlari.
2. Node.js + PostgreSQL variantida server, login va API’ni alohida boshqarish kerakligini tushuning.
3. Boshlovchi uchun o‘rnatish va kundalik boshqarish murakkabligini solishtiring.
4. Dastlabki tavsiya sifatida Supabase’ni ko‘rib chiqing, ammo loyiha yaratish yoki kalitlarni ulashdan oldin qarorni alohida tasdiqlang.

**Tayyorlik mezoni:** backend tanlovi bo‘yicha qisqa asoslangan qaror loyihasi.

### 5. Keyingi kod bosqichiga tayyorgarlik
**Vaqt:** 30–45 daqiqa.

1. Postlar jadvali uchun `id`, `title`, `body`, `category`, `language`, `author_id`, `status`, `created_at` maydonlarini ko‘rib chiqing.
2. `status` qiymatlarini `draft`, `pending`, `approved`, `rejected`, `archived` deb belgilang.
3. Ommaga faqat `approved` postlar ko‘rinishi kerakligini saqlang.
4. Avval test bazasida ishlash; haqiqiy foydalanuvchi ma’lumotlarini ruxsatsiz yig‘maslik.

**Tayyorlik mezoni:** backend boshlash uchun ma’lumot modeli va xavfsizlik qoidalari tushunarli bo‘ladi.

## Ishlash tartibi

- Barcha o‘zgarishlar `home-page-2-foundation` branch’ida davom ettiriladi.
- `main` branch’iga foydalanuvchi roziligisiz merge qilinmaydi.
- Yangi boshlovchi uchun har bir vazifa kichik qadamlar bilan bajariladi.
- Qoraqalpoqcha, o‘zbekcha va inglizcha birinchi darajali tillar bo‘lib qoladi; mavjud ruscha tarjima ham saqlanadi.
- Haqiqiy universitet, grant, tadbir va talaba ma’lumotlari tekshirilgan manba hamda rozilik asosida qo‘shiladi.
- Login, umumiy postlar, izohlar va AI ishlayapti deb backend ulanmaguncha ko‘rsatilmaydi.


## 2026-yil 7–13-dekabr: haftalik ko‘rib chiqish

### GitHub holati

- 2026-yil 13-dekabr kuni tekshirilganda, home-page-2-foundation branch’ida ushbu haftaga tegishli yangi commit aniqlanmadi.
- Draft Pull Request #1 ochiq; main branch’iga merge qilinmagan.
- Oldingi rejadagi brauzer sinovi, til tekshiruvi, forma prototipi va backend taqqoslash ishlari bajarilgan deb belgilanmaydi.
- Oldingi bosqichdagi Campus qo‘llanmasi va pilot spetsifikatsiyasi mavjud.

### Qisqa baho

Campus bo‘limining uchta yo‘nalishi, xavfsizlik eslatmasi, to‘rt tilli lug‘at va moderatsiya ma’lumot modeli tayyor. Ammo haqiqiy qurilmalarda sinov, qoraqalpoqcha matnlarni mutaxassis bilan tekshirish, rozilik olingan sinov materiali va backend tanlovi tasdiqlanmagan. Keyingi bosqichda faqat frontend demo forma yaratish maqsadga muvofiq; u serverga ma’lumot yubormasligi aniq ko‘rsatiladi.

## 2026-yil 14–20-dekabr: keyingi hafta rejasi

### 1. Campus sahifasining mahalliy brauzer sinovi
**Vaqt:** 30 daqiqa.
1. home-page-2-foundation branch’idan ZIP yuklab oling.
2. Arxivni ochib, papkani VS Code’da ishga tushiring.
3. campus.html sahifasini Live Server orqali oching.
4. Telefon o‘lchamida kartalar, qo‘llanma, menyu va filtrlarni tekshiring.
5. kaa, uz va en tillarini alohida tekshiring; ru tilini ham saqlang.

**Natija:** xatolar qurilma, til va sahifa bo‘yicha ro‘yxatga olinadi.

### 2. Campus post formasining xavfsiz frontend demosini tayyorlash
**Vaqt:** 60 daqiqa.
1. Sarlavha, kategoriya, qisqa mazmun va batafsil matn maydonlarini yarating.
2. Majburiy maydonlar bo‘sh qolsa, tushunarli xato ko‘rsating.
3. Yuborilganda faqat sahifada demo tasdiq chiqaring.
4. Ma’lumot serverga yuborilmasligini ochiq yozing.
5. Uch asosiy til uchun tarjimalarni qo‘shing va ruscha lug‘atni ham saqlang.

**Natija:** forma brauzerda ishlaydi, lekin real post yaratmaydi.

### 3. Post holatlari va moderatsiya ko‘rinishi
**Vaqt:** 30–45 daqiqa.
1. draft, pending, approved va rejected holatlarini demo ma’lumotda ko‘rsating.
2. Har bir holatga tushunarli yorliq bering.
3. Faqat approved holati ommaga ko‘rinishi kerakligini tushuntiring.
4. Haqiqiy xavfsizlik backend siyosatlarida ta’minlanishini hujjatlashtiring.

**Natija:** moderator jarayonining frontend namunasi.

### 4. Til va matn sifatini tekshirish
**Vaqt:** 30 daqiqa.
1. Forma yorliqlarini qoraqalpoqcha, o‘zbekcha va inglizcha yozing.
2. Atamalar barcha sahifalarda bir xil ishlatilishini tekshiring.
3. Qoraqalpoqcha matnlarni imkon bo‘lsa tilni yaxshi biladigan inson bilan ko‘rib chiqing.
4. Ruscha tarjimani ham saqlang.

**Natija:** forma barcha to‘rt til lug‘atida bir xil kalitlar bilan ishlaydi.

### 5. Backend qarori uchun qisqa o‘rganish
**Vaqt:** 45 daqiqa.
1. Supabase Auth, Database, Storage va Row Level Security tushunchalarini o‘rganing.
2. Foydalanuvchi faqat o‘z postlarini tahrirlashi kerakligini belgilang.
3. Moderator huquqlarini oddiy foydalanuvchidan ajrating.
4. Ulanishdan oldin texnik qaror va maxfiylik talablarini yozing.

**Natija:** Supabase’ni sinov loyihasida boshlash uchun asoslangan qaror; real foydalanuvchi ma’lumotlari ulanmaydi.

## Muhim qoidalar

- Mavjud HTML/CSS/JavaScript arxitekturasi saqlanadi.
- Barcha yangi o‘zgarishlar home-page-2-foundation branch’ida qilinadi.
- main branch’iga foydalanuvchi roziligisiz merge qilinmaydi.
- Campus-first ustuvorligi saqlanadi.
- Qoraqalpoqcha, o‘zbekcha va inglizcha asosiy tillar; ruscha qo‘shimcha til sifatida saqlanadi.
- Demo forma serverga ma’lumot yubormaydi.
- Tekshirilmagan talaba, universitet yoki tadbir ma’lumotlari uydirilmaydi.


## 2026-yil 14–20-dekabr: haftalik ko‘rib chiqish

### GitHub tekshiruvi

- 7–13-dekabr oralig‘ida oldingi ko‘rib chiqishda yangi kod commitlari qayd etilmagani tasdiqlangan; shu sababli o‘sha davr rejadagi vazifalar bajarilgan deb hisoblanmadi.
- 20-dekabrda Campus uchun demo post formasi qo‘shildi: sarlavha, kategoriya va tavsif maydonlari mavjud.
- Forma bo‘sh maydonlarni tekshiradi va demo natijani ko‘rsatadi. Hech qanday server so‘rovi, ma’lumot saqlash yoki post nashri yo‘q.
- Yangi forma kaa, uz, en va ru tarjima lug‘atlariga kiritildi.
- HTML, JavaScript va CSS o‘zgarishlari alohida `home-page-2-foundation` branch’iga yozildi; main o‘zgarmadi.

### Qisqa baho

Campus endi post yuborish jarayonini ko‘rsatadigan frontend demo bilan boyidi. Bu foydalanuvchi tajribasini sinashga yordam beradi, ammo haqiqiy postlar, login va moderator tekshiruvi hali backend talab qiladi. Brauzer va haqiqiy qurilmalarda qo‘lda sinov bajarilgani tasdiqlanmagan; kod o‘zgarishlari GitHub’da saqlangan, ammo vizual QA alohida bajarilishi kerak.

### 2026-yil 21–27-dekabr: keyingi hafta rejasi

1. **Forma sinovi (21-dekabr, 30 daqiqa):** Campus sahifasini Live Server’da ochish; bo‘sh sarlavha, bo‘sh tavsif va to‘liq forma holatlarini tekshirish; xato xabari va fokus to‘g‘ri ko‘chishini ko‘rish.
2. **Mobil ko‘rinish (22-dekabr, 30 daqiqa):** 360px va 390px kenglikda forma, tugma va menyuni tekshirish; gorizontal scroll yoki kesilgan matn bo‘lsa CSS’ni tuzatish.
3. **Uch til sifati (23-dekabr, 30 daqiqa):** kaa, uz, en tilida forma yorliqlari va xabarlarini ko‘rish; ruscha lug‘atni saqlash; qoraqalpoqcha matnni imkon bo‘lsa til biluvchiga tekshirtirish.
4. **Post ma’lumot modelini aniqlashtirish (24–25-dekabr, 45 daqiqa):** title, body, category, language, author_id, status, created_at maydonlarini hujjatda ko‘rib chiqish; shaxsiy telefon va hujjatlarni majburiy maydon qilmaslik.
5. **Backend qaror hujjati (26–27-dekabr, 45 daqiqa):** Supabase Auth, Database, Storage va RLS vazifalarini sodda jadvalga tushirish; loyiha yaratish yoki kalitlarni frontendga qo‘shmasdan, avval xavfsizlik rejasini tayyorlash.

### Tayyorlik mezonlari

- Forma bo‘sh maydonlarda tushunarli xabar beradi.
- Muvaffaqiyat xabari demo ekanini va ma’lumot saqlanmaganini aniq aytadi.
- Telefon ekranida forma kesilmaydi.
- Qoraqalpoqcha, o‘zbekcha va inglizcha matnlar mavjud; ruscha ham saqlanadi.
- Backendga ulashdan oldin post va moderatsiya huquqlari hujjatlashtiriladi.

Barcha ishlar mavjud HTML/CSS/JavaScript arxitekturasida va alohida branch’da davom etadi. Main’ga foydalanuvchi roziligisiz merge qilinmaydi.
