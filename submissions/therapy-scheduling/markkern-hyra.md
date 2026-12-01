# Здача WS11

Скорочення: WS (workshop — заняття курсу), PM (project manager — менеджер проєкту), SHA (Secure Hash Algorithm — тут: 40-символьний ідентифікатор коміту), URL (Uniform Resource Locator — адреса), SLO (Service Level Objective — ціль рівня сервісу), RPO/RTO (Recovery Point / Recovery Time Objective — скільки даних можна втратити і скільки продукт може не працювати), UAT (User Acceptance Testing — приймальне тестування), CI (continuous integration — автоматичні перевірки кожної зміни), PR (pull request — запит на злиття змін), MCP (Model Context Protocol — спосіб дати агенту інструменти зовнішнього сервісу).

## Дані

- Роль: dev
- Команда: therapy-scheduling
- GitHub-логін: markkern-hyra
- Ваше репо: https://github.com/markkern-hyra/therapy-scheduling
- SHA: 63b1aa03a9fb3ac923448f55b9840d5d1f432b57
- Репо вимог PM: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec
- Прод-URL: https://therapy-scheduling-theta.vercel.app
- Staging-URL: https://therapy-scheduling-git-staging-mkernytskyi-8489s-projects.vercel.app

## PM

—

## Розробник

### D0 — умова прийняття

- `/api/health`: https://therapy-scheduling-theta.vercel.app/api/health — `"db":"ok"`, `"sha":"63b1aa03a9fb3ac923448f55b9840d5d1f432b57"`, `"supabaseRef":"iqwlqifeefdbzogwppoo"`
- Зелений прогін `smoke` на `main`: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46605035786 (прод на `63b1aa0`, `"db":"ok"`)
- `accounts.zip` на SHA: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/accounts.zip
- Ролі тестових акаунтів: адміністратор — admin@example.test, admin1@example.test; планувальник — scheduler1@example.test, scheduler2@example.test; терапевт — therapist1@example.test, therapist2@example.test; без ролі — newuser1@example.test. Ті самі акаунти й у staging (`npm run users:demo`)
- Версія `next`: next@16.4.6

### Середовища й реліз (трек A)

- Гілка `staging`: https://github.com/markkern-hyra/therapy-scheduling/tree/staging
- Зміни з `main` у `staging`: лише fast-forward з `main` (`git push origin main:staging`, runbook розділ 6): гілка `staging` = 63b1aa03a9fb3ac923448f55b9840d5d1f432b57 — https://github.com/markkern-hyra/therapy-scheduling/commit/63b1aa03a9fb3ac923448f55b9840d5d1f432b57
- Змінна лише для гілки `staging`: `APP_ENV` — поле `appEnv` у `/api/health` на staging (`"appEnv":"staging"`); на проді `null`
- Проєкт Supabase для staging: therapy-scheduling-staging; supabaseRef staging: yyhakjsmjhimjhwqzcku; supabaseRef проду: iqwlqifeefdbzogwppoo
- Міграції в базу staging через CI: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46425723090 (спроба 2) — job `db-deploy-staging` друкує «Ціль міграцій: проєкт yyhakjsmjhimjhwqzcku (staging)», «Apply migrations» — success (усі 12 міграцій з нуля), потім `db-deploy` — «Ціль міграцій: проєкт iqwlqifeefdbzogwppoo (production)»; запобіжник ref — спільний https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/scripts/db-url-ref.mjs; job — https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/workflows/ci.yml#L128
- Workflow smoke деплою: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/workflows/smoke.yml — job `deploy` на `repository_dispatch` `vercel.deployment.success`, адреса з `client_payload.url`, заголовок `x-vercel-protection-bypass` із секрету (лише на `*.vercel.app`)
- Зелений smoke на деплой staging: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46446624085 (деплой гілки `staging` на `141da6a` після виправлення дрілу) — у журналі `"appEnv":"staging"`, `"supabaseRef":"yyhakjsmjhimjhwqzcku"`, `"bypass":true`
- Smoke на деплой одного PR-preview: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46444178918 (гілка `task/smoke-db-ref`) — `"supabaseRef":"yyhakjsmjhimjhwqzcku"`: preview теж ходить у базу staging
- Доступ PM до staging: захист деплоїв вимкнено (Vercel Authentication вимкнена з дня 0) — відкриває всі preview; дані захищає вхід у застосунок і RLS — https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/runbook.md#де-що
- Реліз `v1.0.0`: https://github.com/markkern-hyra/therapy-scheduling/releases/tag/v1.0.0
- Нотатки за категоріями: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/release.yml
- Прод на тегу: тег `v1.0.0` → 63b1aa03a9fb3ac923448f55b9840d5d1f432b57; `/api/health` проду → `"sha":"63b1aa03a9fb3ac923448f55b9840d5d1f432b57"`
- Приймання PM перед тегом: «Приймання релізу (@HryhoriiHaponiukQuitCode, 2026-11-30): staging …, сценарій ✅» — https://github.com/markkern-hyra/therapy-scheduling/pull/61#issuecomment-7280928683; 01.12.2026 тег перенесено на фінальний коміт `main` (після приймання злито #64, #65, #67–#70); PM переглянув фінальну версію поза GitHub, окремого підпису на цьому коміті немає

### Сигнали (трек B)

