# Amanita system Builder — operator contract

> **Plan (read-only unless operator asks):** [`.cursor/plans/Amanita-system_builder.plan.md`](../../../.cursor/plans/Amanita-system_builder.plan.md)  
> **Propagation:** [builder-session/SKILL.md](../../../.cursor/skills/builder-session/SKILL.md) · [builder-operator-habits.mdc](../../../.cursor/rules/builder-operator-habits.mdc) · [session-starter.md](../core/session-starter.md)

Process-reminder правила для `builder_project: amanita-system` (focus `clients/`).  
**Продукт:** кит автоматизации сайтов WordPress/WooCommerce (LLM-процессы: manuals / prompts / skills / specs / templates + MCP/SSH).  
**Не путать** с блокчейн-профилями `amanita-bot` / `amanita-contracts` / `amanita-scripts` / `amanita-arweave` (focus под `amanita/`).  
**Alvasar** — вне очереди этого профиля (другая tenancy-модель / `clients.yaml`).  
P1/PA промпты — только [workflow.md](../core/workflow.md); не дублировать в plan.

---

## 1. `resolve-start-from-index` — старт только из индекса + active pkg

**Перед** batch-run, Build window или P3 Execute:

**Fixed plan:** `@attach` [`.cursor/plans/Amanita-system_builder.plan.md`](../../../.cursor/plans/Amanita-system_builder.plan.md) + workflow §P3/P6 в **этом** чате — **не** Build / Execute plan на файле ([fixed-builder-plan-execution.md](../guides/fixed-builder-plan-execution.md)).

1. Прочитать [`clients/tasks/bullrun-launch-index.md`](../../../clients/tasks/bullrun-launch-index.md) §«Актуальная точка».
2. Прочитать [`amanita-system-active-package.current.yaml`](../../../clients/tasks/amanita-system-active-package.current.yaml) → `package_file`, `activation`.
3. Из корня workspace:  
   `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --verify`  
   При `FAIL` — **стоп**; запустить **P1.3** / **PA+requirement** после авторства stories, не выдумывать очередь.
4. Следующую волну брать **только** из индекса, pkg/`--list`, или явной команды (`run_mode=…` из plan §safe-override).

**Запрещено:**

- Брать порядок из памяти или исполнять raw REQ без materialized story + task `README.md` + pkg.
- Invent `STORY-AMS-*` / epics без фактов из backlog / ROADMAP / REQ / SYSTEM-STATE.
- Путать nested `.git` в `clients/` (репозиторий amanita-system) с корневым DOGEstonia git или с `amanita/` blockchain.
- Трогать живые сайты / MCP write / SSH mutating без явного «да» владелицы ([GOVERNANCE](../../../clients/manuals/amanita/GOVERNANCE.md)).
- Коммитить клиентские папки (`Klava/`, …) вместе с системными правками (L100 / system-check).
- Копировать метод Zeya888 внутрь `clients/`.

---

## 2. `treat-missing-epic-as-not-decomposed` — эпик без task queue = не декомпозирован

Если `EPIC-AMS-*` появится в `clients/tasks/epics/`, но в bullrun **нет** Builder Queue task queue:

- Считать эпик **не декомпозированным**.
- **Не** начинать P3 Execute.
- Запустить **P1.1** + [`bullrun-epic-decompose.md`](../../../.cursor/commands/bullrun-epic-decompose.md) или **P1.3** для backlog story.

**Primary intakes:**

- **P1.3** `backlog_story` — keys `STORY-AMS-*` from backlog INDEX.
- **`requirement`** — `$requirementDoc` under `clients/tasks/` / future REQs when authored; themes from [`ROADMAP.md`](../../../clients/ROADMAP.md) / SYSTEM-STATE parking → REQ via PA (не дублировать текст в SYSTEM-STATE).

---

## 3. `sync-index-after-each-task` — индекс в той же итерации

После **каждого** закрытого task или story gate (и при **emit** новых `STORY-AMS-*`):

