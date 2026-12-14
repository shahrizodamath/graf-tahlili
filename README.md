# Graf tahlilchisi

Diplom ishining amaliy qismi: **"Graflarda markaziylik ko'rsatkichlari va ularning ijtimoiy tarmoqlarni tahlil qilishdagi tatbiqlari"**.

## Imkoniyatlar

- To'rtta markaziylik ko'rsatkichi: Degree (daraja), Betweenness (oraliqlik), Closeness (yaqinlik), Eigenvector (xos vektor).
- Har bir ko'rsatkich bo'yicha yetakchi tugun yirik kartochkada ko'rsatiladi, grafda esa bu tugunlar alohida ranglarda bo'yaladi.
- Bir nechta tugunni tanlab o'chirish: graf qayta quriladi, yetakchilar va statistika qayta hisoblanadi.
- Ma'lumot manbalari: tayyor graflar, CSV, TXT (700 tugungacha). Fayllar brauzerning o'zida qayta ishlanadi va hech qayerga yuborilmaydi.

## Ishlatish

1. "Ma'lumot manbai" bo'limida tayyor grafni tanlang yoki CSV/TXT fayl yuklang.
2. Yuqoridagi kartochkalarda yetakchilarni ko'ring.
3. Jadvaldan yoki graf ustidan tugunlarni bosib tanlang, "Tanlanganlarni o'chirish" tugmasini bosing va natijani asl graf bilan solishtiring. "Asl grafni tiklash" boshlang'ich holatga qaytaradi.

## Fayl formati

Har qatorda bitta qirra: ikkita tugun nomi (bo'shliq, vergul yoki nuqtali vergul bilan ajratilgan). `#` bilan boshlangan qatorlar o'tkazib yuboriladi, shuning uchun SNAP fayllari (arxivdan chiqarilgan holda) to'g'ridan-to'g'ri yaraydi. Graf yo'nalishsiz deb hisoblanadi. Tugunlar 700 tadan ko'p bo'lsa, eng ko'p bog'langan 700 tasi olinadi.

## Formulalar (n — tugunlar soni)

| Ko'rsatkich | Ta'rif |
|---|---|
| Degree | deg(v) / (n − 1) |
| Betweenness | Σ σ_st(v) / σ_st, Brandes algoritmi, (n − 1)(n − 2)/2 ga normallangan |
| Closeness | (n − 1) / Σ d(v, u); uzilgan graflarda Wasserman–Faust tuzatmasi bilan |
| Eigenvector | Ax = λx, eng katta λ ga mos vektor (daraja iteratsiyasi usuli) |

## Texnologiyalar va cheklovlar

HTML, CSS, JavaScript va Canvas; joylashtirish va masshtab uchun D3.js v7.8.5 (cdnjs dan yuklanadi, internet kerak). Qirralarning yo'nalishi va og'irligi hisobga olinmaydi.
