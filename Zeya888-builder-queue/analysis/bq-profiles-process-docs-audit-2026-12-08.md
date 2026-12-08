# BQ profiles — process documentation audit (2026-12-08)

**Mode:** analysis.mdc — facts from disk only.  
**Scope:** процессуальная документация, которая делает `builder_project` частью системы Zeya888 (не логика product-кода, не качество story AC).  
**Registry:** [`../specs/profiles.yaml`](../specs/profiles.yaml) — **25** ключей `projects.*`.  
**UTC note:** local audit date 2026-12-08.  
**Superseded for current status by:** [`bq-profiles-methodology-audit-2026-12-08-r2.md`](./bq-profiles-methodology-audit-2026-12-08-r2.md) (post 1.4.91 remediation).

## Эталон

| Источник | Что проверяем |
|----------|----------------|
| [`../guides/add-builder-profile.md`](../guides/add-builder-profile.md) §1 / §1.1 | intake→yaml→ips→workflow-console→tasks SSOT→contract→plan→propagation→`--verify`; dialog-restore O+V |
| [`../specs/profiles-fields.md`](../specs/profiles-fields.md) | `queueless` / `verify_paths` |
| [`../specs/input-package-spec.md`](../specs/input-package-spec.md) | строка профиля / path table |
| `contracts/{key}-operator-contract.md` | operator contract |
| `plan_file` / `pipeline_doc` / `tasks_dir` / pointer / active-packages | queue SSOT |
| [`../tools/workflow-console.html`](../tools/workflow-console.html) | registration |
| [`../tools/dialog-restore-console.html`](../tools/dialog-restore-console.html) | O/V cards by `builder_project:` (не только `id=={key}-o`) |
| [`../tools/dialog-restore-console.md`](../tools/dialog-restore-console.md) HARD LOCK | Stage-2 `@extract` path ↔ card `id` |
| CLI | `python3 …/builder_resolve_queue.py --project {key} --verify` |

**Out of scope:** product REQ/story text quality, runtime code, pytest semantics, extract body freshness, commits/fixes.

## Метод

1. Parse all `projects` keys from `profiles.yaml`.
2. For each key: path Present/Absent for focus, tasks, plan, pipeline, contract, pointer, active-packages, bullrun, backlog INDEX, build-windows README, skill path, ips mention, workflow-console mention.
3. Dialog-restore: scan HTML cards with `data-role` O|V; bind by `builder_project:` value (alias-aware, e.g. `alvasar-back-*` → `alvasar-backend`).
4. Extracts: active root `analysis/dialog-restore-extracts/*-extract.md` vs `archive/`.
5. Run `--verify` per project; record last status line.

## Edge cases confirmed

| Topic | Fact |
|-------|------|
| `zeya888` vs `zeya888.me` | Profile `zeya888` points `focus_folder`/`tasks_dir` → `zeya888.me/…` — **Absent**. Folder `zeya888/` **Present** and owned by profile `zeya888-brand` (`tasks` = brand SSOT). |
| GPT backlog | `GPT UI/docs/analysis/tasks/backlog-stories/` **Absent**. GPT uses `epics/` + `task-*` trees + `bullrun-launch-index.md` (Present). |
| Queueless / contract | `profiles-fields.md`: `queueless: true` → only `--verify` (+ `verify_paths`). `add-builder-profile` §1 still lists operator contract for normal profiles; **does not** explicitly waive contract for queueless. `taxonomy` has no `*-operator-contract.md` → class note + Unknown (not scored as P1 queue gap). |
| Active extract | Only [`amanita-system-v-extract.md`](./dialog-restore-extracts/amanita-system-v-extract.md) in extracts root; **17** packs under [`dialog-restore-extracts/archive/`](./dialog-restore-extracts/archive/) (intentional wipe-prep). |

## Severity rubric

| Sev | Criterion |
|-----|-----------|
| **P0** | `--verify` FAIL / `focus_folder` Absent / `tasks_dir` Absent |
| **P1** | missing operator contract (non-queueless); missing `plan_file`; missing `pipeline_doc` (queue); missing O+V for enabled queue; pointer Absent |
| **P2** | missing bullrun / backlog INDEX / build-windows README; V without O |
| **P3** | missing `docs/requirements/INDEX` (or client `requirements/INDEX`); no `pkg-000000` while other pkgs Present; Stage-2 extract archived / Absent while HTML `@extract` exists |

## CLI `--verify` summary

| Result | Count | Keys |
|--------|------:|------|
| OK | 24 | all except `zeya888` |
| FAIL | 1 | `zeya888` — `Нет каталога tasks …/zeya888.me/docs/tasks` |

## Findings by severity

### P0

1. **`zeya888` — dead focus/tasks paths**  
   - YAML: `focus_folder: zeya888.me`, `tasks_dir: zeya888.me/docs/tasks`, pipeline under same prefix.  
   - Disk: `zeya888.me` Absent.  
   - `--verify` FAIL. Plan file Present (`.cursor/plans/Zeya888_builder.plan.md`); contract Present (`zeya888-operator-contract.md`); registered in ips + workflow-console.  
   - Collision note: live tree `zeya888/` is **`zeya888-brand`**, not a drop-in rename without profile merge decision.

### P1

1. **`arweave` — no dialog-restore O/V** (queue enabled, `--verify` OK, contract/plan/pipeline/tasks Present).  
2. **`zeya888` — no O/V** (compounded by P0).  
3. *(Not P1)* `taxonomy` missing contract — **queueless class**; see Unknown.

### P2

