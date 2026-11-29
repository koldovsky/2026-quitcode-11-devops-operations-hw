# Здача WS11

Скорочення: WS (workshop — заняття курсу), PM (project manager — менеджер проєкту), SHA (Secure Hash Algorithm — тут: 40-символьний ідентифікатор коміту), URL (Uniform Resource Locator — адреса), SLO (Service Level Objective — ціль рівня сервісу), RPO/RTO (Recovery Point / Recovery Time Objective — скільки даних можна втратити і скільки продукт може не працювати), UAT (User Acceptance Testing — приймальне тестування), CI (continuous integration — автоматичні перевірки кожної зміни), PR (pull request — запит на злиття змін), MCP (Model Context Protocol — спосіб дати агенту інструменти зовнішнього сервісу).

## Дані

- Роль: dev
- Команда: property-workflows
- GitHub-логін: OleksandrMartynov
- Ваше репо: https://github.com/OleksandrMartynov/property-workflows
- SHA: 64077c669c3b1f8b043c6fa4cf9664bc2013a28e
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: https://property-workflows-rho.vercel.app
- Staging-URL: https://property-workflows-git-staging-flambs-projects.vercel.app

## PM

—

## Розробник

### D0 — умова прийняття

- `/api/health`: https://property-workflows-rho.vercel.app/api/health — `"db":"ok"`, `"sha":"64077c669c3b1f8b043c6fa4cf9664bc2013a28e"` (= `main`)
- Зелений прогін `smoke` на `main`: https://github.com/OleksandrMartynov/property-workflows/actions/runs/45183685991
- `accounts.zip` на SHA: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/accounts.zip
- Ролі тестових акаунтів: адміністратор — admin@example.test, admin.c@example.test, pm-admin@example.test; менеджер — manager.a@example.test, manager.b@example.test, manager.c@example.test, manager.d@example.test, pm-manager@example.test; підрядник (vendor) — vendor.v@example.test, pm-vendor@example.test. Ті самі акаунти й паролі — і на staging
- Версія `next`: next@16.4.5

### Середовища й реліз (трек A)

- Гілка `staging`: https://github.com/OleksandrMartynov/property-workflows/tree/staging
- Зміни з `main` у `staging`: PR https://github.com/OleksandrMartynov/property-workflows/pull/123 (`main` → `staging`)
- Змінна лише для гілки `staging`: `APP_ENV` (Vercel → Preview → гілка `staging`) — поле `appEnv` у `/api/health` на staging (`"appEnv":"staging"`); на проді й PR-preview — `null`
- Проєкт Supabase для staging: «property-workflows-staging»; supabaseRef staging: otguzuprwoeerntjdgzu; supabaseRef проду: tdscfcilebnmjeapiems
- Міграції в базу staging через CI: прогін CI на main https://github.com/OleksandrMartynov/property-workflows/actions/runs/44552694434 — job `db-deploy-staging` друкує «Ціль міграцій: проєкт otguzuprwoeerntjdgzu (staging)», «Apply migrations» — success (усі 18 міграцій з нуля), далі `db-deploy` — «Ціль міграцій: проєкт tdscfcilebnmjeapiems (production)»; файл https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/workflows/ci.yml#L128
- Workflow smoke деплою: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/workflows/smoke.yml#L125 — адреса з `client_payload.url`, заголовок `x-vercel-protection-bypass` із секрету `VERCEL_AUTOMATION_BYPASS_SECRET`
- Зелений smoke на деплой staging: https://github.com/OleksandrMartynov/property-workflows/actions/runs/44916198210 — у журналі `"appEnv":"staging"`, `"supabaseRef":"otguzuprwoeerntjdgzu"`
- Smoke на деплой одного PR-preview: https://github.com/OleksandrMartynov/property-workflows/actions/runs/44930339621 (PR #124) — `"supabaseRef":"otguzuprwoeerntjdgzu"`, `"appEnv":null`
- Доступ PM до staging: спільне посилання Vercel (Share), захист Standard Protection лишається; runbook — https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/runbook.md#де-що
- Реліз `v1.0.0`: https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.0 — тег на `4db1f5fd4eef38a4b86fe85f9d15512a7e456f03` (2026-11-29); виправлення того ж дня — https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.1 (`808569f7215d494bcee931ce64f02e8f51a8f8a2`). _Оновлено 2026-11-29; на момент здачі: «очікує приймання PM»._
- Нотатки за категоріями: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/release.yml
- Прод на тегу: `/api/health` проду віддає `808569f7215d494bcee931ce64f02e8f51a8f8a2` = тег `v1.0.1` (перевірено 2026-11-29); до виправлень — `4db1f5fd4eef38a4b86fe85f9d15512a7e456f03` = `v1.0.0`. _Оновлено 2026-11-29._
- Приймання PM перед тегом: PM відповів 2026-11-28 — https://github.com/OleksandrMartynov/property-workflows/pull/123#issuecomment-7240533928 (реліз-кандидат прийнято без власного прогону сценарію на staging). _Оновлено 2026-11-29; запит надіслано 2026-11-23._

