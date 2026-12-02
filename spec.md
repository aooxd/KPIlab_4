# Специфікація: процес оформлення видачі примірника (UC-04), машина станів

Базується на Завданні 2 (UC-04 «Оформити видачу примірника читачу», сценарії SC-01…SC-09, вимоги FR-01…FR-14) і Завданні 3 (sequence-діаграми `sc-01…sc-09`, учасники Бібліотекар, LoanUI, LoanService, ReaderRepository, CatalogRepository, LoanRepository, LoanPolicy). Процес описано однією формою, машиною станів у Mermaid `stateDiagram-v2`: вихідний код лежить у `diagrams/process.mmd`, рендер у `diagrams/process.svg`.

## 1. Процес і зв'язок з UC-04

Процес деталізує UC-04 від введення email читача до одного з кінцевих результатів: видача оформлена, видачу відхилено, читача не знайдено або результат запису невідомий. Він об'єднує всі дев'ять сценаріїв:

| Сценарій | Шлях у процесі |
|---|---|
| SC-01 | FindReader → PickCopy → Submitted → fork/join → verdict (порушень немає) → dueKind (термін не задано) → Inserting → Issued |
| SC-02 | те саме, але dueKind іде гілкою «термін задано і допустимий» |
| SC-03 | PickCopy: вибір вільного примірника, далі як SC-01 |
| SC-04 | verdict, гілка 1 (busy = true) → Refused |
| SC-05 | found, гілка null → ReaderNotFound |
| SC-06 | verdict, гілки 2 і 3 → Refused |
| SC-07 | verdict, гілка 4 → Refused |
| SC-08 | Inserting → DuplicateOpenLoanError → Refused |
| SC-09 | verdict: порядок гілок 1→4 задає пріоритет FR-14 |

## 2. Яку форму обрано і чому

Обрано **машину станів**, а не activity і не BPMN:
- Процес керується подіями й відповідями (`Reader` або `null`, `Loan` або `DuplicateOpenLoanError`, таймаут), а не передачею роботи між ролями. Перехід «стан → стан за подією» передає це прямо.
- `stateDiagram-v2` має `<<choice>>` для розгалужень і `<<fork>>`/`<<join>>` для паралельних гілок. У Mermaid `flowchart` справжніх fork/join немає.
- BPMN 2.0 XML гірше читається в PR і потребує Camunda або bpmn.io для рендеру. Для одного сервісу з однією зовнішньою залежністю (БД) пули й message flow дали б мало.
- Діаграма рендериться безпосередньо на GitHub.

## 3. Ролі й учасники

Процес описано з погляду **LoanService**, який керує ходом UC. Решта учасників ті самі, що в Завданні 3.

| Учасник | Роль у процесі |
|---|---|
| Бібліотекар | запускає процес (email), обирає примірник, підтверджує видачу |
| LoanUI | передає команди бібліотекаря в LoanService і показує результат |
| LoanService | веде процес, виконує перевірки й вирішує, видавати чи відмовити |
| ReaderRepository | відповідає на `findByEmail` |
| LoanRepository | відповідає на `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans`, `insertLoan` |
| LoanPolicy | відповідає на `getPolicy` |

## 4. Кроки, розгалуження, паралельні гілки

1. **FindReader.** UI надсилає `findReader(email)`, LoanService запитує `findByEmail`.
2. **Розгалуження `found`:** відповідь `null` веде до `ReaderNotFound` (кінець, FR-02, FR-12); відповідь `Reader` веде до `PickCopy`.
3. **PickCopy.** Бібліотекар обирає вільний примірник і підтверджує. UI надсилає `submitLoan(reader_id, copy_id, requestedDueDate)`.
4. **Паралельні гілки `fork1` → `join1`.** Чотири незалежні запити виконуються одночасно: `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans`, `getPolicy`. `join1` чекає всіх чотирьох.
5. **Розгалуження `verdict`** (пріоритет FR-14, перша спрацьована гілка виграє): 1) примірник зайнятий (FR-04); 2) є прострочена видача (FR-09); 3) досягнуто ліміт (FR-10); 4) термін задано і поза `minDays…maxDays` (FR-08). Інакше далі.
6. **Розгалуження `dueKind`:** термін не задано → `calcDueDate` із `defaultDays` (FR-06); задано й допустимий → `acceptDueDate` (FR-07).
7. **Inserting.** LoanService надсилає `insertLoan`. Три результати: `Loan` → Issued (`LoanConfirmation`, FR-11); `DuplicateOpenLoanError` → Refused («Примірник уже виданий», FR-13); таймаут 5 с → «Результат невідомий».

## 5. Повідомлення

