# Здача WS11

Скорочення: WS (workshop — заняття курсу), PM (project manager — менеджер проєкту), SHA (Secure Hash Algorithm — тут: 40-символьний ідентифікатор коміту), URL (Uniform Resource Locator — адреса), SLO (Service Level Objective — ціль рівня сервісу), RPO/RTO (Recovery Point / Recovery Time Objective — скільки даних можна втратити і скільки продукт може не працювати), UAT (User Acceptance Testing — приймальне тестування), CI (continuous integration — автоматичні перевірки кожної зміни), PR (pull request — запит на злиття змін), MCP (Model Context Protocol — спосіб дати агенту інструменти зовнішнього сервісу).

## Дані

- Роль: dev
- Команда: property-workflows
- GitHub-логін: dmudryk
- Ваше репо: https://github.com/dmudryk/property-workflows
- SHA: 6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4
- Репо вимог PM: https://github.com/solomchaak/property-workflows-spec
- Прод-URL: https://property-workflows-bravo16.vercel.app
- Staging-URL: https://property-workflows-git-staging-bravo16.vercel.app

## PM

—

## Розробник

### D0 — умова прийняття

- `/api/health`: https://property-workflows-bravo16.vercel.app/api/health — `"db":"ok"`, `"sha"` = SHA `main` вище, `"env":"production"`, `"supabaseRef":"pnkwbzqfqhrkliqhakez"`
- Зелений прогін `smoke` на `main`: https://github.com/dmudryk/property-workflows/actions/runs/46154017968 (розклад, 28.11.2026; job `prod`: health `"sha":"6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4"`, `"env":"production"`, `"db":"ok"`)
- `accounts.zip` на SHA: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/accounts.zip
- Ролі тестових акаунтів: адміністратор — admin@example.test, pm-admin@example.test; менеджер — manager.a@example.test, manager.b@example.test, manager.c@example.test, pm-manager@example.test; вендор — vendor@example.test (ті самі акаунти й у базі staging, `npm run users:demo` з `.env.local` = staging)
- Версія `next`: next@16.4.6 (`npm ls next` на `main`)

### Середовища й реліз (трек A)