1. Обновить `bullrun-launch-index.md` и [`backlog-stories/INDEX.md`](../../../clients/tasks/backlog-stories/INDEX.md).
2. Обновить §«Актуальная точка».
3. Не откладывать sync на конец сессии.

---

## 4. `pick-input-mode-explicitly` — один режим входа на сессию

| `input_mode` | Якорь P1/P3/P4 | Когда (amanita-system) |
|--------------|----------------|------------------------|
| `backlog_story` | `@$storyFile` (`STORY-AMS-*`); опц. `@$backlogIndex` | **Primary default** после авторства story |
| `requirement` | `@$requirementDoc` | REQs / PA shaping из ROADMAP · SYSTEM-STATE |
| `epic_story` | `@$epicFile` (`EPIC-AMS-*`) | Когда эпик materialize |
| `run_mode=…` | gap list из `Amanita-system_builder.plan.md` §safe-override | Post-audit; **не** менять active pkg |

**Один режим на сессию.**

**Bootstrap marker t00:** methodology only — **не** P3 product work на marker.

**PA (до P1):** workflow §PA — shaping; без pkg и без P3.

**Stack:** WordPress/WooCommerce LLM kit in `clients/` (manuals, prompts, skills, specs, templates); `system-check.py`; MCP/SSH ops only with OP yes. Skill `wordpress-pro` (fallback `python-pro` for kit tools). Client site packs: Klava, FloouElixirs, Zeya888, Elenia, Carelika — **содержимое** кита, не отдельные Builder profiles. **Alvasar OOS.**

**hasUxPipeline:** false.

**Kit rules for builders:**

- Писать в системные пути кита (`manuals/`, `prompts/`, `skills/`, `specs/`, `templates/`, `knowledge/`, `tasks/`, `analysis/`, `ROADMAP.md`, …) — см. [DEVELOPMENT](../../../clients/manuals/amanita/DEVELOPMENT.md).
- Решения системы → [DECISIONS](../../../clients/manuals/amanita/DECISIONS.md); в P5 Decision log — ссылка, не дубль.
- P8 / push / правка сайта — только после «да» ([GOVERNANCE](../../../clients/manuals/amanita/GOVERNANCE.md)).

---

## 5. Date discipline (artifact dates)

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --print-utc-now
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --verify --check-dates
```

SSOT: [`guides/builder-artifact-dates.md`](../guides/builder-artifact-dates.md).

---

## Session checklist

```markdown
## Amanita-system session resolve

- verify: ok N paths | FAIL (→ author STORY / REQ shaping + P1 first)
- check-dates: ok / WARN / FAIL
- index: bullrun-launch-index §Актуальная точка
- active pkg: amanita-system-active-package.current.yaml → pkg-…
- skill: wordpress-pro
- kit: no live MCP/SSH mutate without OP yes; L100 system-only commits
- ≠ amanita-bot / contracts / scripts / arweave (blockchain)
- Alvasar OOS
- fixed plan: @attach Amanita-system_builder.plan.md — не Build
```

---

## 6. P1.3 / epic naming (appendix)

- Story keys: `STORY-AMS-*`
- Epic keys: `EPIC-AMS-*` when used
- Materialize under `clients/tasks/backlog-stories/` + tasks via P1.3
- Do not invent site-facing mutations; kit-layer changes only unless OP opens a client-folder wave with GOVERNANCE yes

## 7. requirement intake

When shaping from ROADMAP / SYSTEM-STATE / future REQs — analysis.mdc; name ≠ create stories until OP orders materialize / P1.3.

## 8. Cross-profile

| Profile | Relation |
|---------|----------|
| `amanita-bot` / `amanita-contracts` / `amanita-scripts` / `amanita-arweave` | **Другой продукт** (`amanita/` blockchain). Не смешивать очереди и коммиты. |
| `alvasar-backend` / `alvasar-ui` / `alvasar-gpt` | **Другая tenancy** под `clients/Alvasar`. Вне `amanita-system`. |
| `zeya888` | Сайт zeya888.me — не кит `clients/`. |
