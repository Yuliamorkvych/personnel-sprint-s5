# Персонал+ — модуль бізнес-логіки, версія 2.0.0

Maven-проєкт продукту П3 «Персонал+» (пакет `ua.kpi.tzyapz.personal`). Версія 2.0.0 — оновлення
модуля за результатами тестування версії 1.0.0 (зміни у `LeaveCalculator`, `PayrollCalculator`,
`EmployeeValidator`; інтерфейс класів не змінився). Реалізує правила розділу 5
«Вимоги до бізнес-логіки модуля» специфікації `SRS_03_Персонал_плюс.html`.

## Як зібрати і запустити тести

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)   # macOS; на Windows/Linux вкажіть шлях до JDK 17
mvn -q -B test
```

Звіти Surefire з'являються у `target/surefire-reports/`. Тести, написані для версії 1.0.0,
переносяться без змін: скопіюйте їх у `src/test/java/ua/kpi/tzyapz/personal/` і запустіть регресію.

## Що всередині

| Клас | Методи | Правила SRS |
|---|---|---|
| `LeaveCalculator` | `accrued(monthsWorked)`, `carryOver(unused)`, `durationDays(start, end)`, `canRequest(balance, duration)` | BL-10, BL-20, BL-30, BL-40 |
| `PayrollCalculator` | `net(gross)`, `hourlyRate(monthly)`, `overtimePay(monthly, hours)` | BL-50, BL-60, BL-70 |
| `EmployeeValidator` | `isValidEmail(email)`, `isValidTaxId(taxId)`, `isHireDateValid(hireDate, today)`, `isOldEnough(birthDate, hireDate)`, `validate(...)` | BL-80 |

Угоди: дати — `java.time.LocalDate`; гроші — `java.math.BigDecimal` з округленням `HALF_UP`
до 2 знаків; параметри (ставки податків, норма годин, ліміти днів) — публічні константи класів.
Некоректні аргументи (від'ємні суми, відсутні дати, початок пізніше за кінець) —
`IllegalArgumentException`.