| Повідомлення | Хто надсилає | Хто приймає | Реакція на відповідь | Реакція без відповіді | У Sequence |
|---|---|---|---|---|---|
| `findReader` | LoanUI | LoanService | запускає пошук | не моделюється, UI чекає | SC-01…SC-09 |
| `findByEmail` | LoanService | ReaderRepository | `Reader` → ReaderCard, `null` → ReaderNotFound | не моделюється (див. п. 7.4) | SC-01…SC-09 |
| `ReaderCard` / `ReaderNotFound` | LoanService | LoanUI | відповіді не чекає, процес продовжується або завершується | не застосовується (односторонні) | SC-01, SC-05 |
| `submitLoan` | LoanUI | LoanService | запускає fork | не моделюється, UI чекає | SC-01…SC-09 |
| `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans` | LoanService | LoanRepository | значення йдуть у `join1` | не моделюється (п. 7.4) | SC-01…SC-09 |
| `getPolicy` | LoanService | LoanPolicy | параметри йдуть у `join1` | не моделюється (п. 7.4) | SC-01…SC-09 |
| `insertLoan` | LoanService | LoanRepository | `Loan` → Issued, `DuplicateOpenLoanError` → Refused | таймаут 5 с → «Результат невідомий», видачу не підтверджено | SC-01…SC-03, SC-08 |
| `LoanConfirmation` / `LoanRefused` | LoanService | LoanUI | відповіді не чекає, процес завершується | не застосовується (односторонні) | SC-01…SC-09 |

Значення таймауту 5 с узято з NFR-02 (Завдання 2): підтвердження видачі має завершуватися за ≤ 5 с для 100% операцій. Самого таймауту й реакції на нього немає ні в Gherkin, ні в sequence.

## 6. Діаграма

```mermaid
stateDiagram-v2
    direction TB
    state "Пошук читача" as FindReader
    state "Читача не знайдено" as ReaderNotFound
    state "Вибір примірника" as PickCopy
    state "Заявку отримано" as Submitted
    state "Перевірка примірника" as ChkCopy
    state "Перевірка прострочень" as ChkOverdue
    state "Перевірка ліміту видач" as ChkLimit
    state "Читання політики" as GetPolicy
    state "Розрахунок терміну" as CalcDue
    state "Запис видачі" as Inserting
    state "Видано" as Issued
    state "Відмовлено" as Refused
    state "Результат невідомий" as Unknown
    state found <<choice>>
    state fork1 <<fork>>
    state join1 <<join>>
    state verdict <<choice>>
    state dueKind <<choice>>

    [*] --> FindReader: бібліотекар вводить email, UI надсилає findReader
    FindReader --> found: findByEmail до ReaderRepository
    found --> ReaderNotFound: відповідь null, LoanService надсилає ReaderNotFound до UI
    found --> PickCopy: відповідь Reader, LoanService надсилає ReaderCard до UI
    ReaderNotFound --> [*]
    PickCopy --> Submitted: бібліотекар підтверджує, UI надсилає submitLoan

    Submitted --> fork1
    fork1 --> ChkCopy: hasOpenLoan до LoanRepository
    fork1 --> ChkOverdue: countOverdueLoans до LoanRepository
    fork1 --> ChkLimit: countOpenLoans до LoanRepository
    fork1 --> GetPolicy: getPolicy до LoanPolicy
    ChkCopy --> join1: відповідь busy
    ChkOverdue --> join1: відповідь overdueCount
    ChkLimit --> join1: відповідь openCount
    GetPolicy --> join1: відповідь параметри політики
    join1 --> verdict

    verdict --> Refused: 1 busy = true, LoanRefused «Примірник уже виданий»
    verdict --> Refused: 2 overdueCount більше 0, LoanRefused «Є прострочена видача»
    verdict --> Refused: 3 openCount не менше maxOpenLoans, LoanRefused «Досягнуто ліміт відкритих видач»
    verdict --> Refused: 4 термін задано і поза minDays…maxDays, LoanRefused «Некоректний термін»
    verdict --> dueKind: порушень немає

    dueKind --> CalcDue: термін не задано, calcDueDate із defaultDays
    dueKind --> CalcDue: термін задано і допустимий, acceptDueDate
    CalcDue --> Inserting: insertLoan до LoanRepository

    Inserting --> Issued: Loan, далі LoanConfirmation
    Inserting --> Refused: DuplicateOpenLoanError
    Inserting --> Unknown: таймаут 5 с

    Issued --> [*]
    Refused --> [*]
    Unknown --> [*]
```

![Рендер](diagrams/process.svg)

## 7. Аудит