1. **`floou`** — V Present (`floou-v`), **O Absent**.  
2. **`zeya888-brand`** — V Present (`zeya888-brand-v`), **O Absent**.  
3. **`gpt`** — `backlog-stories/INDEX.md` Absent (bullrun Present; epics/task layout instead of checklist path).  
4. **build-windows README Absent:** `gateway`, `gpt`, `spa`, `identity` (dirs may exist without README — checklist wants README). Plus dead `zeya888`.

### P3

1. **Stage-2 extracts:** most V cards still `@…/dialog-restore-extracts/{id}-extract.md` while packs live in `archive/` or never existed → silent restore miss until re-author (HARD LOCK). Active: only `amanita-system-v`.  
2. **`pkg-000000-*` Absent** on mature queues with many pkgs: gateway, gpt, spa, identity, scripts, capybara — **N/A if packages Present** (bootstrap already superseded).  
3. **`docs/requirements/INDEX` Absent** for many focuses (gateway, gpt, spa, identity, scripts, landing, aibridge, threads, floou, alvasar-*, amanita-* nested, …). Present where checked: capybara, arweave, dogestonia, telegram, connector, amanita-system (`clients/requirements`). Optional maturity signal, not verify-blocker.

### OK notes (not gaps)

- **`alvasar-backend`:** cards `alvasar-back-o` / `alvasar-back-v` with `builder_project: alvasar-backend` — alias OK.  
- **`taxonomy`:** `--verify` OK (`ok taxonomy verify (7 paths)`); no O/V/ips/wc expected for queueless.  
- Contracts on disk for all queue keys including `zeya888` / `zeya888-brand`.

## Matrix (Present = Y / Absent = N / n/a)

Legend: **ver**=`--verify`; **foc**=focus; **tsk**=tasks_dir; **pln**=plan; **pip**=pipeline; **ctr**=contract; **ptr**=pointer; **pkg**=active-packages dir; **bru**=bullrun; **bli**=backlog INDEX; **bw**=build-windows README; **ips**; **wc**=workflow-console; **O/V**=restore cards; **exA**=active V extract.

| key | ver | foc | tsk | pln | pip | ctr | ptr | pkg | bru | bli | bw | ips | wc | O | V | exA | notes |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|----|-----|----|---|---|-----|-------|
| gateway | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | Y | Y | Y | N | extract archived; bw README N |
| gpt | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | Y | Y | Y | Y | N | no backlog-stories/; extract archived |
| spa | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | Y | Y | Y | N | extract archived |
| taxonomy | Y | Y | Y | Y | n/a | N | n/a | n/a | Y | Y | n/a | N | N | N | N | N | queueless |
| identity | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | Y | Y | Y | N | extract archived |
| scripts | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| capybara | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived; req INDEX Y |
| landing | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| zeya888 | **N** | **N** | **N** | Y | N | Y | N | N | N | N | N | Y | Y | N | N | N | **P0** zeya888.me missing |
| arweave | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | **N** | **N** | N | **P1** no O/V |
| dogestonia | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | no archived V extract either |
| aibridge | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| zeya888-brand | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | **N** | Y | N | **P2** V-only; extract archived |
| threads | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| floou | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | **N** | Y | N | **P2** V-only |
| alvasar-backend | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | cards `alvasar-back-*`; extract archived |
| alvasar-ui | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| telegram | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| alvasar-gpt | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | extract archived |
| amanita-bot | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | bootstrap-only pkg |
| amanita-contracts | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | bootstrap-only pkg |
| amanita-scripts | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | bootstrap-only pkg |
| amanita-arweave | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | bootstrap-only pkg |
| connector | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | no V extract yet |
| amanita-system | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | **Y** | only active Stage-2 extract |

## Counts

| Bucket | n |
|--------|--:|
| Profiles | 25 |
| `--verify` OK | 24 |
| `--verify` FAIL | 1 |
| Queue profiles missing O+V | 2 (`arweave`, `zeya888`) |
| V-only | 2 (`floou`, `zeya888-brand`) |
| Missing build-windows README (live queue) | 4 (`gateway`, `gpt`, `spa`, `identity`) |
| Active V extracts | 1 |
| Archived V extracts (matched card id) | 17 under archive/ |

## Unknown

1. Should queueless `taxonomy` ever gain an operator contract, or is absence permanent by design? Guide does not state waiver.  
2. Operator intent for dead `zeya888` profile: retarget, disable (`enabled: false`), merge into `zeya888-brand`, or recreate `zeya888.me` tree.  
3. Whether GPT’s `epics/` + `task-*` layout is accepted substitute for `backlog-stories/INDEX.md` long-term.  
4. Whether missing build-windows README on gateway/gpt/spa/identity is ignored in practice (CLI may not require README file).

## Remediation applied (operator decisions 1A / 2B — 2026-12-08)

| Decision | Action |
|----------|--------|
| **1A** | `zeya888.enabled: false`; removed from workflow-console `BUILDER_PROJECTS`; no O/V; no `zeya888.me` scaffold |
| **2B** | P0–P2 + queueless waiver + HTML extract honesty |

**Done:** arweave O/V; floou-o; zeya888-brand-o; bw README×4; GPT thin backlog INDEX; strip 17 broken Stage-2 `@extract`; wire `amanita-system-v`; guide/fields queueless waiver; method VERSION **1.4.91**.

**Still out of scope:** stub req INDEX / pkg-000000 / taxonomy contract; re-author extracts from archive (separate wipe-restore wave).

## Smoke (this audit)

- [x] 25 keys from `profiles.yaml` enumerated  
- [x] `--verify` run per key  
- [x] O/V bound by `builder_project:` (alias `alvasar-back`)  
- [x] Edge cases zeya888.me / GPT backlog / queueless contract noted  
- [x] No product code or profile fixes applied  
