# BQ profiles — methodology conformance audit r2 (2026-12-08)

**Mode:** analysis.mdc — facts from disk / CLI only.  
**Trigger:** fresh re-audit of all `projects.*` in [`../specs/profiles.yaml`](../specs/profiles.yaml) vs Zeya888 Builder Queue process docs.  
**Prior:** [`bq-profiles-process-docs-audit-2026-12-08.md`](./bq-profiles-process-docs-audit-2026-12-08.md) + remediation **1A/2B** shipped as methodology **1.4.91**.  
**Registry:** **25** keys. **VERSION:** `1.4.91`.

## Эталон (что считаем соответствием)

| Источник | Проверка |
|----------|----------|
| [`../guides/add-builder-profile.md`](../guides/add-builder-profile.md) §1 + queueless waiver | intake→yaml→ips→wc→tasks SSOT→contract→plan→`--verify`; O+V (queue); queueless waives contract/ips/wc/O/V/queue SSOT |
| [`../specs/profiles-fields.md`](../specs/profiles-fields.md) | `enabled`, `queueless`, `verify_paths` |
| `contracts/{key}-operator-contract.md` | Present for enabled non-queueless |
| `plan_file` / `pipeline_doc` / `tasks_dir` / pointer / active-packages / bullrun / backlog INDEX / bw README | Present for enabled queue |
| [`../tools/workflow-console.html`](../tools/workflow-console.html) | key ∈ `BUILDER_PROJECTS` iff enabled queue |
| [`../tools/dialog-restore-console.html`](../tools/dialog-restore-console.html) | O+V by `builder_project:` (alias OK) |
| Extract honesty ([`../tools/dialog-restore-console.md`](../tools/dialog-restore-console.md)) | `@…/dialog-restore-extracts/{slug}-extract.md` only if file in extracts **root** |
| CLI | `python3 …/builder_resolve_queue.py --project {key} --verify` |

**Out of scope:** product REQ/story quality, runtime code, extract body freshness, commits.

## Метод

1. Parse `profiles.yaml` with the same minimal mapping rules as CLI (`true`/`false` bare; line comments OK).
2. Per key: path Present/Absent for focus, tasks, plan, pipeline, contract, pointer, packages, bullrun, backlog INDEX, bw README, execution skill path, ips mention, `BUILDER_PROJECTS`.
3. Dialog-restore: bind O/V cards by `builder_project:` value.
4. Extracts: active root vs `archive/`; HTML `@extract` must resolve to root file.
5. Run `--verify` per key.

## Severity rubric

| Sev | Criterion |
|-----|-----------|
| **P0** | Enabled profile: `--verify` FAIL / `focus_folder` Absent / `tasks_dir` Absent |
| **P1** | Enabled non-queueless: missing contract / plan / pipeline / pointer / packages / O+V; enabled queue missing from `BUILDER_PROJECTS`; disabled still listed in `BUILDER_PROJECTS` |
| **P2** | Enabled queue: missing bullrun / backlog INDEX / bw README; V without O |
| **P3** | Optional maturity: missing `docs/requirements/INDEX` (or client `requirements/INDEX`); HTML `@extract` → missing file (**honesty breach**); Stage-2 pack only in `archive/` / never authored (**wipe-restore residual**, not verify-blocker) |

Disabled profile with Absent focus/tasks is **not P0** if CLI reports «отключён» and key is off `BUILDER_PROJECTS`.

## CLI `--verify` summary

| Result | Count | Keys |
|--------|------:|------|
| OK | 24 | all enabled (incl. queueless `taxonomy`) |
| Disabled (expected) | 1 | `zeya888` — `Профиль 'zeya888' отключён (enabled: false)` |
| FAIL (enabled) | **0** | — |

## Findings by severity

### P0

**None** among enabled profiles.

### P1

**None.** All enabled queue profiles have contract, plan, pipeline, pointer, packages, ips mention, `BUILDER_PROJECTS` membership, and dialog-restore O+V.

### P2

**None** among enabled profiles (bullrun, backlog INDEX, bw README Present; no V-only).

### P3 (residuals — not process blockers after 1.4.91)

1. **Stage-2 extracts (wipe-restore residual)**  
   - Active root: only [`amanita-system-v-extract.md`](./dialog-restore-extracts/amanita-system-v-extract.md).  
   - Archived packs: **17** under [`dialog-restore-extracts/archive/`](./dialog-restore-extracts/archive/).  
   - HTML `@extract` refs: **only** `amanita-system-v-extract.md` — **0 broken** (honesty OK).  
   - V cards with archive pack matching `{id}-extract.md` but no Stage-2 in HTML: gateway, gpt, spa, identity, scripts, capybara, landing, aibridge, zeya888-brand, threads, alvasar-backend, alvasar-ui, telegram, alvasar-gpt.  
   - V cards with neither active nor archived V extract: arweave, dogestonia, floou, amanita-bot, amanita-contracts, amanita-scripts, amanita-arweave, connector.  
   - **Восстановить** for those = Stage1 bootstrap only until re-author wave.

