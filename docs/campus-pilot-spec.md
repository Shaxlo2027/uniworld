# Campus pilot — ma’lumot modeli va moderatsiya

**Versiya:** 0.1  
**Holat:** ishlab chiqish uchun taklif; jonli xizmat emas.  
**Yo‘nalish:** avval Nukusdagi talabalar uchun Campus pilotini tayyorlash.

## 1. Maqsad va chegaralar

Campus talabalar loyihalari, tekshirilgan kampus tadbirlari va talabalar guruhlari haqida foydali ma’lumot almashish uchun mo‘ljallanadi. UniWorld mustaqil platforma; u universitetning rasmiy sayti yoki rasmiy vakili sifatida ko‘rsatilmaydi.

Birinchi bosqichda faqat quyidagi uch turdagi material ko‘zda tutiladi:

- **Loyiha:** talaba yoki jamoa yaratgan loyiha, muammo, yechim va hozirgi bosqich.
- **Tadbir:** tashkilotchi, sana, vaqt, joy va rasmiy manbaga ega e’lon.
- **Talabalar guruhi:** maqsadi va qo‘shilish shartlari aniq bo‘lgan guruh.

Bu hujjat ma’lumotlarni keyinchalik backendga to‘g‘ri joylashtirish uchun yozildi. Hozirgi statik sahifa postlarni qabul qilmaydi.

## 2. Umumiy post maydonlari

| Maydon | Maqsadi | Talab |
|---|---|---|
| `id` | Har bir postning noyob identifikatori | Majburiy |
| `type` | `project`, `event` yoki `community` | Majburiy |
| `title` | Post sarlavhasi | Majburiy |
| `summary` | Qisqa mazmun | Majburiy |
| `body` | Batafsil tavsif | Majburiy |
| `language` | Asl matn tili: `kaa`, `uz` yoki `en` | Majburiy |
| `author_id` | Ichki foydalanuvchi identifikatori | Login yoqilgach |
| `status` | Moderatsiya holati | Majburiy |
| `created_at` | Yaratilgan vaqt | Avtomatik |
| `updated_at` | Oxirgi tahrir vaqti | Avtomatik |
| `source_url` | Rasmiy manba yoki tasdiqlovchi havola | Zarur bo‘lsa |
| `image_url` | Ixtiyoriy rasm manzili | Ixtiyoriy |
| `image_alt` | Rasmni ko‘rmaydigan foydalanuvchilar uchun tavsif | Rasm bo‘lsa |
| `reviewed_by`, `reviewed_at` | Kim va qachon tekshirgan | Tasdiqlashda |

Muallifning ommaga ko‘rinadigan nomi akkaunt profilidan olinadi. Avatar ixtiyoriy; surat yuklamagan foydalanuvchiga ism bosh harflaridan avatar ko‘rsatish mumkin. Telefon raqami va elektron pochta ommaviy postda ko‘rsatilmaydi.

## 3. Turga xos maydonlar

### Loyiha
- Muammo va taklif etilayotgan yechim.
- Jamoa nomi yoki a’zolar roli (faqat rozilik bilan).
- Loyiha bosqichi: g‘oya, ishlab chiqilmoqda yoki namoyishga tayyor.
- Demo yoki GitHub havolasi — ixtiyoriy.

### Tadbir
- Tashkilotchi nomi.
- Boshlanish va tugash sanasi-vaqti; vaqt mintaqasi aniq ko‘rsatiladi.
- Manzil yoki onlayn qatnashish havolasi.
- Ro‘yxatdan o‘tish havolasi — mavjud bo‘lsa.
- Rasmiy e’lon manbasi.

### Talabalar guruhi
- Guruh maqsadi va faoliyat yo‘nalishi.
- Kimlar qo‘shilishi mumkinligi.
- Ochiq aloqa kanali — faqat guruh egasi rozilik bergan bo‘lsa.
- Shaxsiy telefon raqami yoki shaxsiy yozishmalar ommaga chiqarilmaydi.

## 4. Moderatsiya jarayoni

Post holatlari:

