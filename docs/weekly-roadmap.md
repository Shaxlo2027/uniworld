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