### Сигнали (трек B)

- Крок алерту: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/workflows/smoke.yml#L89 (job `prod`) і #L153 (job `deploy`) — `if: failure()`, токен і chat id із Secrets, без них — попередження, а не падіння
- Навмисно червоний прогін: https://github.com/OleksandrMartynov/property-workflows/actions/runs/44122735090
- Знімок алерту: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/ops/alert-red-smoke.png — що впало, середовище й посилання на прогін; токена й chat id немає
- Хто отримує алерт: Telegram-група команди: розробник (черговий) — runbook https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/runbook.md#хто-отримує-алерт-і-кого-кликати
- Трекер помилок: власний `onRequestError` — https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/src/instrumentation.ts
- Дані моделі в трекері: власний onRequestError — без заголовків, cookie, тексту запиту й даних моделі: лише маршрут, метод, тип помилки й стек (https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/src/instrumentation.ts)
- Подія навмисної помилки: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/ops/error-tracker-staging.png — маршрут і стек; staging
- Тестовий маршрут прибрано чи закрито: https://github.com/OleksandrMartynov/property-workflows/pull/102 — `/api/ops/error-drill` лише для адміністратора, на проді — 404 (тест `tests/error-drill.test.ts`)
- Журнал `llm.call`: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/src/lib/ai/llm-log.ts — модель, затримка, токени, стан, fallback, версія промпту, id запиту
- Тест «без тексту користувача»: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/tests/llm-log.test.ts і зелений прогін CI https://github.com/OleksandrMartynov/property-workflows/actions/runs/45183610320

### Інцидент-дріл (трек C)

- Сценарій: перевизначення `NEXT_PUBLIC_SUPABASE_URL` лише для гілки `staging` з одним зміненим символом → Redeploy. Без міграцій і без видалення даних; прод не зачеплено
- Сигнал і час: червоний smoke деплою staging https://github.com/OleksandrMartynov/property-workflows/actions/runs/44497872998; поломка о 09:35:44 UTC, алерт у Telegram о 09:36:07 UTC (2026-11-19) — від поломки до алерту 23 с
- Профіль «лише пропонує»: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.claude/settings.incident.json (запуск `claude --settings .claude/settings.incident.json --permission-mode plan`) і щоденний https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.claude/settings.json — інструменти запису MCP Vercel і Supabase заборонені поіменно
- MCP-конфіг: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.mcp.json — Vercel (OAuth, без токенів) і Supabase з read_only=true; у розборі викликався лише Vercel
- Стенограма розбору: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/incidents/2026-11-19-staging-bad-supabase-url-rca.md — дослівно, із заголовком: дата, модель, профіль, що агент міг і чого не міг
- Виправлення людиною, не агентом: людина прибрала перевизначення у Vercel і зробила Redeploy (09:58:44–09:59:46 UTC) — зміна лише в налаштуваннях Vercel, без коміту в репо; зелений smoke https://github.com/OleksandrMartynov/property-workflows/actions/runs/44501481804
- Postmortem: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/incidents/2026-11-19-staging-bad-supabase-url.md
- Runbook: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/runbook.md
- Дія з postmortem → перевірка: https://github.com/OleksandrMartynov/property-workflows/pull/114 (посилання на postmortem в описі) — тести `tests/health-route.test.ts` і `tests/scripts/smoke.test.ts` червоніють на зламаному стані дрілу; прогін CI https://github.com/OleksandrMartynov/property-workflows/actions/runs/45183610320
- Розбір PM: відповідь PM 2026-11-28 — https://github.com/OleksandrMartynov/property-workflows/pull/115#issuecomment-7240355011. _Оновлено 2026-11-29; запит надіслано 2026-11-23._