1. `draft` — muallif tayyorlayapti; ommaga ko‘rinmaydi.
2. `pending` — tekshiruvga yuborilgan; ommaga ko‘rinmaydi.
3. `approved` — moderator tasdiqlagan; ommaga ko‘rinadi.
4. `rejected` — rad etilgan; ommaga ko‘rinmaydi. Imkon bo‘lsa, sabab muallifga ko‘rsatiladi.
5. `archived` — eskirgan yoki faol bo‘lmagan; ommaga ko‘rinmaydi.

Tavsiya etilgan oqim: muallif yuboradi → moderator tekshiradi → tasdiqlaydi yoki rad etadi. Tasdiqlangan post mazmuni keyin o‘zgartirilsa, qayta tekshiruvga yuboriladi.

Moderator quyidagilarni tekshiradi:

- sarlavha va mazmun bir-biriga mosmi;
- tadbirning sanasi, tashkilotchisi va rasmiy manbasi tekshirilganmi;
- muallif materialni joylashtirish huquqiga egami;
- shaxsiy yoki maxfiy ma’lumotlar oshkor qilinmaganmi;
- haqorat, spam, firibgarlik, taqlid yoki zararli havola yo‘qmi.

Foydalanuvchilar kelajakda shubhali post haqida shikoyat yubora olishi kerak. Shikoyatning o‘zi postni avtomatik ravishda o‘chirmaydi; moderator tekshiradi.

## 5. Til siyosati

- Asosiy interfeys tillari: qoraqalpoqcha (`kaa`), o‘zbekcha (`uz`) va inglizcha (`en`).
- Hozirgi loyihadagi ruscha (`ru`) interfeys ham saqlanadi.
- Har bir postning asl tili saqlanadi.
- Tarjima mavjud bo‘lmasa, asl matn tilini aniq ko‘rsatish kerak.
- Avtomatik tarjima inson tekshiruvisiz rasmiy yoki muhim ma’lumot sifatida ko‘rsatilmasin.

## 6. Maxfiylik va texnik xavfsizlik

- Ommaga faqat `approved` postlar ko‘rinadi.
- Foydalanuvchi faqat o‘zining ruxsat etilgan postlarini tahrirlaydi.
- Moderator huquqi oddiy foydalanuvchidan alohida bo‘ladi.
- Baza siyosatlari server tomonida ham tekshiriladi; faqat frontenddagi yashirish yetarli emas.
- Maxfiy API kalitlari HTML yoki JavaScript fayllariga yozilmaydi.
- Rasm yuklash yoqilganda fayl turi, hajmi va ruxsat etilgan formatlar tekshiriladi.
- Avatar majburiy emas.
- Foydalanuvchining shaxsiy ma’lumotlarini yig‘ish minimum darajada bo‘ladi.

## 7. Birinchi pilot uchun tavsiya

Avval kichik, taklif asosidagi talabalar guruhida sinash ma’qul. Dastlab loyiha tavsiflari va rasmiy manbasi mavjud tadbir e’lonlarini tekshirish osonroq. Ommaviy ro‘yxatdan o‘tish va izohlarni keyingi bosqichga qoldirish mumkin.

Pilot davomida quyidagilar kuzatiladi:

- yuborilgan va tasdiqlangan materiallar soni;
- tekshiruvga ketgan vaqt;
- rad etish sabablari;
- foydalanuvchi kerakli bo‘limni topa olishi;
- telefon ekranida foydalanish qulayligi.

Raqamlar oldindan maqsad sifatida belgilanmasin; dastlabki sinov natijalaridan keyin real mezon tanlanadi.

## 8. Hozircha pilot doirasiga kirmaydi

- jonli izohlar va shaxsiy xabarlar;
- ommaviy foydalanuvchi profillari;
- avtomatik AI moderatsiyasi;
- AI yordamchining jonli javoblari;
- tekshirilmagan grant yoki tadbir katalogi.

Bu funksiyalar uchun alohida backend, xavfsizlik tekshiruvi va moderatsiya jarayoni kerak.
