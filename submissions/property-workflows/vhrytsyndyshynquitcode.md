# Здача WS11

Скорочення: WS (workshop — заняття курсу), PM (project manager — менеджер проєкту), SHA (Secure Hash Algorithm — тут: 40-символьний ідентифікатор коміту), URL (Uniform Resource Locator — адреса), SLO (Service Level Objective — ціль рівня сервісу), RPO/RTO (Recovery Point / Recovery Time Objective — скільки даних можна втратити і скільки продукт може не працювати), UAT (User Acceptance Testing — приймальне тестування), CI (continuous integration — автоматичні перевірки кожної зміни), PR (pull request — запит на злиття змін), MCP (Model Context Protocol — спосіб дати агенту інструменти зовнішнього сервісу).

## Дані

- Роль: dev
- Команда: property-workflows
- GitHub-логін: vhrytsyndyshynquitcode
- Ваше репо: https://github.com/vhrytsyndyshynquitcode/property-workflows
- SHA: 807218c9990782e169680b700b2847103d45d900
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: https://property-workflows-one.vercel.app
- Staging-URL: https://property-workflows-git-staging-quit-code1.vercel.app

## PM

—

## Розробник

### D0 — умова прийняття

- `/api/health`: https://property-workflows-one.vercel.app/api/health — `"db":"ok"`, `sha` = SHA `main` вище, `supabaseRef` прод `jtuokbexjwqngsrrblhx`
- Зелений прогін `smoke` на `main`: https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46310941548 (деплой проду на SHA вище) і за розкладом https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46272755400
- `accounts.zip` на SHA: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/accounts.zip
- Ролі тестових акаунтів: адміністратор — pm-admin@example.test; менеджер — pm-manager@example.test; вендор — pm-vendor@example.test (ті самі акаунти є і на staging)
- Версія `next`: next@16.4.6

### Середовища й реліз (трек A)

- Гілка `staging`: https://github.com/vhrytsyndyshynquitcode/property-workflows/tree/staging
- Зміни з `main` у `staging`: лише fast-forward на коміти `main`, без власних комітів (`git push origin origin/main:refs/heads/staging`, runbook розділ 6); напр. https://github.com/vhrytsyndyshynquitcode/property-workflows/commit/43da49ac7a4723b42d37859f43d63826f9c4061b — HEAD і `main`, і `staging`
- Змінна лише для гілки `staging`: `APP_ENV` (Vercel → Preview → гілка `staging`) — поле `"appEnv":"staging"` у `/api/health` на staging; на проді `"appEnv":"unset"`
- Проєкт Supabase для staging: `property-workflows-staging`; supabaseRef staging: `sqmwwkmretnvqwyztwfs`; supabaseRef проду: `jtuokbexjwqngsrrblhx`
- Міграції в базу staging через CI: https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46199076803/attempts/4 — job `db-deploy-staging`: «Ціль міграцій: проєкт sqmwwkmretnvqwyztwfs (staging)», «Applying migration 20261012000000_profiles_and_roles.sql…», «Apply migrations» — success; щоразу на злитті в `main` — напр. https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46306016733 (спершу staging, потім прод); файл https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.github/workflows/ci.yml#L127
- Workflow smoke деплою: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.github/workflows/smoke.yml — адреса з `client_payload.url`, заголовок `x-vercel-protection-bypass` із секрету, якщо він є (захист Vercel вимкнено — див. «Доступ PM»); з PR #73 ще й звіряє `supabaseRef` із базою середовища
- Зелений smoke на деплой staging: https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46302923199 — `"appEnv":"staging"`, `"supabaseRef":"sqmwwkmretnvqwyztwfs"`; після дії з postmortem (з перевіркою ref): https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46304133318
- Smoke на деплой одного PR-preview: https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46303805756 — preview гілки задачі (`"appEnv":"unset"`), `"supabaseRef":"sqmwwkmretnvqwyztwfs"` (база staging, не прод)
- Доступ PM до staging: захист деплоїв Vercel вимкнено (відкриває всі preview, тому там лише синтетичні дані) — https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/runbook.md#де-що
- Реліз `v1.0.0`: https://github.com/vhrytsyndyshynquitcode/property-workflows/releases/tag/v1.0.0
- Нотатки за категоріями: власні категорії в тілі релізу — «Нові можливості», «Експлуатація (WS11)», «Безпека й ланцюг постачання», «Якість»
- Прод на тегу: тег `v1.0.0` = `cc65fa5262c0a74d638e7de490163b77971c20da`; у момент релізу прод показував той самий SHA — https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46303969379 (`"sha":"cc65fa5…"`). Після тегу злито лише експлуатаційні зміни без змін продукту: #74 (тестовий маршрут закрито роллю), #75 (знімки), #76 (стенограма), #77–#79 (бонус) — тому прод зараз на SHA `main` вище
- Приймання PM перед тегом: PM прийняв staging у чаті команди 29.11.2026 («приймаю») після запиту з адресою staging і PM-акаунтами; письмового коментаря в репо немає — тег поставлено після цієї відповіді

### Сигнали (трек B)

