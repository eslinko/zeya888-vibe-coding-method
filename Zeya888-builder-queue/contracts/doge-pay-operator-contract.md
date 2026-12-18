# Doge-Pay Builder — operator contract

> **Plan (read-only unless operator asks):** [`.cursor/plans/Doge-Pay_builder.plan.md`](../../../.cursor/plans/Doge-Pay_builder.plan.md)  
> **Propagation:** [builder-session/SKILL.md](../../../.cursor/skills/builder-session/SKILL.md) · [builder-operator-habits.mdc](../../../.cursor/rules/builder-operator-habits.mdc) · [session-starter.md](../core/session-starter.md)

Process-reminder правила для `builder_project: doge-pay` (focus `doge-pay/`).  
**Продукт:** WordPress plugin (PHP). Remote https://github.com/DOGE-Complaints/doge-pay.git.  
P1/PA промпты — только [workflow.md](../core/workflow.md); не дублировать в plan.

---

## 1. `resolve-start-from-index` — старт только из индекса + active pkg

**Перед** batch-run, Build window или P3 Execute:

**Fixed plan:** `@attach` [`.cursor/plans/Doge-Pay_builder.plan.md`](../../../.cursor/plans/Doge-Pay_builder.plan.md) + workflow §P3/P6 в **этом** чате — **не** Build / Execute plan на файле ([fixed-builder-plan-execution.md](../guides/fixed-builder-plan-execution.md)).

1. Прочитать [`doge-pay/docs/tasks/bullrun-launch-index.md`](../../../doge-pay/docs/tasks/bullrun-launch-index.md) §«Актуальная точка».
2. Прочитать [`doge-pay-active-package.current.yaml`](../../../doge-pay/docs/tasks/doge-pay-active-package.current.yaml) → `package_file`, `activation`.
3. Из корня workspace:  
   `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project doge-pay --verify`  
   При `FAIL` — **стоп**; запустить **P1.3** / **PA+requirement** после авторства stories, не выдумывать очередь.
4. Следующую волну брать **только** из индекса, pkg/`--list`, или явной команды (`run_mode=…` из plan §safe-override).

**Запрещено:**

- Брать порядок из памяти или исполнять raw REQ без materialized story + task `README.md` + pkg.
- Invent `STORY-DOGEPAY-*` / epics / plugin PHP без фактов из backlog / REQ / OP.
- Путать nested `.git` в `doge-pay/` с корневым DOGEstonia git.

---

## 2. `treat-missing-epic-as-not-decomposed` — эпик без task queue = не декомпозирован

Если `EPIC-DOGEPAY-*` появится в `doge-pay/docs/tasks/epics/`, но в bullrun **нет** Builder Queue task queue:

- Считать эпик **не декомпозированным**.
- **Не** начинать P3 Execute.
- Запустить **P1.1** + [`bullrun-epic-decompose.md`](../../../.cursor/commands/bullrun-epic-decompose.md) или **P1.3** для backlog story.

**Primary intakes:**

- **P1.3** `backlog_story` — keys `STORY-DOGEPAY-*` from backlog INDEX.
- **`requirement`** — `$requirementDoc` under `doge-pay/docs/requirements/` when Present.

---

## 3. `sync-index-after-each-task` — индекс в той же итерации

После **каждого** закрытого task или story gate (и при **emit** новых `STORY-DOGEPAY-*`):

1. Обновить `bullrun-launch-index.md` и [`backlog-stories/INDEX.md`](../../../doge-pay/docs/tasks/backlog-stories/INDEX.md).
2. Обновить §«Актуальная точка».
3. Не откладывать sync на конец сессии.

---

## 4. `pick-input-mode-explicitly` — один режим входа на сессию

| `input_mode` | Якорь P1/P3/P4 | Когда (doge-pay) |
|--------------|----------------|------------------|
| `backlog_story` | `@$storyFile` (`STORY-DOGEPAY-*`); опц. `@$backlogIndex` | **Primary default** после авторства story |
| `requirement` | `@$requirementDoc` | REQs under `doge-pay/docs/requirements/` when Present |
| `epic_story` | `@$epicFile` (`EPIC-DOGEPAY-*`) | Когда эпик materialize |
| `run_mode=…` | gap list из `Doge-Pay_builder.plan.md` §safe-override | Post-audit; **не** менять active pkg |

**Один режим на сессию.**

**Bootstrap marker t00:** methodology only — **не** P3 product work на marker.

**PA (до P1):** workflow §PA — shaping; без pkg и без P3.

**Stack:** WordPress plugin (PHP) in `doge-pay/`; skill `wordpress-pro` (fallback `php-pro`). Test: `cd doge-pay && php -v`.

**hasUxPipeline:** false.

---

## 5. Date discipline (artifact dates)

```bash
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --print-utc-now
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project doge-pay --verify --check-dates
```

SSOT: [`guides/builder-artifact-dates.md`](../guides/builder-artifact-dates.md).

---

## Session checklist

```markdown
## Doge-Pay session resolve

- verify: ok N paths | FAIL (→ author STORY / REQ shaping + P1 first)
- check-dates: ok / WARN / FAIL
- index: bullrun-launch-index §Актуальная точка
- active pkg: doge-pay-active-package.current.yaml → pkg-…
- skill: wordpress-pro
- fixed plan: @attach Doge-Pay_builder.plan.md — не Build
```

---

## 6. P1.3 / epic naming (appendix)

- Story keys: `STORY-DOGEPAY-*`
- Epic keys: `EPIC-DOGEPAY-*` when used
- Materialize under `doge-pay/docs/tasks/backlog-stories/` + tasks via P1.3
- Do not invent plugin PHP / AC beyond arch/REQ locks

## 7. requirement intake

When shaping from future `doge-pay/docs/requirements/` — analysis.mdc; name ≠ create stories until OP orders materialize / P1.3.