2. **`docs/requirements/INDEX` (optional)** Present for: capybara, arweave, dogestonia, telegram, connector, amanita-system (`clients/requirements`). Absent for remaining focuses — maturity signal only.

### Intentional / class notes (not gaps)

| Topic | Fact |
|-------|------|
| `zeya888` | `enabled: false`; focus/tasks `zeya888.me/…` Absent; plan+contract+skill+ips footprint Present; **not** in `BUILDER_PROJECTS`; no O/V required while disabled. Live tree `zeya888/` = `zeya888-brand`. |
| `taxonomy` | `queueless: true`; `--verify` OK; contract/ips/wc/O/V/pipeline/packages = **n/a** per guide waiver. |
| `pkg-000000` | Present on many queues; Absent on mature gateway/gpt/spa/identity/scripts/capybara while other pkgs Present → **N/A** (bootstrap superseded), not a gap. |
| Alias O/V | `alvasar-back-o` / `alvasar-back-v` → `builder_project: alvasar-backend` — OK. |
| GPT backlog | Thin [`GPT UI/docs/analysis/tasks/backlog-stories/INDEX.md`](../../../../GPT%20UI/docs/analysis/tasks/backlog-stories/INDEX.md) Present → points to `epics/` + bullrun (not a parallel story tree). |

## Matrix (Y / N / n/a / dis / off / arch)

Legend: **ver**=`--verify` (`dis`=disabled OK); **foc/tsk/pln/pip/ctr/ptr/pkg/bru/bli/bw/skill/ips/wc**; **O/V**; **exA**=active V extract in HTML+disk (`arch`=pack in archive only, no HTML `@`; `N`=never); **req**=requirements INDEX.

| key | ver | foc | tsk | pln | pip | ctr | ptr | pkg | bru | bli | bw | skill | ips | wc | O | V | exA | req | notes |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|----|-------|-----|----|---|---|-----|-----|-------|
| gateway | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| gpt | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | thin bli → epics |
| spa | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| taxonomy | Y | Y | Y | Y | n/a | n/a | n/a | n/a | Y | Y | n/a | Y | n/a | n/a | n/a | n/a | n/a | N | queueless |
| identity | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| scripts | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| capybara | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | Y | |
| landing | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| zeya888 | dis | N | N | Y | N | Y | N | N | N | N | N | Y | Y | off | n/a | n/a | n/a | N | disabled 1A |
| arweave | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | |
| dogestonia | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | |
| aibridge | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| zeya888-brand | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| threads | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| floou | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | |
| alvasar-backend | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | cards `alvasar-back-*` |
| alvasar-ui | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| telegram | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | Y | |
| alvasar-gpt | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | arch | N | |
| amanita-bot | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | |
| amanita-contracts | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | |
| amanita-scripts | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | |
| amanita-arweave | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | |
| connector | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | |
| amanita-system | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | **Y** | Y | only active Stage-2 |

## Counts

| Bucket | n |
|--------|--:|
| Profiles | 25 |
| Enabled / disabled | 24 / 1 |
| Queueless | 1 (`taxonomy`) |
| `--verify` OK (enabled) | 24 |
| `--verify` FAIL (enabled) | 0 |
| P0 / P1 / P2 findings | **0 / 0 / 0** |
| HTML broken `@extract` | 0 |
| Active V extracts | 1 |
| Archived V extracts | 17 |
| Enabled queue missing O+V | 0 |
| `BUILDER_PROJECTS` size | 23 (no `zeya888`, no `taxonomy`) |

## Delta vs audit r1 (pre-remediation)

| Was (r1) | Now (r2) |
|----------|----------|
| P0 `zeya888` verify FAIL | disabled → `dis`; off wc |
| P1 arweave no O/V; zeya888 no O/V | arweave O/V Present; zeya888 n/a |
| P2 floou / zeya888-brand V-only; GPT bli N; bw README×4 N | all closed |
| P3 HTML `@extract` → archive/absent | honesty: only live `@` remains |
| Unknown queueless contract | waived in guide + fields |
| Unknown zeya888 fate | **1A** locked |

## Unknown (narrow)

1. Which archived extracts to re-author first for wipe-restore (operator priority — not inferred).  
2. Whether optional `docs/requirements/INDEX` will be required for any profile class later (today: not in `--verify` / not P1).

## Next (optional — not auto-fix)

1. Wipe-restore wave: re-author selected `{card-id}-extract.md` into extracts root + append Stage-2 under HARD LOCK.  
2. Keep `zeya888` disabled until real `zeya888.me/docs/tasks` exists (do not retarget to `zeya888/` — owned by brand).

## Smoke (this audit)

- [x] 25 keys enumerated from `profiles.yaml`  
- [x] `--verify` per key (24 OK + 1 disabled)  
- [x] O/V bound by `builder_project:` (incl. `alvasar-back-*`)  
- [x] HTML `@extract` ↔ extracts root (0 broken)  
- [x] Queueless / disabled class rules applied  
- [x] No product code changes; report-only  