- Крок алерту: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.github/workflows/smoke.yml#L90 — `if: failure()`, токен із Secrets, без токена — попередження, а не падіння
- Навмисно червоний прогін: https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46204821246 (`url=https://example.invalid`, крок алерту: «Алерт надіслано в Telegram.»)
- Знімок алерту: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/ops/telegram-smoke-alert.png
- Хто отримує алерт: Telegram-чат з ботом проєкту; отримує розробник (черговий)
- Трекер помилок: власний `onRequestError` — https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/src/instrumentation.ts → https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/src/lib/error-alert.ts
- Дані моделі в трекері: без заголовків, cookie, тіла, `?query` і `error.message` — лише маршрут-шаблон, назва помилки, digest і рядки «at …» стеку: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/src/lib/error-alert.ts#L6
- Подія навмисної помилки: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/ops/telegram-server-error.png — `GET /api/debug/error` на staging, маршрут і стек
- Тестовий маршрут прибрано чи закрито: https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/74 — лише адміністратор на staging (роль з `profiles.role`), інакше 404
- Журнал `llm.call`: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/src/lib/ai/llm-log.ts — модель, затримка, токени, стан, fallback, версія промпту, id запиту
- Тест «без тексту користувача»: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/tests/llm-log.test.ts і https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/tests/doc-parsing/llm-call.test.ts; зелений CI https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46194386897

### Інцидент-дріл (трек C)

- Сценарій: хибне значення `NEXT_PUBLIC_SUPABASE_URL` (один символ у ref) лише для гілки `staging` у Vercel; без міграцій і без видалення даних, прод і база проду не зачеплені
- Сигнал і час: червоний smoke https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46294942079 — деплой staging Ready не пізніше 18:23:21 UTC, алерт о 18:23:35 UTC (≈14 с від старту перевірки)
- Профіль «лише пропонує»: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.claude/settings.json (поіменні заборони запису MCP Vercel і Supabase) і профіль сесії https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.claude/settings.incident.json
- MCP-конфіг: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.mcp.incident.json — Vercel MCP і Supabase MCP лише staging (`project_ref=sqmwwkmretnvqwyztwfs`, `read_only=true`), без токенів
- Стенограма розбору: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/incidents/2026-11-29-staging-wrong-supabase-url-rca.md — дослівно, із заголовком (дата, модель, версія, профіль, що міг і чого не міг). Чесно: окрема сесія з `settings.incident.json` не стартувала (API 429, ліміт облікового запису CLI), тому розбір провів субагент Claude Code типу `Plan` (без Edit/Write) під правилами `.claude/settings.json`; агент не бачив postmortem і дійшов до причини сам
- Виправлення людиною, не агентом: перевизначення змінної видалила й Redeploy запустила людина (з підтвердженням особи у Vercel), журнал — https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/incidents/2026-11-29-staging-wrong-supabase-url-log.md; зелений smoke https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46302923199
- Postmortem: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/incidents/2026-11-29-staging-wrong-supabase-url.md
- Runbook: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/docs/runbook.md
- Дія з postmortem → перевірка: https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/73 — smoke звіряє `supabaseRef` (`scripts/lib/smoke-ref.mjs`, тест `tests/scripts/smoke-ref.test.ts`); працює в https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46304133318 (staging) і https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46303969379 (прод)
- Розбір PM: не надходило

### Ланцюг постачання (трек D)

- `dependabot.yml`: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.github/dependabot.yml — npm і github-actions, щотижня, cooldown, групи
- Dependabot запускався: https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/62, https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/67
- `.npmrc`: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.npmrc — `min-release-age=7`
- Дії за SHA: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.github/workflows/ci.yml — `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` тощо
- Push protection і CodeQL: push protection увімкнено (`gh api repos/vhrytsyndyshynquitcode/property-workflows` → `secret_scanning_push_protection: enabled`); перший прогін CodeQL https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46196043598; знахідку CodeQL виправлено в https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/68
- `next` ≥ 16.4.5: https://github.com/vhrytsyndyshynquitcode/property-workflows/pull/66 — next 16.4.6 з групи Dependabot #62, CI зелений

## Бонус

### Розробник

- Варіант: асистент чергового
- Workflow: https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/.github/workflows/oncall-assistant.yml — `workflow_run` після червоного `smoke`; дії за SHA; скрипт https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/scripts/oncall-draft.mjs і https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/scripts/lib/oncall.mjs, тест https://github.com/vhrytsyndyshynquitcode/property-workflows/blob/807218c9990782e169680b700b2847103d45d900/tests/scripts/oncall.test.ts
- Прогін: https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46310898905 (на навмисно червоний smoke https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46310879622)
- Резервна копія: шифрування й строк зберігання: —
- Резервна копія: тренування відновлення: —
- Асистент чергового: чернетка розбору: https://github.com/vhrytsyndyshynquitcode/property-workflows/issues/80 — мітка «чернетка агента: не перевірено» (GitHub не приймає кому в назві мітки — 422; банер issue: «Чернетка агента, не перевірено»), людина перевірила й закрила з висновком
- Асистент чергового: межі, ліміти й вартість: модель **без інструментів** (лише текст журналу червоного кроку, run.json і runbook на вході — у тегах-даних з попередженням про ін'єкцію; JSON {title, body} на виході); job моделі — лише читання (`contents/actions/issues: read`, checkout без credentials); issue створює окремий job `publish`; секретів проду немає — окремий ключ CI `OPENROUTER_ONCALL_API_KEY` з лімітом кредитів 0; секретоподібні рядки вирізаються з промпту й чернетки. Моделі OpenRouter `:free` (ланцюжок із 5; спрацювала `baidu/ernie-5.5-flash-preview:free`, ~35 с, 5108 → 2808 токенів) — **$0**; ліміт 50 запитів на добу на акаунт, 1–3 запити на червоний smoke; дублікати для коміту пропускаються. Чому не `claude-code-action`: потребує платного `ANTHROPIC_API_KEY` чи токена підписки. Перший прогін https://github.com/vhrytsyndyshynquitcode/property-workflows/actions/runs/46308995017 не дав чернетки (Gemma — 429, Nemotron — обрізана відповідь) → ланцюжок подовжено (#78); другий упав на мітці з комою → #79

### PM

—
