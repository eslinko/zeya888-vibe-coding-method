# Мануал: Builder Queue и `builder_resolve_queue.py`

Коротко: **очередь из YAML**, **команды**, **сессия в Cursor**. Контракт — [`input-package-spec.md`](../specs/input-package-spec.md); реестр путей — [`profiles.yaml`](../specs/profiles.yaml).

---

## 0. Откуда всё читается

1. Выберите `--project` (`gateway`, `gpt`, `identity`, `spa`, `taxonomy`, …).
2. Скрипт читает `{tasks_dir}/*-active-package.current.yaml` → `package_file` → `pkg-*.yaml`.
3. Запуск **из корня workspace** (где есть `docs/methodology/Zeya888-builder-queue/specs/profiles.yaml`).

```bash
cd /путь/к/DOGEstonia
```

---

## 1. Обычная сессия (пошагово)

### Шаг 1 — verify

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project gateway --verify
```

Успех: `ok N paths (project=gateway, pkg …)`.

**Дисциплина дат (P1 scaffold / перед story Done):**

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --print-utc-now
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project gateway --verify --check-dates
```

| Режим | Exit code | Поведение |
|-------|-----------|-----------|
| `--verify --check-dates` | 0 | ok paths; только WARN (grandfather allowlist) допустим |
| `--verify --check-dates` | 1 | есть FAIL — стоп P2/P3 |
| `--verify --check-dates --strict-dates` | 1 | allowlist игнорируется; remediation mode |

SSOT: [`guides/builder-artifact-dates.md`](../guides/builder-artifact-dates.md) · allowlist: [`date-gate-grandfather.txt`](../specs/date-gate-grandfather.txt).

### Шаг 2 — build window

**Gateway (по story):**

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project gateway \
  --write-build-window --story-key STORY-M2-14-01
```

**GPT (плоский срез):**

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project gpt \
  --write-build-window --window-flat-start 1 --window-flat-end 3
```

**Stdout (пример для gpt):** `ok build-window` → `build_window_abs:` (Cmd+click в терминале) → `quick_open_basename:` / `quick_open_pointer:` (для **Cmd+P**, без обрезки `GPT UI` → `UI`) → symlink `gpt-active-packages/latest-cursor-build-window.md` → `cursor_attach: @…`. **Не** вставляйте полный путь в Go-to-File — IDE обрезает на пробеле.

### Шаг 3 — Cursor

Подключите `@.cursor/plans/{Gateway|GPT}_builder.plan.md` и сгенерированное окно из `run-reports/*-build-windows/`. См. [workflow.md](../core/workflow.md) P2 (окно) и P3 (execution).

### Шаг 4 — после story

Story parent AC / epic AC по pipeline проекта. Следующая story — снова шаг 2.

### Шаг 5 — смена pkg

Снова verify + write-build-window.

---

## 2. Команды (копипаст)

Замените `{proj}` на `gateway` или `gpt`.

| Задача | Команда |
|--------|---------|
| Verify | `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project {proj} --verify` |
| Verify + dates | `… --project {proj} --verify --check-dates` |
| UTC now (P1/P3) | `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --print-utc-now` |
| Strict dates | `… --verify --check-dates --strict-dates` |
| List | `… --project {proj} --list` |
| ACTIVE_TASK_PATH | `… --project {proj} --export-active-task-path` |
| Next path | `… --project {proj} --print-next` |
| Next + skip N | `… --print-next --skip N` |
| Next pointer file | `… --project {proj} --write-next-pointer` |
| Window by story-key | `… --write-build-window --story-key STORY-…` |
| Window by story-index | `… --write-build-window --story-index 2` |
| Flat slice | `… --write-build-window --window-flat-start A --window-flat-end B` |
| GPT gim slice | `… --project gpt --write-build-window --gim-slice GIM-102,GIM-103` |
| Custom out path | добавить `--build-window-out path/from/repo/root.md` |

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --help
```

---

## 3. Режимы `--write-build-window`

Ровно **один** из: `--story-key`, `--story-index`, `--window-flat-start`, `--gim-slice` (gpt).

Окна **не SSOT** — перегенерировать после смены pkg.

---

## 4. Профиль `identity` (epic-first)

**Вход:** `input_mode=epic_story` → `EPIC-IDS-*.md`; `input_mode=requirement` → `docs/requirements/NN-*.md` (эпик подбирается из индекса). Операторский контракт — [identity-operator-contract.md](../contracts/identity-operator-contract.md). Маршрут — [workflow.md](../core/workflow.md) §P1/P2/P3.

**Перед run:** `bullrun-launch-index.md` + `identity-active-package.current.yaml` + `--verify`. Эпик без строки в индексе → decompose, не execute.

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project identity --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project identity --list
```