- Крок алерту: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/workflows/smoke.yml#L95 — `if: failure()`, токен і chat id із Secrets; без них — `::warning` і вихід 0; у журнал — лише `description` відповіді Telegram
- Навмисно червоний прогін: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46424545716 (`url=https://example.invalid`, «Алерт надіслано в Telegram»)
- Знімок алерту: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/img/telegram-errors.png — «ЧЕРВОНИЙ SMOKE» дрілу: що впало, середовище, посилання на прогін; токена й chat id на знімку немає
- Хто отримує алерт: Telegram-група алертів продукту: розробник і PM
- Трекер помилок: власний `onRequestError` — https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/src/instrumentation.ts
- Дані моделі в трекері: без заголовків, cookie, тіла й рядка запиту та без `error.message`; лише маршрут (шаблон), назва помилки, digest і кадри стеку з `.next/`, `src/`, `node_modules/`, `node:` — https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/src/instrumentation.ts#L13
- Подія навмисної помилки: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/img/telegram-errors.png — «ПОМИЛКА СЕРВЕРА», staging, `GET /api/ops/error-test`, стек (30.11, 14:08 UTC)
- Тестовий маршрут прибрано чи закрито: прибрано — https://github.com/markkern-hyra/therapy-scheduling/pull/67 (до того — лише для ролі адміністратора)
- Журнал `llm.call`: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/src/lib/ai/llm-log.ts — поля: модель, затримка, токени, стан, fallback, версія промпту, id запиту, `errorKind`
- Тест «без тексту користувача»: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/tests/llm-log.test.ts і https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/tests/ai/intake-call.test.ts (розділ «журнал llm.call»); зелений CI на `63b1aa0`: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46604751670

### Інцидент-дріл (трек C)

- Сценарій: хибне значення змінної `NEXT_PUBLIC_SUPABASE_URL` лише для гілки `staging` (домен `.com` замість `.co`) + новий деплой staging; без міграцій і без видалення даних, прод і база проду не зачеплені
- Сигнал і час: червоний smoke https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46442794637; поломка ≈ 14:44 UTC (верхня межа — 14:45:08, старт деплою), деплой готовий 14:46:55, алерт 14:47:13 — від готовності деплою до алерту 18 с, від зміни змінної ≈ 3 хв
- Профіль «лише пропонує»: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.claude/settings.json (постійні правила MCP) і https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.claude/settings.incident.json (профіль сесії розбору) — інструменти запису MCP Vercel і Supabase заборонені поіменно
- MCP-конфіг: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.mcp.incident.json — лише Vercel, без токенів; Supabase MCP для розбору не підключали (гіпотеза — змінна Vercel, а не вміст бази)
- Стенограма розбору: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/incidents/2026-11-30-staging-supabase-url-rca.md
- Виправлення людиною, не агентом: змінну гілки `staging` видалено у Vercel і зроблено новий деплой (≈ 15:05 UTC); зелений smoke https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46446624085
- Postmortem: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/incidents/2026-11-30-staging-supabase-url.md
- Runbook: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/runbook.md
- Дія з postmortem → перевірка: https://github.com/markkern-hyra/therapy-scheduling/pull/69 — smoke звіряє `supabaseRef` деплою з `SUPABASE_STAGING_REF` / `SUPABASE_PROD_REF`; прогони, де перевірка працює: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46518811429 (preview PR #70: очікуваний `SUPABASE_STAGING_REF` = `"supabaseRef":"yyhakjsmjhimjhwqzcku"`) і https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46519467624 (прод: `SUPABASE_PROD_REF` = `iqwlqifeefdbzogwppoo`)
- Розбір PM: не надходило (PR #68 з postmortem і runbook — https://github.com/markkern-hyra/therapy-scheduling/pull/68)

### Ланцюг постачання (трек D)

- `dependabot.yml`: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/dependabot.yml — npm і github-actions щотижня, cooldown 7 днів (мажорні — 30), групи, ignore для версій, закріплених у AGENTS.md
- Dependabot запускався: https://github.com/markkern-hyra/therapy-scheduling/pull/60 (група 13 оновлень, злито)
- `.npmrc`: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.npmrc — `min-release-age=7`
- Дії за SHA: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/workflows/ci.yml — `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (усі workflow, #51)
- Push protection і CodeQL: push protection увімкнено; CodeQL default setup — перший прогін https://github.com/markkern-hyra/therapy-scheduling/actions/runs/45786576522
- `next` ≥ 16.4.5: https://github.com/markkern-hyra/therapy-scheduling/pull/47 — next@16.4.6, CI зелений

## Бонус

### Розробник

- Варіант: резервна копія і відновлення
- Workflow: https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/.github/workflows/backup.yml — дії за SHA
- Прогін: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46413849771
- Резервна копія: шифрування й строк зберігання: `gpg --symmetric --cipher-algo AES256` фразою `BACKUP_PASSPHRASE` (секрет середовища `production`), артефакт `supabase-backup` 7 днів; відкриті файли видаляються до завантаження, дамп у відкритому вигляді — ніде; копія не зберігається, якщо між дампами схеми й даних застосовано міграцію
- Резервна копія: тренування відновлення: https://github.com/markkern-hyra/therapy-scheduling/actions/runs/46404410312 (`scope=public`: `clients` 4/4, `holds` 3/3, `profiles` 9/9, `slots` 1452/1452, `client_insurance` 0/0; копія + відновлення ≈ 3 хв 40 с) і розділ https://github.com/markkern-hyra/therapy-scheduling/blob/63b1aa03a9fb3ac923448f55b9840d5d1f432b57/docs/runbook.md#8-відновлення-з-резервної-копії; `scope=all` не відновлюється (схема `auth` хмари новіша за CLI 2.120) — описано там само
- Асистент чергового: чернетка розбору: —
- Асистент чергового: межі, ліміти й вартість: —

### PM

—
