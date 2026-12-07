---
type: feedback
---
# Kutubxonada yordamchi xato enumini o'zi tashlamaydi: xatoni chaqiruvchi beradi

- Belgi: yangi yordamchi sinf (`support`, `update` kabi quyi paketda) `error` paketidagi
  enumni tashlasa, paketlar siklini taqiqlaydigan ArchUnit testi (`slices()` ... cycle-free)
  yiqiladi: `error` paketi o'zi allaqachon yordamchi paketlarga tayanadi.
- Sabab: `quyi paket -> error -> quyi paket`. Yordamchi sinf ham, DTO ichidagi metod ham
  shu yo'lga kiradi.
- Qoida: yordamchi xatoni parametr sifatida oladi (`of(..., CommonError invalid)`),
  chaqiruvchi servis o'z enumini beradi. Kutubxonadagi boshqa yordamchilar ham xatoni shunday
  oladi; yangisi shu idiomga ergashadi. DTO faqat qiymat beradi, tekshiruv va xato chaqiruvchida.
- Tasdiq: 2026-12-07, yangi yordamchi `error` enumini tashlagani uchun sikl testi yiqildi.