До первого P1 (нет `package_file` в `identity-active-package.current.yaml`) **verify и list ожидаемо FAIL** — норма.

### Build window

**Одна Story:**

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project identity \
  --write-build-window --story-key STORY-IDS-01-02-appconfig
```

**Весь эпик** (все README в активном pkg, flat `1..K`):

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project identity \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Execution: `@$epicFile` + build window; pipeline — `doge-identity-service/docs/tasks/ids-epic-execution-pipeline.md`.

---

## 5. Профиль `spa`

`--project spa` — активен. До первого **P1.3** `pkg-bootstrap-pending.yaml` даёт пустую очередь; `--verify` → **FAIL** (ожидаемо). После P1 — flat window: `--write-build-window --window-flat-start 1 --window-flat-end N`. Контракт: [spa-operator-contract.md](../contracts/spa-operator-contract.md). Runtime plan: `.cursor/plans/Spa_builder.plan.md`.

**UI Visual Pipeline (visual pkg):** SSOT процесса — [guides/spa-ui-visual-pipeline.md](../guides/spa-ui-visual-pipeline.md). Build window **автоматически** вставляет блок из [workflow.md](../core/workflow.md) §P3 spa UI appendix (`ui_gate`, `@mockup`, UI-0..UI-3). Флаг `--ui-appendix auto|force|off` (default `auto`). P3 шаг **0b:** `cd spa-app && npx puppeteer browsers install chrome` + `npm run <puppeteer_gate>` — см. [frontend-run-and-environment.md](../../../spa-app/docs/runtime-docs/frontend-run-and-environment.md) §8 и [spa-story-execution-pipeline.md](../../../spa-app/docs/tasks/spa-story-execution-pipeline.md) §P3 attach checklist.

---

## 5b. Профиль `scripts` (operator tooling)

`--project scripts` — активен (scope: `EPIC-SCR-02-tooling`). Active pkg: `pkg-000005-wfconsole` → **ok 6 paths**. Capybara work — профиль `capybara`. Контракт: [scripts-operator-contract.md](../contracts/scripts-operator-contract.md). Runtime plan: `.cursor/plans/Scripts_builder.plan.md`.

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project scripts --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project scripts --list
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project scripts \
  --write-build-window --story-key STORY-SCR-WFCONSOLE-01-workflow-prompt-console
```

Pipeline — [scripts-story-execution-pipeline.md](../../../scripts/docs/tasks/scripts-story-execution-pipeline.md).

---

## 5c. Профиль `capybara` (Vue 3 + Node monolith + CLI)

