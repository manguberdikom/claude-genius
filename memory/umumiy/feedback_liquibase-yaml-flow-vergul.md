---
type: feedback
---
# Liquibase YAML flow-mapping ichidagi `NUMERIC(p,s)` vergul bilan bo'linadi

`- column: {name: amount, type: NUMERIC(7,2)}` qatorida flow-mapping (`{...}`) vergulni
ajratuvchi deb o'qiydi: `type` qiymati `NUMERIC(7` bo'ladi, `2)` esa qiymatsiz kalit.
Liquibase changelog ni parse qilolmaydi (`ChangeLogParseException ... Unexpected node: 2)`),
servis startda Liquibase da yiqiladi. Blok uslubida (`type: NUMERIC(7,2)` alohida qatorda)
muammo yo'q, faqat `{...}` ichida.

Tuzatish: qiymatni qo'shtirnoqqa olish, `type: "NUMERIC(7,2)"`. Changeset hech qayerda
qo'llanmagan bo'lsa (parse bo'lmagani uchun qo'llanib ham bo'lmaydi), checksum muammosi yo'q.

**Why:** ko'chirilgan (yangi) servisda unit testlar yashil edi, compile va ArchUnit ham
toza; changelog ni hech qaysi unit test parse qilmaydi. Xato birinchi integration test
yurganda chiqdi, ikki servisda to'rt qator.

**How to apply:** yangi yoki ko'chirilgan changelog bo'lsa, "tayyor" deyishdan oldin
butun `db/**/*.yaml` ni YAML parser bilan o'qib, qiymatsiz kalit (`2)` kabi) qidir yoki
bitta IT / Liquibase `validate` ni yurgiz. Grep: `\{[^}]*\w+\(\d+,\s*\d+\)` qo'shtirnoqsiz.
Bog'liq: yangi servisda kontekst ko'tarilishini unit testlar isbotlamaydi
(`feedback_yangi-servis-kontekst-smoke.md`).
