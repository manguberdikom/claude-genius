---
type: project
---

# `run_tests.py --qadam` sinf nomini jim tashlab yuboradi

2026-11-27 da ikki aktyorda takrorlandi. `--qadam` pozitsion argumentni
fayl yo'li deb o'qiydi (`relative_to` + `os.path.exists`). Sinf nomi
(`--qadam FooTest`) yo'l emas, shuning uchun u ogohlantirishsiz tashlanadi
va reja faqat commit qilinmagan o'zgarishdan tuziladi. Natijada boshqa
aktyorning o'zgargan testi yurdi, so'ralgan sinf esa yurmadi.
Ishchi daraxtda test resursi (`src/test/resources/...`) o'zgargan bo'lsa,
`--qadam` ham "butun vazifa" ni tanlaydi va tor qadam bo'lmaydi.

## Qanday qo'llash

- `--qadam` ga test faylining yo'lini ber (`src/test/java/.../FooTest.java`),
  sinf nomini emas. Chiqishdagi `Reja:` qatorida so'ralgan sinf borligini tekshir.
- Taklif (`tools/` ga hali kiritilmagan): mavjud bo'lmagan argumentni sinf
  nomi deb test sinflari orasidan izlash, topilmasa ogohlantirish chiqarish.
- Qizil test bosqichida tor yurish kerak bo'lsa, test resursi o'zgarishini
  keyinroq qil yoki uni alohida yurishda tekshir.