`--project capybara` — активен. Active pkg: `pkg-000007-capy-05-charge` → **ok 9 paths**. Контракт: [capybara-operator-contract.md](../contracts/capybara-operator-contract.md). Runtime plan: `.cursor/plans/Capybara_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле.

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project capybara --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project capybara --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project capybara \
  --write-build-window --story-key STORY-SCR-CAPY-05-charge-child-to-pool-with-split
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project capybara \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `npx mocha scripts/tests/unit/capybara/**/*.test.js --config scripts/tests/.mocharc.json`. Pipeline — [capybara-story-execution-pipeline.md](../../../capybara/docs/tasks/capybara-story-execution-pipeline.md). New profile SSOT: [add-builder-profile.md](../guides/add-builder-profile.md).

---

## 5d. Профиль `landing` (Astro + TypeScript + Tailwind)

`--project landing` — активен. Active pkg: `pkg-000000-bootstrap` → **ok 1 paths** (profile marker). Контракт: [landing-operator-contract.md](../contracts/landing-operator-contract.md). Runtime plan: `.cursor/plans/Landing_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** P1.1 EPIC-01 INFRA from [bullrun-landing-index.md](../../../landing/docs/tasks/bullrun-landing-index.md).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project landing --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project landing --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project landing \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd landing && npm run build` (FAIL until INFRA-1). Pipeline — [landing-story-execution-pipeline.md](../../../landing/docs/tasks/landing-story-execution-pipeline.md).

---

## 5e. Профиль `zeya888` (WordPress / PHP — focus `zeya888.me`)

`--project zeya888` — активен. Active pkg: `pkg-000000-20260814-bootstrap` → **ok 1 paths** (profile marker). Контракт: [zeya888-operator-contract.md](../contracts/zeya888-operator-contract.md). Runtime plan: `.cursor/plans/Zeya888_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-ZEYA-BUG-*` from audit → P1.3. Schema: [BUG-STORY-SCHEMA.md](../../../zeya888.me/docs/tasks/backlog-stories/BUG-STORY-SCHEMA.md).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project zeya888 --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project zeya888 --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project zeya888 \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd zeya888.me && php -v`. Pipeline — [zeya888-story-execution-pipeline.md](../../../zeya888.me/docs/tasks/zeya888-story-execution-pipeline.md).

---

## 5f. Профиль `arweave` (Node.js Arweave / cryptography — focus `dogestonia-arweave-uploader`)

`--project arweave` — активен. Active pkg: `pkg-000000-20260902-bootstrap` → **ok 1 paths** (profile marker). Контракт: [arweave-operator-contract.md](../contracts/arweave-operator-contract.md). Runtime plan: `.cursor/plans/Arweave_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-AU-*` from REQ-AU → P1.3, или `input_mode=requirement` на REQ-AU-*. Requirements: [INDEX.md](../../../dogestonia-arweave-uploader/docs/requirements/INDEX.md).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project arweave --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project arweave --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project arweave \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd dogestonia-arweave-uploader && node -v`. Pipeline — [arweave-story-execution-pipeline.md](../../../dogestonia-arweave-uploader/docs/tasks/arweave-story-execution-pipeline.md).

---

## 5g. Профиль `dogestonia` (React Native / Expo — focus `dogestonia-app`)

`--project dogestonia` — активен. Active pkg: `pkg-000000-20260902-bootstrap` → **ok 1 paths** (profile marker). Контракт: [dogestonia-operator-contract.md](../contracts/dogestonia-operator-contract.md). Runtime plan: `.cursor/plans/DOGEstonia_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `EPIC-DOGE-*` / `STORY-DOGE-*` from REQ-APP → P1, или `input_mode=requirement` на REQ-APP-*. UX: spa-ui-visual-pipeline (`hasUxPipeline: true`). Requirements: [INDEX.md](../../../dogestonia-app/docs/requirements/INDEX.md).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project dogestonia --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project dogestonia --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project dogestonia \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd dogestonia-app && npx expo doctor` (FAIL until Expo scaffold). Pipeline — [dogestonia-story-execution-pipeline.md](../../../dogestonia-app/docs/tasks/dogestonia-story-execution-pipeline.md).

---

## 5h. Профиль `aibridge` (Python Responses bridge — focus `doge-ai-bridge`)

`--project aibridge` — активен. Active pkg: `pkg-000000-20260910-bootstrap` → **ok 1 paths** (profile marker). Контракт: [aibridge-operator-contract.md](../contracts/aibridge-operator-contract.md). Runtime plan: `.cursor/plans/aibridge_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** `input_mode=requirement` на REQ-01, или author `STORY-AIBRIDGE-*` → P1.3. **Не** смешивать с `gpt`. Remote: https://github.com/DOGE-Complaints/doge-ai-bridge. REQ: [REQ-01](../../../doge-ai-bridge/docs/requirements/REQ-01-doge-ai-bridge-runtime.md).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project aibridge --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project aibridge --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project aibridge \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd doge-ai-bridge && python3 -V`. Pipeline — [aibridge-story-execution-pipeline.md](../../../doge-ai-bridge/docs/tasks/aibridge-story-execution-pipeline.md).