### Ланцюг постачання (трек D)

- `dependabot.yml`: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/dependabot.yml — npm і github-actions, щотижня, cooldown, групи
- Dependabot запускався: https://github.com/OleksandrMartynov/property-workflows/pull/103, https://github.com/OleksandrMartynov/property-workflows/pull/112
- `.npmrc`: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.npmrc — `min-release-age=7`
- Дії за SHA: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/workflows/ci.yml — напр. `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (#100)
- Push protection і CodeQL: знімки https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/ops/code-security-push-protection.png (Push protection — On) і https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/ops/code-security-codeql.png (CodeQL — Default setup); перший прогін CodeQL https://github.com/OleksandrMartynov/property-workflows/actions/runs/44115601915
- `next` ≥ 16.4.5: PR Dependabot https://github.com/OleksandrMartynov/property-workflows/pull/103 — злитий, CI зелений; next@16.4.5

## Бонус

### Розробник

- Варіант: резервна копія і відновлення
- Workflow: https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/.github/workflows/backup.yml — щодня (`41 1 * * *`) і вручну; Supabase CLI 2.120.0 з package-lock.json; дії за SHA
- Прогін: https://github.com/OleksandrMartynov/property-workflows/actions/runs/44506250509
- Резервна копія: шифрування й строк зберігання: `gpg --symmetric` AES256 фразою `BACKUP_PASSPHRASE` (секрет середовища `production`), відкриті файли видаляються до завантаження; артефакт `supabase-backup` — лише `*.gpg`, 7 днів; журнал — лише розміри й кількості рядків. Дамп у відкритому вигляді — ніде
- Резервна копія: тренування відновлення: https://github.com/OleksandrMartynov/property-workflows/actions/runs/44506250509 — одноразова база з міграцій, 9 таблиць `public`, 348 рядків, «у копії = відновлено» в кожній (знімок https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/ops/backup-restore-drill.png); `scope=all` (з `auth.*`) не відновився — https://github.com/OleksandrMartynov/property-workflows/actions/runs/44504097040, тому типово `public` (#118). Розділ — https://github.com/OleksandrMartynov/property-workflows/blob/64077c669c3b1f8b043c6fa4cf9664bc2013a28e/docs/runbook.md#8-резервна-копія-і-відновлення
- Асистент чергового: чернетка розбору: не застосовно (у бонусі обрано варіант із резервною копією)
- Асистент чергового: межі, ліміти й вартість: не застосовно (у бонусі обрано варіант із резервною копією)

### PM

—

## Після відгуку викладача (2026-11-29)

Реліз [`v1.0.1`](https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.1) = коміт `main` `808569f7215d494bcee931ce64f02e8f51a8f8a2` — той самий SHA показує `/api/health` проду (`"db":"ok"`, перевірено 2026-11-29). Посилання на файли ведуть на цей коміт.

| Порада з відгуку | Статус | Що зроблено / доказ |
|---|---|---|
| Поставити тег і реліз `v1.0.0`, звірити SHA тегу з `/api/health` проду | виправлено | Реліз https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.0 (2026-11-29, нотатки за `.github/release.yml`). `git rev-list -n 1 v1.0.0` = `4db1f5fd4eef38a4b86fe85f9d15512a7e456f03` = `sha` у `/api/health` проду. Після виправлень за рев'ю й відгуками того ж дня вийшов [`v1.0.1`](https://github.com/OleksandrMartynov/property-workflows/releases/tag/v1.0.1) = `808569f7215d494bcee931ce64f02e8f51a8f8a2` = `sha` проду. Приймання PM: 2026-11-28 «прийнято без тестування», сценарій на staging PM не прогнав, бо мав останній день для перевірки: https://github.com/OleksandrMartynov/property-workflows/pull/123#issuecomment-7240533928. PM приймав реліз-кандидат (staging з https://github.com/OleksandrMartynov/property-workflows/pull/123). Тег містить ще виправлення https://github.com/OleksandrMartynov/property-workflows/pull/127 – https://github.com/OleksandrMartynov/property-workflows/pull/130. Staging оновлено до `v1.0.1` злиттям https://github.com/OleksandrMartynov/property-workflows/pull/131 |
| Повторити дріл уже на окремій базі staging | не виправлено (чекає на автора) | У runbook досі записано, що дріл 2026-11-19 ішов на спільній базі: [runbook.md#L154-L156](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/runbook.md#L154-L156). Staging уже на `v1.0.1` з окремою базою (https://github.com/OleksandrMartynov/property-workflows/pull/131 злито), тож повторний дріл можна робити |
| Видалити старі preview, зібрані на прод-змінних (до 2026-11-21) | не виправлено (чекає на автора) | Деплої видаляють вручну у Vercel. У runbook досі стоїть «не надсилайте їх»: [runbook.md#L160-L162](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/runbook.md#L160-L162) |
| Додати посилання на запити до PM | частково | На GitHub є відповіді PM: розбір postmortem і runbook 2026-11-28 (https://github.com/OleksandrMartynov/property-workflows/pull/115#issuecomment-7240355011) і приймання релізу 2026-11-28 (https://github.com/OleksandrMartynov/property-workflows/pull/123#issuecomment-7240533928). Посилань на самі запити від 2026-11-23 ще немає: вони йшли в чат команди |
| Стенограма: згорнуті виклики MCP | частково | У шапку стенограми дописано, які інструменти видно з тексту: `list_teams`, `list_deployments`, `vercel_help`, усі лише на читання. Також записано, що повний список зі згорнутих груп з експорту не відновити: [rca.md#L25-L32](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/incidents/2026-11-19-staging-bad-supabase-url-rca.md#L25-L32). У runbook додано правило розгортати виклики (ctrl+o) перед `/export`: [runbook.md#L190-L191](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/runbook.md#L190-L191). Це зроблено в https://github.com/OleksandrMartynov/property-workflows/pull/130; посилання на розділ runbook у примітці уточнено в https://github.com/OleksandrMartynov/property-workflows/pull/133 |
| Канал алерту в runbook замість заглушки | виправлено | Група Telegram «Property Workflows Notifications»; учасники: черговий розробник, PM і бот, який лише пише: [runbook.md#L20-L23](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/runbook.md#L20-L23), https://github.com/OleksandrMartynov/property-workflows/pull/130 |
| Профіль агента: заборонити `gh api -X` / `--method` | виправлено | Для Bash і PowerShell заборонено `-X`, `--method`, `-f`, `-F`, `--field`, `--raw-field`, `--input`: [settings.incident.json#L235-L256](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/.claude/settings.incident.json#L235-L256). Опис — у runbook, розділ 7: [runbook.md#L175-L183](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/runbook.md#L175-L183). Зроблено в https://github.com/OleksandrMartynov/property-workflows/pull/130 |
| Бонус: відновити копію в тимчасовий хмарний проєкт і перевірити вхід (виміряти RTO) | не виправлено (чекає на автора) | Runbook так і пише, що відновлення `auth` у хмарний проєкт «не перевірено»: [runbook.md#L231-L233](https://github.com/OleksandrMartynov/property-workflows/blob/808569f7215d494bcee931ce64f02e8f51a8f8a2/docs/runbook.md#L231-L233) |

### Ще не зроблено

- Повторний дріл на окремій базі staging. Staging уже на `v1.0.1` (https://github.com/OleksandrMartynov/property-workflows/pull/131); лишилось зробити два прогони smoke, червоний і зелений, і дописати абзац у postmortem.
- Видалення preview-деплоїв до 2026-11-21 у Vercel. Це ручна дія власника акаунта; після неї треба оновити рядок у runbook, розділ 6.
- Посилання на запити до PM від 2026-11-23. Запити йшли в чат команди: допишу посилання або дату й канал.
- Повний список викликів MCP з дрілу 2026-11-19 з експорту не відновити. На повторному дрілі розгорну виклики перед `/export`.
- Бонус: відновлення копії в тимчасовий хмарний проєкт і перевірка входу тестовим акаунтом.