- Гілка `staging`: https://github.com/dmudryk/property-workflows/tree/staging
- Зміни з `main` у `staging`: лише `git merge --ff-only origin/main` і push (runbook, розділ 6), без окремих комітів: зараз `staging` = `main` = https://github.com/dmudryk/property-workflows/commit/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4 ; smoke деплою staging від цього fast-forward: https://github.com/dmudryk/property-workflows/actions/runs/45204217581
- Змінна лише для гілки `staging`: `APP_ENV` (Vercel → Preview → гілка `staging`) — поле `appEnv` у https://property-workflows-git-staging-bravo16.vercel.app/api/health (`"appEnv":"staging"`; на проді `null`)
- Проєкт Supabase для staging: `property-workflows-staging`; supabaseRef staging: `pqptodzkewlakfzumoos`; supabaseRef проду: `pnkwbzqfqhrkliqhakez`. У Vercel `NEXT_PUBLIC_SUPABASE_*` для Production — прод, для Preview (усі гілки) — staging; секретного ключа Supabase у Vercel немає (застосунок його не читає)
- Міграції в базу staging через CI: https://github.com/dmudryk/property-workflows/actions/runs/45145276113 — job `db-deploy-staging`: «Ціль міграцій: проєкт pqptodzkewlakfzumoos (staging)», «Apply migrations» — success (усі 11 міграцій у порожню базу), далі `db-deploy`: «Ціль міграцій: проєкт pnkwbzqfqhrkliqhakez (production)»; файл https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.github/workflows/ci.yml#L130 (PR #65)
- Workflow smoke деплою: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.github/workflows/smoke.yml — job `deploy`: адреса з `client_payload.url`, заголовок `x-vercel-protection-bypass` із секрету `VERCEL_AUTOMATION_BYPASS_SECRET` (PR #64)
- Зелений smoke на деплой staging: https://github.com/dmudryk/property-workflows/actions/runs/45155705929 — подія `repository_dispatch`, «Середовище: preview; гілка: staging», health `"appEnv":"staging"`, `"supabaseRef":"pqptodzkewlakfzumoos"`; після дрілу — https://github.com/dmudryk/property-workflows/actions/runs/45190158409 ; на коміті релізу — https://github.com/dmudryk/property-workflows/actions/runs/45204217581
- Smoke на деплой одного PR-preview: https://github.com/dmudryk/property-workflows/actions/runs/45171901277 — гілка `task/signals` (PR #74), health `"supabaseRef":"pqptodzkewlakfzumoos"` (preview ходить у базу staging)
- Доступ PM до staging: захист Vercel вимкнено (як з WS6) — відкриває всі preview, дані захищає вхід у застосунок і RLS; https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/runbook.md#де-що
- Реліз `v1.0.0`: https://github.com/dmudryk/property-workflows/releases/tag/v1.0.0
- Нотатки за категоріями: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.github/release.yml (мітки `ops`, `documentation`, `dependencies` на PR WS11)
- Прод на тегу: тег `v1.0.0` → `6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4`; `/api/health` проду → `"sha":"6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4"` — збігаються (той самий коміт і на `staging`)
- Приймання PM перед тегом: https://github.com/dmudryk/property-workflows/pull/79#issuecomment-7240533597 — «Приймання релізу (@solomchaak, 28.11.2026): staging https://property-workflows-git-staging-bravo16.vercel.app, сценарій не прогнано — прийнято без тестування» (примітка PM: завдання передано із запізненням, 28.11 — останній день перевірки PM). Між прийманням і тегом у `main` нічого не зливали

### Сигнали (трек B)

- Крок алерту: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.github/workflows/smoke.yml#L110 (job `prod`) і #L184 (job `deploy`) — `if: failure()`, токен і chat id із Secrets; без них — `::warning`, а не падіння; при відмові Telegram — HTTP-код і опис помилки без значень секретів
- Навмисно червоний прогін: https://github.com/dmudryk/property-workflows/actions/runs/45172514781 (`url` = `https://example.invalid`, «Алерт надіслано в Telegram»); червоний прогін дрілу — https://github.com/dmudryk/property-workflows/actions/runs/45184389841
- Знімок алерту: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/ops/alert-smoke-staging.png — що впало (smoke, job deploy), середовище (preview, гілка staging), адреса, коміт, посилання на прогін; токена й chat id на знімку немає
- Хто отримує алерт: Telegram-група команди «Stepline Alerts»: розробник, PM
- Трекер помилок: власний `onRequestError` → той самий Telegram: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/src/instrumentation.ts (PR #74); змінні `TELEGRAM_*` — у Vercel (Production, Preview), без `NEXT_PUBLIC_`
- Дані моделі в трекері: власний `onRequestError` — без заголовків, cookie, тіла запиту, `?query` і `error.message`: лише маршрут-шаблон `context.routePath`, назва помилки, digest і до 5 рядків стеку — https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/src/instrumentation.ts#L14 і #L56; тест https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/tests/instrumentation.test.ts
- Подія навмисної помилки: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/ops/server-error-staging.png — staging, `GET /api/ops/error-test (route, App Router)`, стек
- Тестовий маршрут прибрано чи закрито: закрито роллю адміністратора (решті — 404): https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/src/app/api/ops/error-test/route.ts, тест у `tests/instrumentation.test.ts` («не-адміністратору відповідає 404»), PR https://github.com/dmudryk/property-workflows/pull/74
- Журнал `llm.call`: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/src/lib/ai/llm-log.ts (+ `src/lib/log.ts` з дозволеним списком полів) — модель, затримка, токени, вартість, стан, fallback, версія промпту `docai-v2`, id запиту, маршрут-шаблон, код причини збою; рядок зі staging (Vercel Logs, 13:17:38 UTC): `{"event":"llm.call","route":"/runs/[id]","model":"nvidia/nemotron-3.5-super-vl:free","fallbackUsed":false,"state":"ok","latencyMs":4763,"inputTokens":670,"outputTokens":614,"costUsd":0,"promptVersion":"docai-v2",…}`
- Тест «без тексту користувача»: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/tests/llm-log.test.ts (маркери тексту документа, телефону, e-mail, cookie — у зайвих і підсунутих полях і на справжньому шляху `proposeDocument`) і зелений прогін CI https://github.com/dmudryk/property-workflows/actions/runs/45203532692 (CI на `main` = 6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4)

### Інцидент-дріл (трек C)

- Сценарій: хибне значення `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` лише для гілки `staging` (один змінений символ) + Redeploy; без міграцій і без видалення даних, прод і база проду не зачеплені; план до поломки — https://github.com/dmudryk/property-workflows/issues/76
- Сигнал і час: червоний smoke https://github.com/dmudryk/property-workflows/actions/runs/45184389841; поломка (деплой Ready) о 13:29:07 UTC, алерт о 13:29:21 UTC — від поломки до алерту 14 с; відновлення о 14:03:38 UTC (34,5 хв)
- Профіль «лише пропонує»: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.claude/settings.json (deny — кожен інструмент запису MCP Vercel і Supabase поіменно) + профіль сесії https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.claude/settings.incident.json (PR #75, виправлення за рев'ю — #80)
- MCP-конфіг: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.mcp.incident.json — Vercel (OAuth, без токенів) і Supabase з `read_only=true` і `project_ref` проєкту staging; у сесії Supabase MCP не підключали, а Vercel MCP повернув 403 для команди — дані про деплої агент брав з GitHub і з виводу Vercel CLI від людини (записано в заголовку стенограми)
- Стенограма розбору: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/incidents/2026-11-23-staging-bad-key-rca.md — дослівно (`/export`), із заголовком: дата, модель, версія, профіль, що агент міг і чого не міг, перевірка профілю (відмова на значення змінної й на відкат)
- Виправлення людиною, не агентом: розробник видалив перевизначення змінної для гілки `staging` і зробив Redeploy (Vercel CLI у своєму терміналі) — https://github.com/dmudryk/property-workflows/issues/76#issuecomment-7104091670, зелений smoke https://github.com/dmudryk/property-workflows/actions/runs/45190158409 ; коміту з виправленням немає (змінили лише змінну у Vercel, код не змінювався), задокументовано в PR https://github.com/dmudryk/property-workflows/pull/78 — postmortem, розділ «Усунення»: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/incidents/2026-11-23-staging-bad-key.md#усунення ; вади сигналів, знайдені дрілом, людина виправила в https://github.com/dmudryk/property-workflows/pull/77
- Postmortem: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/incidents/2026-11-23-staging-bad-key.md — хронологія з часом, вплив, причина з доказами, «що НЕ було причиною» (7 гіпотез), дії з власником (PR #78)
- Runbook: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/runbook.md
- Дія з postmortem → перевірка: https://github.com/dmudryk/property-workflows/pull/77 — `/api/health` називає змінну (`suspect`) і пише `health.check`, тести `tests/health.test.ts` червоніють на старому коді; job `prod` не дає хибних алертів від деплою staging; прогін CI на `main` після злиття: https://github.com/dmudryk/property-workflows/actions/runs/45199527400 (`tests/health.test.ts` у job `app`); прогін smoke від події `status` деплою staging https://github.com/dmudryk/property-workflows/actions/runs/45199937492 — job `prod` пише `notice` «Статус Vercel на e3e548e, а main на 81417db — це деплой не проду…» замість хибного алерту
- Розбір PM: https://github.com/dmudryk/property-workflows/pull/78#issuecomment-7240354345 — усі пункти ✅ (вплив мовою користувача, докази, без пошуку винних, дії з власником, runbook для «червоного smoke о 2-й ночі» і «бази на паузі»); дві необов'язкові поради — в issue https://github.com/dmudryk/property-workflows/issues/81 (після тегу `v1.0.0`, щоб не зливати в `main` між прийманням і тегом); відповідь https://github.com/dmudryk/property-workflows/pull/78#issuecomment-7255282221

### Ланцюг постачання (трек D)

- `dependabot.yml`: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.github/dependabot.yml — npm і github-actions, щотижня, `cooldown` (7 / мажорні 30 днів), групи; `ignore` для supabase 3.x, `@vitest/eslint-plugin` ≥ 1.6.28 і мажорних typescript, eslint, @types/node — з коментарями
- Dependabot запускався: https://github.com/dmudryk/property-workflows/pull/67 (групове, 21 оновлення), https://github.com/dmudryk/property-workflows/pull/71 (безпекове next 16.4.5), https://github.com/dmudryk/property-workflows/pull/73 (злито)
- `.npmrc`: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.npmrc — `min-release-age=7` (npm 11.11 читає: `before` = сьогодні − 7 днів)
- Дії за SHA: https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/.github/workflows/ci.yml — `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`, `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0`, `supabase/setup-cli@689adcfb80d947100a1eab127289b97d1fb07b13 # v3.2.0` у всіх workflow (PR #63)
- Push protection і CodeQL: push protection — увімкнено (`secret_scanning_push_protection: enabled`); CodeQL default setup — `configured` (JavaScript/TypeScript, Actions), прогін https://github.com/dmudryk/property-workflows/actions/runs/45178572825; знімок Advanced Security (Dependabot) — https://github.com/dmudryk/property-workflows/blob/6165fe4cf02ec3b12576c33e15fe5133fd6cd7b4/docs/ops/code-security.png
- `next` ≥ 16.4.5: https://github.com/dmudryk/property-workflows/pull/72 — коміт групового PR Dependabot #67 (next 16.4.3 → 16.4.6) + виправлення `ERESOLVE` на Vercel (`@vitest/eslint-plugin` 1.6.27, `vercel.json` з `npm ci`); злито, CI і деплой Vercel зелені; прод на 16.4.6

## Бонус

—