### 7.1 Повнота переходів

| Вузол | Виходи | Вичерпні |
|---|---|---|
| `found` | `null`, `Reader` | так |
| `verdict` | гілки 1…4 і «порушень немає» | так, гілки впорядковані за FR-14 |
| `dueKind` | «термін не задано», «задано й допустимий» | так, випадок «задано й недопустимий» уже відсіяно гілкою 4 `verdict` |
| `Inserting` | `Loan`, `DuplicateOpenLoanError`, таймаут | так |
| Issued, Refused, Unknown, ReaderNotFound | `[*]` | кінцеві |

### 7.2 Досяжність станів

Усі 13 станів досяжні з `[*]`: FindReader → PickCopy → Submitted → ChkCopy, ChkOverdue, ChkLimit, GetPolicy → CalcDue → Inserting → Issued, Refused, Unknown; ReaderNotFound через `found`. Тупиків немає: кожен шлях закінчується в `[*]`.

### 7.3 Умови, fork і join

- Гілки `verdict` не перетинаються за пріоритетом: спрацьовує перша за порядком FR-14, тож показується одна причина.
- Чотири гілки fork незалежні (читають різні дані), а `join1` чекає всі чотири, бо `verdict` потребує всіх значень, зокрема `getPolicy` для гілок 3 і 4.

### 7.4 Що процес не покриває

- Збій або відсутність відповіді на запити fork, `findByEmail`, `submitLoan`: у Завданні 2 і 3 це не описано, а fork без таймаутів не має шляху в «Збій». Для `insertLoan` таймаут змодельовано, бо його результат змінює дані.
- Скасування бібліотекарем на PickCopy: окремого переходу немає, UI просто не надсилає `submitLoan`.
- Автентифікація бібліотекаря (Background у Gherkin, NFR-06) і журнал видач (NFR-08): як і в Завданні 3, їх немає, бо в ER немає сутності персоналу.
- Перехід до реєстрації читача (UC-03) після ReaderNotFound: це навігація поза процесом, як і в SC-05.

### 7.5 Звірка з UC-04 і Sequence (Завдання 2 і 3)

Усі повідомлення процесу (`findReader`, `findByEmail`, `ReaderCard`, `ReaderNotFound`, `submitLoan`, `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans`, `getPolicy`, `insertLoan`, `Loan`, `DuplicateOpenLoanError`, `LoanConfirmation`, `LoanRefused`) є в діаграмах `sc-01…sc-09`, назви й напрямки збігаються. Нових повідомлень процес не вводить, але змінює спосіб їх виконання і додає таймаут.

Порядок відмов збігається з FR-14 (Завдання 2): «читача не знайдено» перевіряється першим (`found`), далі в `verdict` 1) примірник виданий (FR-04), 2) прострочення (FR-09), 3) ліміт (FR-10), 4) некоректний термін (FR-08). Прострочення рахується за строгим `due_date` раніше за сьогодні, ліміт спрацьовує за ≥ 5 відкритих видач, як у FR-09 і FR-10.

### 7.6 Топ-3 розбіжності та їх усунення

Завдання 3 здано й оцінено, тому його файли не змінювались. Розбіжності усунено в цьому завданні: spec і процес уточнено так, щоб вони не суперечили `sc-01…sc-09`.

1. **Паралельність перевірок.** Процес виконує `hasOpenLoan`, `countOverdueLoans`, `countOpenLoans`, `getPolicy` паралельно (fork/join), а в `sc-01…sc-09` вони йдуть послідовно. *Усунення:* sequence показує порядок виклику, а не порядок виконання. Чотири запити читають різні дані, і `verdict` застосовується лише після `join1`, тож результат не залежить від порядку. Процес є детальнішим уточненням, а не зміною поведінки.
2. **Таймаут `insertLoan`.** У процесі є стан «Результат невідомий» (таймаут 5 с), а в sequence і Gherkin відповідь на `insertLoan` завжди приходить (`Loan` або `DuplicateOpenLoanError`). *Усунення:* таймаут зафіксовано як розширення процесу над Завданням 3, межа 5 с узята з NFR-02. Зміни sequence і Gherkin не вносились: ці артефакти здані, а поведінка без відповіді належить до цього завдання.
3. **Скорочена послідовність у SC-08.** У `sc-08` `submitLoan` виконує лише `hasOpenLoan` перед `insertLoan`, а процес завжди проходить усі чотири перевірки. *Усунення:* `sc-08` показує змагання двох сесій за один примірник, а перевірки читача й політики однакові для обох сесій і на результат змагання не впливають. У процесі вони виконуються завжди, це не суперечність, а різна повнота опису.
