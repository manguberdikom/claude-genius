---
type: project
---

# `run_tests.py` teg bilan ajratilgan `integrationTest` ni tanlamaydi

2026-11-27 da aniqlandi. `test_task` Gradle vazifasini source set papkasidan
oladi (`src/integration-test/java` -> `integrationTest`). Ba'zi repoda IT
sinflari `src/test/java` da turadi va alohida `integrationTest` vazifasi o'sha
`test` source set ini `useJUnitPlatform { includeTags("integration") }` bilan
yurgizadi, `test` esa shu tegni chiqarib tashlaydi.

Natija: `--diff` va `--qadam <ITSinfi>` IT sinfini `:test --tests` ga beradi,
u teg filtri bilan hech narsa yurgizmaydi. `guard.py` xom
`gradlew integrationTest --tests ...` ni ham to'sadi (`GRADLE_TEST_TASK`
`\w+Test` ni ushlaydi). IT ni yurgizishning yagona yo'li har safar
foydalanuvchining `!` buyrug'i bo'ladi.

## Qanday qo'llash

- Bunday repoda IT o'zgarsa `run_tests.py` yashili IT yurganini bildirmaydi:
  chiqishda IT sinflari yurgani ko'rinmasa, faqat `compileTestJava` tekshirilgan.
- Taklif (`tools/` ga hali kiritilmagan): `run_tests.py --it`. Build skriptida
  `includeTags` li `Test` vazifasini topib, IT sinflarini (yoki `@Tag` bilan
  belgilangan sinflarni) o'sha vazifaga `--tests` bilan bersin.
