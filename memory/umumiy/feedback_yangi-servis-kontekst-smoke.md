---
type: feedback
---
# Yangi servisda Spring konteyner ko'tarilishini unit testlar isbotlamaydi

Yangi servis va uning client moduli bitta repoda (composite build, `implementation`
bog'liqlik) bo'lsa, servisning `@ComponentScan` i client paketini ham skanerlaydi:
client autokonfiguratsiyasining ichki `@Configuration` i va `@ConfigurationProperties`
sinfi skanerga tushib, yo'q beanni so'raydi. `AutoConfigurationExcludeFilter` faqat
tashqi autokonfiguratsiya sinfini chiqaradi, ichki sinfni emas. Natija: servis
ishga tushmaydi (prodda ham), lekin unit va slice testlar yashil qoladi, chunki
ular butun kontekstni ko'tarmaydi.

- Servis ildiz paketida client paketini skandan REGEX filtri bilan chiqar va
  `@ConfigurationPropertiesScan` ni servisning o'z konfiguratsiya paketiga cheklab ber.
- Integration testlar hech qachon haqiqiy bazada yurmagan bo'lsa, ularda ham
  test nuqsonlari to'planadi (sxemasiz `to_regclass`, noto'g'ri FK nomi, qoldiq
  qatorlar): ilk marta yurganda ko'pi yiqiladi.
- Qoida: yangi servisning birinchi to'lqinida bitta `@SpringBootTest` smoke
  integration testi yoziladi va o'sha to'lqin oxirida yurgiziladi. Hamma IT ni
  eng oxirga qoldirish start xatosini ko'p to'lqin keyin ochadi.
- Bazadagi tez seed (`@Transactional` test) planner statistikasini yangilamaydi:
  katta seeddan keyin vaqt o'lchanadigan testda `ANALYZE` kerak, aks holda
  planner 1 qator deb baholab yomon plan tanlaydi va test soxta yiqiladi.
- Entity `IDENTITY` id bilan Hibernate INSERT ni batchlamaydi: 20 000 qator
  ~40 000 yakka round-trip (0.5-1 ms) beradi. Vaqt mezoni qo'yishdan oldin shuni hisobla.
