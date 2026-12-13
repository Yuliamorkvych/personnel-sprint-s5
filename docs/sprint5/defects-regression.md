# Дефекти після регресії — спринт 5 (трекер + новий регресійний дефект)

> «Персонал+» · Команда E (ФБ-45) · Артефакт **Інженера з тестування** (Морквич Юлія); статуси затверджує Керівник тестування (Вилінська Злата)
> Трекер команди — таблиця з полями шаблону (як у С3–С4; GitHub Issues команда не використовує). Нумерація продовжується: BUG-001…006 — demo (С3), BUG-007…012 — модуль v1 (С4), **BUG-013** — регресія v2 (С5).
> Шкали Severity / Priority — як у спринті 3: Blocker / Critical / Major / Normal / Minor / Trivial; P1 блокує виконання кейсів, P2 блокує поточний кейс або кілька, P3 — решта.

## 1. Трекер: статуси після перевірки на версії 2 (13.12.2026)

| ID | Назва | Джерело | Вимога | Severity | Priority | Статус до | Перевірка на v2 (13.12.2026, Морквич Юлія) | Статус після |
|---|---|---|---|---|---|---|---|---|
| BUG-001 | Пароль приймається без спецсимволу / великої літери / коротший за 8 | Demo, С3 (TC-005) | GUI-50 | Major | P2 | Open | Відтворюється 13.12.2026: прийнято «Test1!a», «Teampass1», «teampass1!»; demo перевіряє лише ≥7 символів | **Open** |
| BUG-002 | Текст помилки входу «Invalid credentials» замість GUI-20 | Demo, С3 (TC-002) | GUI-20 | Minor | P3 | Open | Відтворюється 13.12.2026: «Invalid credentials» | **Open** |
| BUG-003 | Немає поля і валідації РНОКПП | Demo, С3 (TC-007, TC-008) | F-50 | Major | P2 | Open | Відтворюється 13.12.2026: поля немає на формі й у 10 вкладках профілю | **Open** |
| BUG-004 | Часткові дні дрібніші за крок 0,5 дня («Specify Time») | Demo, С3 (TC-019) | F-70 | Minor | P3 | Open | Відтворюється 13.12.2026: Specify Time 09:00–17:00 з кроком у хвилини | **Open** |
| BUG-005 | Немає нагадування керівнику про заявку Pending > 24 год | Demo, С3 (TC-014) | F-90 | Normal | P3 | Open | Відтворюється 13.12.2026: «My Actions» показує табелі, самооцінку й кандидатів, але жодного нагадування про заявки на відпустку | **Open** |
| BUG-006 | Активна вакансія публікується на публічній jobs.html і в RSS | Demo, С3 (TC-017) | F-130 | Normal | P2 | Open | Відтворюється 13.12.2026: «QA Engineer (Team E)» видно без входу | **Open** |
| BUG-007 | accrued не обмежує нарахування 24 днями | Модуль v1, С4 (LeaveCalculatorTest) | BL-10 | Major | P2 | Fixed | accruedIsTwoPerMonthCappedAt24 [13]→24, [100]→24: тест проходить | **Closed (verified)** |
| BUG-008 | durationDays не враховує останній день | Модуль v1, С4 (LeaveCalculatorTest) | BL-30 | Major | P2 | Fixed | durationWithinWorkWeek, durationSkipsWeekends: тести проходять | **Closed (verified)** |
| BUG-009 | net рахує військовий збір від суми після ПДФО | Модуль v1, С4 (PayrollCalculatorTest) | BL-50 | Major | P2 | Fixed | netIsGrossTimes077 ×3, netRoundsHalfUp: тести проходять (7700.00; 77.39) | **Closed (verified)** |
| BUG-010 | hourlyRate округлює DOWN замість HALF_UP | Модуль v1, С4 (PayrollCalculatorTest) | BL-60 | Minor | P3 | Fixed | hourlyRateIsMonthlyDividedBy168[25000.00] падає: очікувалось 148.81, отримано 148.80 — той самий фактичний результат | **Reopened** |
| BUG-011 | isValidTaxId приймає РНОКПП коротший за 10 цифр | Модуль v1, С4 (EmployeeValidatorTest) | BL-80 | Major | P2 | Fixed | taxIdExactlyTenDigits, validateAllWrongReturnsAllCodes: тести проходять | **Closed (verified)** |
| BUG-012 | isOldEnough рахує лише рік, а не повні роки | Модуль v1, С4 (EmployeeValidatorTest) | BL-80 | Major | P2 | Fixed | minimumAgeSixteenOnHireDate [3], [5] падають: expected false, but was true — той самий фактичний результат | **Reopened** |
| BUG-013 | Регресія v2: canRequest відхиляє заявку, що дорівнює балансу | Регресія v2 (LeaveCalculatorTest; у v1 проходив) | BL-40 | Major | P2 | — | canRequestBoundaries[1] (баланс 5, тривалість 5): v1 Passed, v2 Failed — expected true, but was false | **New** |

**Правила, за якими змінено статуси.** Статус змінювали лише після реального перевиконання кроків, з датою і виконавцем.
- Модуль: розробники передали v2 для всіх шести дефектів (Fixed). Ті, чиї тести-свідки проходять, → Verified → Closed. Ті, де фактичний результат той самий, → Reopened.
- Demo: виправлення ніхто не заявляв, тож усі шість лишаються Open з коментарем «підтверджено на v2, 13.12.2026». Скриншоти — `attachments/BUG-00N-v2-*.png`.