---

## 5i. Профиль `zeya888-brand` (Astro + TypeScript + Tailwind — focus `zeya888`; не `zeya888.me`)

`--project zeya888-brand` — активен. Active pkg: `pkg-000000-20260918-bootstrap` → **ok 1 paths** (profile marker). Контракт: [zeya888-brand-operator-contract.md](../contracts/zeya888-brand-operator-contract.md). Runtime plan: `.cursor/plans/Zeya888-Brand_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-ZBRAND-*` → P1.3. **Не** путать с `zeya888` / `zeya888.me`. Remote: https://github.com/eslinko/zeya888 (`dev`).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project zeya888-brand --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project zeya888-brand --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project zeya888-brand \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd zeya888 && npm run build`. Pipeline — [zeya888-brand-story-execution-pipeline.md](../../../zeya888/docs/tasks/zeya888-brand-story-execution-pipeline.md).

---

## 5j. Профиль `threads` (Python 3.11 + FastAPI + uvicorn + httpx — focus `doge-threads`; alias ≠ folder)

`--project threads` — активен. Active pkg: `pkg-000000-20260919-bootstrap` → **ok 1 paths** (profile marker). Контракт: [threads-operator-contract.md](../contracts/threads-operator-contract.md). Runtime plan: `.cursor/plans/Threads_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-THREADS-*` → P1.3. Remote: https://github.com/DOGE-Complaints/doge-threads (`dev`).

### Verify / list

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project threads --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project threads --list
```

### Build window

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project threads \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd doge-threads && python3 -m pytest -q`. Pipeline — [threads-story-execution-pipeline.md](../../../doge-threads/docs/tasks/threads-story-execution-pipeline.md).

## 5k. Профиль `floou` (Solidity / LSP7 token — focus `Floou/`)

`--project floou` — активен. Active pkg: `pkg-000000-20261016-bootstrap` → **ok 1 paths** (profile marker). Контракт: [floou-operator-contract.md](../contracts/floou-operator-contract.md). Runtime plan: `.cursor/plans/Floou_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-FLOOU-*` → P1.3. Alias `floou` → `Floou/`. Remote: https://github.com/eslinko/floou.git (`dev`).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project floou --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project floou --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project floou \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd Floou && ls`. Pipeline — [floou-story-execution-pipeline.md](../../../Floou/docs/tasks/floou-story-execution-pipeline.md).

## 5l. Профиль `alvasar-backend` (Python API — nested `clients/Alvasar/backend/`)

`--project alvasar-backend` — активен. Active pkg: `pkg-000000-20261024-bootstrap` → **ok 1 paths** (profile marker). Контракт: [alvasar-backend-operator-contract.md](../contracts/alvasar-backend-operator-contract.md). Runtime plan: `.cursor/plans/Alvasar-Backend_builder.plan.md` (portable copy: `clients/Alvasar/.cursor/plans/`). **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-ALVB-*` → P1.3. Client: [client-tenancy.md](../guides/client-tenancy.md). Remote: https://github.com/eslinko/alvasar.git (`dev`).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-backend --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-backend --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-backend \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd clients/Alvasar/backend && ls`. Pipeline — [alvasar-backend-story-execution-pipeline.md](../../../clients/Alvasar/backend/docs/tasks/alvasar-backend-story-execution-pipeline.md).

