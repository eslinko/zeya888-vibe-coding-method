# Connector Builder — operator contract

> **Plan (read-only unless operator asks):** [`.cursor/plans/Connector_builder.plan.md`](../../../.cursor/plans/Connector_builder.plan.md)  
> **Propagation:** [builder-session/SKILL.md](../../../.cursor/skills/builder-session/SKILL.md) · [builder-operator-habits.mdc](../../../.cursor/rules/builder-operator-habits.mdc) · [session-starter.md](../core/session-starter.md)

Process-reminder правила для `builder_project: connector` (focus `doge-connector/`).  
**Alias ≠ folder:** `connector` → `doge-connector/`. Own nested `.git` (relocated from `wallet POC/connector`).  
P1/PA промпты — только [workflow.md](../core/workflow.md); не дублировать в plan.

---

## 1. `resolve-start-from-index` — старт только из индекса + active pkg

**Перед** batch-run, Build window или P3 Execute:

**Fixed plan:** `@attach` [`.cursor/plans/Connector_builder.plan.md`](../../../.cursor/plans/Connector_builder.plan.md) + workflow §P3/P6 в **этом** чате — **не** Build / Execute plan на файле ([fixed-builder-plan-execution.md](../guides/fixed-builder-plan-execution.md)).

1. Прочитать [`doge-connector/docs/tasks/bullrun-launch-index.md`](../../../doge-connector/docs/tasks/bullrun-launch-index.md) §«Актуальная точка».
2. Прочитать [`connector-active-package.current.yaml`](../../../doge-connector/docs/tasks/connector-active-package.current.yaml) → `package_file`, `activation`.
3. Из корня workspace:  
   `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project connector --verify`  
   При `FAIL` — **стоп**; запустить **P1.3** / **PA+requirement** после авторства stories, не выдумывать очередь.
4. Следующую волну брать **только** из индекса, pkg/`--list`, или явной команды (`run_mode=…` из plan §safe-override).

**Запрещено:**

- Брать порядок из памяти или исполнять raw REQ без materialized story + task `README.md` + pkg.
- Invent `STORY-CONN-*` / epics без фактов из backlog / REQ.
- Путать nested `.git` в `doge-connector/` с корневым DOGEstonia git.

---

## 2. `treat-missing-epic-as-not-decomposed` — эпик без task queue = не декомпозирован

Если `EPIC-CONN-*` появится в `doge-connector/docs/tasks/epics/`, но в bullrun **нет** Builder Queue task queue:

- Считать эпик **не декомпозированным**.
- **Не** начинать P3 Execute.
- Запустить **P1.1** + [`bullrun-epic-decompose.md`](../../../.cursor/commands/bullrun-epic-decompose.md) или **P1.3** для backlog story.

**Primary intakes:**

- **P1.3** `backlog_story` — keys `STORY-CONN-*` from backlog INDEX.
- **`requirement`** — `$requirementDoc` under `doge-connector/docs/requirements/` (01 / 02 Present).

---

## 3. `sync-index-after-each-task` — индекс в той же итерации

После **каждого** закрытого task или story gate (и при **emit** новых `STORY-CONN-*`):

1. Обновить `bullrun-launch-index.md` и [`backlog-stories/INDEX.md`](../../../doge-connector/docs/tasks/backlog-stories/INDEX.md).
2. Обновить §«Актуальная точка».
3. Не откладывать sync на конец сессии.

---

## 4. `pick-input-mode-explicitly` — один режим входа на сессию

| `input_mode` | Якорь P1/P3/P4 | Когда (connector) |
|--------------|----------------|-------------------|
| `backlog_story` | `@$storyFile` (`STORY-CONN-*`); опц. `@$backlogIndex` | **Primary default:** после авторства story |
| `requirement` | `@$requirementDoc` | REQs under `doge-connector/docs/requirements/` |
| `epic_story` | `@$epicFile` (`EPIC-CONN-*`) | Когда эпик materialize |
| `run_mode=…` | gap list из `Connector_builder.plan.md` §safe-override | Post-audit; **не** менять active pkg |

**Один режим на сессию.**

**Bootstrap marker t00:** methodology only — **не** P3 product work на marker.

**PA (до P1):** workflow §PA — shaping; без pkg и без P3.

**Stack:** Vite + TypeScript + Vitest + Playwright + viem in `doge-connector/`; skill `typescript-pro` (fallback `javascript-pro`).

**hasUxPipeline:** false — не spa UI-0..UI-3 (Markstack / UX ZIP отдельно).

---

## 5. Date discipline (artifact dates)

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --print-utc-now
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project connector --verify --check-dates
```

SSOT: [`guides/builder-artifact-dates.md`](../guides/builder-artifact-dates.md).

---

## Session checklist

```markdown
## Connector session resolve

- verify: ok N paths | FAIL (→ author STORY / REQ shaping + P1 first)
- check-dates: ok / WARN / FAIL
- index: bullrun-launch-index §Актуальная точка
- active pkg: connector-active-package.current.yaml → pkg-…
- skill: typescript-pro
- fixed plan: @attach Connector_builder.plan.md — не Build
```

---

## 6. P1.3 / epic naming (appendix)

- Story keys: `STORY-CONN-*`  
- Epic keys: `EPIC-CONN-*` when used  
- Materialize under `doge-connector/docs/tasks/backlog-stories/` + tasks via P1.3  
- Do not invent encoding / MetaMask verify semantics beyond arch/REQ locks

## 7. requirement intake

When shaping from `doge-connector/docs/requirements/` — analysis.mdc; name ≠ create stories until OP orders materialize / P1.3.