**Зведення:** Closed (verified) — 4 · Reopened — 2 · Open — 6 · New — 1. Відкритих разом 9, з них Blocker/Critical — 0.

## 2. Коментарі до Reopened (фактичний результат на v2)

- **BUG-010 → Reopened (13.12.2026, Морквич Ю.).** `PayrollCalculatorTest.hourlyRateIsMonthlyDividedBy168[25000.00, 148.81]`: «очікувалось 148.81, отримано 148.80» — те саме, що на v1. У v2 `hourlyRate` не змінено, досі `RoundingMode.DOWN`.
- **BUG-012 → Reopened (13.12.2026, Морквич Ю.).** `EmployeeValidatorTest.minimumAgeSixteenOnHireDate` [2010-09-16, 2026-09-15, false] і [2008-02-29, 2024-02-28, false]: «expected: <false> but was: <true>» — те саме, що на v1. Вік досі рахується лише за роком.
- Вкладення: `attachments/BUG-010-012-reopened.txt`; повні звіти — `surefire-v2/`.

## 3. Уточнення до відкритих дефектів demo і дослідницька перевірка

- **S-20 — таймаут сесії (дослідницька перевірка, дефекту немає):** 13.12.2026 о 13:09 виконано вхід, після чого 31 хв не було жодних дій. О 13:40 відкриття PIM перенаправило на /auth/login: сесію завершено (attachments/S-20-v2-after31min.png). Дефекту немає. Проте разова перевірка не встановлює точного порогу 30 хв: сесія могла завершитися й раніше. Тому кейсу немає, S-20 лишається «не покрито» з рекомендацією TC-021.

- **BUG-001:** demo 5.9.1 приймає і 7-символьний пароль «Test1!a». Повідомлення «Should have at least 7 characters» з'являється лише для 6 символів (`attachments/BUG-001-v2-3.png`). SRS 1.1 вимагає 8–64. У журналі С3 рядок (1) TC-005 не було позначено як невдалий; виправляємо фактичний результат у звіті. Регресією це не вважаємо, бо немає доказу, що 5.9 його відхиляла.
- **BUG-005:** «My Actions» показує «Timesheet to Approve», «Pending Self Review», «Candidate to Interview», але жодного нагадування про заявки на відпустку. Умову «понад 24 год» на спільному demo в межах одного дня відтворити неможливо, бо дані скидаються. Тому статус Open (підтверджено частково), а в рекомендаціях — перевірка на резерві.

---

## BUG-013 — Регресія v2: LeaveCalculator.canRequest відхиляє заявку, тривалість якої дорівнює балансу

- **Severity:** Major · **Priority:** P2 · **Status:** New · мітка: module, **регресія v2**
- **Linked:** тест `LeaveCalculatorTest.canRequestBoundaries` [1] (`5, 5, true`); вимога **BL-40**; user story US-05 («тривалість = баланс — дозволено»)
- **Результат того ж тесту на v1:** **Passed** (`surefire-v1/TEST-ua.kpi.tzyapz.personal.LeaveCalculatorTest.xml` — без `<failure>`). На v2 — **Failed**. Перехід Passed → Failed.
- **Description:** BL-40 (SRS 1.1): `canRequest(balance, duration)` повертає true лише якщо 1 ≤ duration ≤ balance. У v2 умову змінено на `remaining = balance − duration; return duration >= 1 && remaining > 0`. Тому межовий випадок duration = balance (remaining = 0) відхиляється. Інші 6 запусків параметризованого тесту проходять, отже зламано лише межу.
  **Обґрунтування Severity (Major):** важлива функція працює неправильно. Працівник не може подати заявку на всі дні, що залишились, хоча US-05 це прямо дозволяє. Наприкінці року це стосується всіх, хто бере залишок відпустки повністю.
  **Обґрунтування Priority (P2):** блокує граничний кейс BL-40 і пов'язаний сценарій «заявка на весь залишок». Виправити до релізу. Не P1, бо інші кейси виконуються.
- **Steps to reproduce:**
  1. Узяти модуль `code/modules/personal/v2` (personal-module 2.0.0) без змін; JDK 17+, Maven 3.9.
  2. Скопіювати тести спринта 4 у `src/test/java/ua/kpi/tzyapz/personal/`.
  3. Виконати `mvn test -Dtest=LeaveCalculatorTest` (або викликати `new LeaveCalculator().canRequest(5, 5)`).
- **Actual result:** `canRequest(5, 5) = false` — `canRequestBoundaries[1] … expected: <true> but was: <false>`.
- **Expected result:** `canRequest(5, 5) = true` (duration = balance допустимо за BL-40); `canRequest(5, 6) = false` — без змін.
- **Environment:** модуль personal v2 (2.0.0); OpenJDK 21 (release 17); Maven 3.9; JUnit 5.10.2; команда `mvn test -DexcludedGroups=none`.
- **Attachments:** `attachments/BUG-013-1.txt` (фрагменти Surefire v1 і v2).
- **Reporter:** Морквич Юлія (Інженер з тестування) · **Date:** 13.12.2026 · **Рецензент:** Безугла Аліна ✅ 13.12.2026