## 5m. Профиль `alvasar-ui` (React Native Web — nested `clients/Alvasar/ui/`)

`--project alvasar-ui` — активен. Active pkg: `pkg-000000-20261024-bootstrap` → **ok 1 paths** (profile marker). Контракт: [alvasar-ui-operator-contract.md](../contracts/alvasar-ui-operator-contract.md). Runtime plan: `.cursor/plans/Alvasar-UI_builder.plan.md` (portable copy: `clients/Alvasar/.cursor/plans/`). **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-ALVU-*` → P1.3. **hasUxPipeline:** false. Remote: https://github.com/eslinko/alvasar.git (`dev`).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-ui --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-ui --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-ui \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd clients/Alvasar/ui && ls`. Pipeline — [alvasar-ui-story-execution-pipeline.md](../../../clients/Alvasar/ui/docs/tasks/alvasar-ui-story-execution-pipeline.md).

## 5n. Профиль `alvasar-gpt` (GPT Instructions — nested `clients/Alvasar/gpt/`)

`--project alvasar-gpt` — активен. Active pkg: `pkg-000000-20261115-bootstrap` → **ok 1 paths** (profile marker). Контракт: [alvasar-gpt-operator-contract.md](../contracts/alvasar-gpt-operator-contract.md). Runtime plan: `.cursor/plans/Alvasar-GPT_builder.plan.md` (portable copy: `clients/Alvasar/.cursor/plans/`). **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-ALVG-*` → P1.3. Skill `openai-custom-gpt-builder` (as GPT UI). **hasUxPipeline:** false. Instruction bodies Absent until explicit create. Remote: https://github.com/eslinko/alvasar.git (`dev`).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-gpt --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-gpt --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project alvasar-gpt \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd clients/Alvasar/gpt && ls`. Pipeline — [alvasar-gpt-story-execution-pipeline.md](../../../clients/Alvasar/gpt/docs/tasks/alvasar-gpt-story-execution-pipeline.md).

## 5o. Профиль `telegram` (Python Telegram transport — focus `doge-telegram/`)

`--project telegram` — активен. Active pkg: `pkg-000000-20261031-bootstrap` → **ok 1 paths** (profile marker). Контракт: [telegram-operator-contract.md](../contracts/telegram-operator-contract.md). Runtime plan: `.cursor/plans/Telegram_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-TELEGRAM-*` → P1.3. Product: doge-telegram-channel → doge-ai-bridge `/v1/channel/*`. Remote: https://github.com/DOGE-Complaints/doge-telegram.git (`dev`).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project telegram --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project telegram --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project telegram \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd doge-telegram && python3 -V`. Pipeline — [telegram-story-execution-pipeline.md](../../../doge-telegram/docs/tasks/telegram-story-execution-pipeline.md).

---

## 5p. Профиль `amanita-bot` (Python Telegram+API — nested peer `amanita/bot/`)

`--project amanita-bot` — активен. Active pkg: `pkg-000000-20261120-bootstrap` → **ok 1 paths** (profile marker). Контракт: [amanita-bot-operator-contract.md](../contracts/amanita-bot-operator-contract.md). Runtime plan: `.cursor/plans/Amanita-Bot_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-AMBOT-*` → P1.3. **Layout:** nested peer monorepo under `amanita/` — **not** `clients.yaml` / Root card. Do not confuse with flat `scripts` / `arweave` keys.

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-bot --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-bot --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-bot \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd amanita/bot && python3 -V`. Pipeline — [amanita-bot-story-execution-pipeline.md](../../../amanita/bot/docs/tasks/amanita-bot-story-execution-pipeline.md).


## 5q. Профиль `amanita-contracts` (Solidity / Hardhat — nested peer `amanita/contracts/`)

`--project amanita-contracts` — активен. Active pkg: `pkg-000000-20261120-bootstrap` → **ok 1 paths** (profile marker). Контракт: [amanita-contracts-operator-contract.md](../contracts/amanita-contracts-operator-contract.md). Runtime plan: `.cursor/plans/Amanita-Contracts_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-AMCTR-*` → P1.3. **Layout:** nested peer monorepo under `amanita/` — **not** `clients.yaml` / Root card. Do not confuse with flat `scripts` / `arweave` keys.

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-contracts --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-contracts --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-contracts \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd amanita && npx hardhat --version`. Pipeline — [amanita-contracts-story-execution-pipeline.md](../../../amanita/contracts/docs/tasks/amanita-contracts-story-execution-pipeline.md).


## 5r. Профиль `amanita-scripts` (Node deploy/catalog — nested peer `amanita/scripts/`)

`--project amanita-scripts` — активен. Active pkg: `pkg-000000-20261120-bootstrap` → **ok 1 paths** (profile marker). Контракт: [amanita-scripts-operator-contract.md](../contracts/amanita-scripts-operator-contract.md). Runtime plan: `.cursor/plans/Amanita-Scripts_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-AMSCR-*` → P1.3. **Layout:** nested peer monorepo under `amanita/` — **not** `clients.yaml` / Root card. Do not confuse with flat `scripts` / `arweave` keys.

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-scripts --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-scripts --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-scripts \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd amanita/scripts && ls`. Pipeline — [amanita-scripts-story-execution-pipeline.md](../../../amanita/scripts/docs/tasks/amanita-scripts-story-execution-pipeline.md).


## 5s. Профиль `amanita-arweave` (Node Arweave uploader — nested peer `amanita/arweave-uploader/`)

`--project amanita-arweave` — активен. Active pkg: `pkg-000000-20261120-bootstrap` → **ok 1 paths** (profile marker). Контракт: [amanita-arweave-operator-contract.md](../contracts/amanita-arweave-operator-contract.md). Runtime plan: `.cursor/plans/Amanita-Arweave_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-AMARW-*` → P1.3. **Layout:** nested peer monorepo under `amanita/` — **not** `clients.yaml` / Root card. Do not confuse with flat `scripts` / `arweave` keys.

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-arweave --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-arweave --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-arweave \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd amanita/arweave-uploader && node -v`. Pipeline — [amanita-arweave-story-execution-pipeline.md](../../../amanita/arweave-uploader/docs/tasks/amanita-arweave-story-execution-pipeline.md).

## 5t. Профиль `connector` (Vite+TS+Vitest+Playwright+viem — focus `doge-connector/`; alias ≠ folder)

`--project connector` — активен. Active pkg: `pkg-000000-20261126-bootstrap` → **ok 1 paths** (profile marker). Контракт: [connector-operator-contract.md](../contracts/connector-operator-contract.md). Runtime plan: `.cursor/plans/Connector_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-CONN-*` → P1.3 (REQs Present under `doge-connector/docs/requirements/`). **Alias ≠ folder:** `connector` → `doge-connector/` (own nested `.git`).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project connector --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project connector --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project connector \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd doge-connector && npm test`. Pipeline — [connector-story-execution-pipeline.md](../../../doge-connector/docs/tasks/connector-story-execution-pipeline.md).

## 5u. Профиль `amanita-system` (WordPress/WooCommerce LLM kit — focus `clients/`; ≠ blockchain amanita-*; Alvasar OOS)

`--project amanita-system` — активен. Active pkg: `pkg-000000-20261203-bootstrap` → **ok 1 paths** (profile marker). Контракт: [amanita-system-operator-contract.md](../contracts/amanita-system-operator-contract.md). Runtime plan: `.cursor/plans/Amanita-system_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-AMS-*` → P1.3 (ROADMAP / SYSTEM-STATE via PA). **tasks_dir override:** `clients/tasks` (нет `clients/docs/`). Own nested `.git` (repo amanita-system).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd clients && python3 -I -B templates/tools/system-check.py`. Pipeline — [amanita-system-story-execution-pipeline.md](../../../clients/tasks/amanita-system-story-execution-pipeline.md).

## 5v. Профиль `doge-pay` (WordPress plugin PHP — focus `doge-pay/`)

`--project doge-pay` — активен. Active pkg: `pkg-000000-20261218-bootstrap` → **ok 1 paths** (profile marker). Контракт: [doge-pay-operator-contract.md](../contracts/doge-pay-operator-contract.md). Runtime plan: `.cursor/plans/Doge-Pay_builder.plan.md`. **Fixed plan:** @attach + workflow §P3/P6 — не Build на файле. **Next:** author `STORY-DOGEPAY-*` → P1.3. Own nested `.git` (https://github.com/DOGE-Complaints/doge-pay.git; empty at bootstrap).

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project doge-pay --verify
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project doge-pay --list
```

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project doge-pay \
  --write-build-window --window-flat-start 1 --window-flat-end K
```

`K` — из `--list`. Tests: `cd doge-pay && php -v`. Pipeline — [doge-pay-story-execution-pipeline.md](../../../doge-pay/docs/tasks/doge-pay-story-execution-pipeline.md).

## 6. Профиль `taxonomy` (queueless meta-script)

**Taxonomy Cycle Builder** — ручной цикл обновления меток (телеметрия → решения → патчи gateway + spa). **Не** pkg-очередь: нет `--list`, `--write-build-window`, `pkg-*.yaml`.

Runtime plan: [`.cursor/plans/Taxonomy_builder.plan.md`](../../../../.cursor/plans/Taxonomy_builder.plan.md)  
Runbook: `doge-complaints-gateway/docs/runtime-docs/appendix/taxonomy-update-process-ru.md`

### Verify (единственная CLI-команда для профиля)

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project taxonomy --verify
```

Успех: `ok taxonomy verify (N paths)` — plan + scripts + schema + `taxonomy-cycles/README.md` на диске.

Любой другой флаг → ошибка: *«Профиль taxonomy (queueless) поддерживает только --verify»*.

### Запуск цикла в Cursor

```text
@.cursor/plans/Taxonomy_builder.plan.md
@doge-complaints-gateway/docs/runtime-docs/appendix/taxonomy-update-process-ru.md
Taxonomy cycle TC0–TC7. cycle_id=YYYYMMDD. Claims из кода.
```

**Зависимости:** GW-L10N-03 (`POST /telemetry/label-misses`); SPA-отправитель telemetry (GL-5) — отдельная spa-задача. До GL-5 operational cycle (TC1+) ждёт живых misses или ручного POST.

---

## 7. Troubleshooting

| Симптом | Действие |
|---------|----------|
| Нет указателя / пакета | Проверить `*-active-package.current.yaml` |
| FAIL verify | Исправить пути в pkg |
| IDE не находит окно после `write-build-window` | **Cmd+P:** `latest-cursor-build-window` или `gpt-cursor-build-window--flat-…`; либо Cmd+click `build_window_abs:` / `vscode_file_uri:`; либо открыть `gpt-active-packages/latest-cursor-build-window.md` (symlink). Не вставлять `UI/docs/…` — это обрезанный путь |
| story_key не найден | Точное совпадение с YAML |
| Неизвестный --project | Список ключей в `profiles.yaml` |

---

## 8. Override в Build plan

YAML — default. Hardcoded override в `*_builder.plan.md` — только по **явной** команде оператора в чате. После mini-wave — убрать override, снова verify + list.

---

## 9. Связанные файлы

| Файл | Зачем |
|------|-------|
| [`profiles.yaml`](../specs/profiles.yaml) | Пути per project |
| [`builder_resolve_queue.py`](./builder_resolve_queue.py) | CLI |
| [`session-starter.md`](../core/session-starter.md) | Phase 0 |
