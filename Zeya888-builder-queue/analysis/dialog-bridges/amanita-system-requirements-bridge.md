# Bridge — amanita-system requirements authoring (clean-agent handoff)

**dialogName:** `amanita-system-requirements`  
**dialogKind:** `project_focus` (kit product REQs; thin method_ops only as pointers)  
**bridgeScope:** `full`  
**Файл:** `docs/methodology/Zeya888-builder-queue/analysis/dialog-bridges/amanita-system-requirements-bridge.md`  
**Prompt SSOT:** [`../../prompts/migration/migration-dialog-context-bridge.md`](../../prompts/migration/migration-dialog-context-bridge.md) · **Output home:** [`README.md`](./README.md)  
**UTC foundation:** `2026-12-03T11:31:10Z`  
**Workspace:** `/Users/eslinko/Development/DOGEstonia`  
**Source dialog:** profile bootstrap + dialog-restore O/V for `amanita-system` (method 1.4.86–1.4.87); this bridge = REQ handoff only  
**Rules:** [`.cursor/rules/analysis.mdc`](../../../../../.cursor/rules/analysis.mdc) · [`.cursor/rules/builder-operator-habits.mdc`](../../../../../.cursor/rules/builder-operator-habits.mdc)  
**Audience:** полностью чистый агент. Читать §0–§6 **до** исполнения. Не сводить задачу к blockchain `amanita-*` или Alvasar.

**Mission:** подготовить **requirements-only** слой для `builder_project: amanita-system` (WordPress/WooCommerce LLM kit under `clients/`) по рельсам Zeya888 + `analysis.mdc`, чтобы позже шли PA / P1.3 `STORY-AMS-*`. **Не** исполнять P3, **не** invent stories/pkg, **не** трогать живые сайты.

---

## 0. Как пользоваться

1. Прочитать Topic meta map + locks (§1, §5–§6).
2. Thin method (§2) — только указатели; не энциклопедия.
3. Smoke §9; отрапортовать Present/Absent.
4. Paste-packet §10 или следующий ask оператора.
5. **Deliverable class:** только REQ markdown + INDEX (+ `!/docs/` в gitignore при первой записи). **Name ≠ create** stories/tasks/pkg.
6. Product queue later → skill [`builder-session`](../../../../../.cursor/skills/builder-session/SKILL.md) + contract; эта волна = REQ authoring.

---

## 1. Topic meta map

| Theme | Essence | Boundaries | SSOT |
|-------|---------|------------|------|
| Amanita kit | Система автоматизации WP/Woo сайтов: manuals / prompts / skills / specs / templates + MCP/SSH | Клиентские папки — содержимое кита; коммиты L100 system-only | [`clients/README.md`](../../../../../clients/README.md) · [`clients/ROADMAP.md`](../../../../../clients/ROADMAP.md) · [`manuals/amanita/`](../../../../../clients/manuals/amanita/) |
| Builder profile | `amanita-system` → focus `clients/`; `tasks_dir` = `clients/tasks` (нет `clients/docs/` до этой волны) | ≠ `amanita-bot` / `contracts` / `scripts` / `arweave` under `amanita/` | [`profiles.yaml`](../../specs/profiles.yaml) · [`amanita-system-operator-contract.md`](../../contracts/amanita-system-operator-contract.md) · [`.cursor/plans/Amanita-system_builder.plan.md`](../../../../../.cursor/plans/Amanita-system_builder.plan.md) |
| Queue SSOT | pkg-000000 t00 bootstrap marker Done; product stories = 0 | Не P3 на t00 | [`clients/tasks/`](../../../../../clients/tasks/) · `--project amanita-system --verify` |
| Requirements layer | Kit-level FR для BQ intake `requirement` / later P1.3 | **Absent** until this handoff’s agent writes them; no invent AC beyond disk | Target: `clients/docs/requirements/` · style etalon: [`doge-ai-bridge/.../REQ-01-…`](../../../../../doge-ai-bridge/docs/requirements/REQ-01-doge-ai-bridge-runtime.md) · [`doge-connector/docs/requirements/INDEX.md`](../../../../../doge-connector/docs/requirements/INDEX.md) |
| Kit governance | «да» перед сайтом/push/P8; DECISIONS; system-check | MCP/SSH mutate без «да» запрещены | GOVERNANCE · DEVELOPMENT · DECISIONS · TESTING · `templates/tools/system-check.py` |
| Client packs | Klava, FloouElixirs, Zeya888, Elenia, Carelika | Per-client FR в `Klava/docs/…` — **не** first wave без явного «да» | SYSTEM-STATE §2–§5 · CLIENT.yaml в папках клиентов |
| Alvasar | Другая tenancy / `clients.yaml` MS profiles | **OOS** этого профиля | [`guides/client-tenancy.md`](../../guides/client-tenancy.md) |

---

## 2. Method layer (thin)

Pointers only — do not dump bodies:

- [`MANIFEST.md`](../../MANIFEST.md)
- [`core/workflow.md`](../../core/workflow.md) — §PA, `input_mode=requirement`, P1.3 later
- [`core/session-starter.md`](../../core/session-starter.md)
- [`specs/profiles.yaml`](../../specs/profiles.yaml) → `amanita-system`
- [`specs/input-package-spec.md`](../../specs/input-package-spec.md)
- Contract + fixed plan: [`amanita-system-operator-contract.md`](../../contracts/amanita-system-operator-contract.md) · [`Amanita-system_builder.plan.md`](../../../../../.cursor/plans/Amanita-system_builder.plan.md) · [`guides/fixed-builder-plan-execution.md`](../../guides/fixed-builder-plan-execution.md)
- CLI: `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --verify`
- VERSION / CHANGELOG (method pack; profile registered **1.4.86**, dialog-restore O/V **1.4.87**)
- Optional companion: [`migration-self-restore-zeya888-method.md`](../../prompts/migration/migration-self-restore-zeya888-method.md)

---

## 3. Dialog arc (ordered)

1. Kit lived as Claude/MCP system under `clients/` (ROADMAP Э0–Э9, SYSTEM-STATE «Блог 1.5»).
2. Filesystem proposal for BQ: [`clients/analysis/2026-12-03-1303-builder-queue-for-amanita-system-filesystem-proposal.md`](../../../../../clients/analysis/2026-12-03-1303-builder-queue-for-amanita-system-filesystem-proposal.md) — focus `clients`, `tasks_dir` override, ≠ blockchain keys.
3. Profile registered: intake → `profiles.yaml` → contract → plan → `clients/tasks/` pkg-000000 → `--verify` ok 1 paths (method **1.4.86**).
4. Dialog-restore O/V cards **Amanita system O/V** (method **1.4.87**).
5. **This handoff:** bridge for clean agent to author kit REQ layer (requirements-only).

---

## 4. Verified state (disk @ bridge UTC)

```bash
cd /Users/eslinko/Development/DOGEstonia
cat docs/methodology/Zeya888-builder-queue/VERSION   # expect 1.4.87
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --verify
# expect: ok 1 paths (project=amanita-system, pkg clients/tasks/amanita-system-active-packages/pkg-000000-20261203-bootstrap.yaml)
test -f docs/methodology/Zeya888-builder-queue/contracts/amanita-system-operator-contract.md
test -f .cursor/plans/Amanita-system_builder.plan.md
test -f clients/tasks/amanita-system-active-package.current.yaml
test -f clients/ROADMAP.md
test -f clients/manuals/amanita/SYSTEM-STATE.md
test -d clients/docs/requirements   # expect FAIL / Absent until REQ wave
grep -n '!/docs/' clients/.gitignore || true   # expect no match until REQ wave
grep -n 'amanita-system-o' docs/methodology/Zeya888-builder-queue/tools/dialog-restore-console.html
```

Present: profile, contract, plan, tasks queue, ROADMAP, amanita manuals, analysis proposal, dialog-restore O/V.  
Absent: `clients/docs/requirements/` · `!/docs/` in clients `.gitignore`.

---

## 5. Locks (decisions for receiving agent)

| Lock | Value |
|------|--------|
| `builder_project` | `amanita-system` |
| Focus | `clients/` |
| REQ home | `clients/docs/requirements/` |
| Git allowlist | On first REQ write: add `!/docs/` to [`clients/.gitignore`](../../../../../clients/.gitignore) (kit uses `/*` deny-by-default) |
| Prefix | `REQ-AMS-*` |
| INDEX | `clients/docs/requirements/INDEX.md` |
| Fact sources | ROADMAP · SYSTEM-STATE · GOVERNANCE · DEVELOPMENT · DECISIONS · TESTING · proposal 2026-12-03 · contract · plan · `clients/tasks/bullrun-launch-index.md` |
| First-wave scope | **Kit-level** REQ from SYSTEM-STATE §5 open queue / unfinished ROADMAP themes (Э8/Э9, blog/i18n/handoff/ops gaps). Map each REQ → concrete paths/AC from disk. |
| Per-client REQs | Out of first wave unless operator explicitly expands |
| Story prefix (later) | `STORY-AMS-*` / `EPIC-AMS-*` — **do not materialize** in REQ wave |
| Test gate (profile) | `cd clients && python3 -I -B templates/tools/system-check.py` |

---

## 6. Deliverable class (receiving agent)

**Allowed writes (when operator says «запиши» / implement REQ wave):**

1. `clients/.gitignore` — line `!/docs/`
2. `clients/docs/requirements/INDEX.md`
3. One or more `clients/docs/requirements/REQ-AMS-*.md`

**Each REQ must:**

- State Goal / Scope / Out of scope / AC / Verified state (paths Present/Absent) / Related (ROADMAP id, SYSTEM-STATE queue #, manuals).
- Cite only facts found on disk (`analysis.mdc`). Mark Unknown explicitly.
- Prefer thin AC testable via files/`system-check`/client dialogs — not invented live-site outcomes.
- Link forward to Builder: `input_mode=requirement` then PA / P1.3 — without creating stories now.

**Style etalon (structure, not content copy):**  
[`doge-ai-bridge/docs/requirements/REQ-01-doge-ai-bridge-runtime.md`](../../../../../doge-ai-bridge/docs/requirements/REQ-01-doge-ai-bridge-runtime.md)  
[`doge-connector/docs/requirements/INDEX.md`](../../../../../doge-connector/docs/requirements/INDEX.md)

**Suggested first REQ candidates (from SYSTEM-STATE §5 — verify on re-read, do not invent new themes):**

| Candidate theme | Disk anchors |
|-----------------|--------------|
| Root mirror / CLIENT-SESSION / L100 roles | SYSTEM-STATE §5 #1–2 · GOVERNANCE · DEVELOPMENT |
| CLIENT-UPDATE across Floou→Zeya888→Klava | §5 #3 · `prompts/CLIENT-UPDATE.md` |
| Blog tables/images + Floou first article acceptance | §5 #4–5 · TESTING · Floou handoff docs |
| Klava articles A/B + Polylang translations | §5 #6–7 |
| Kit closure Э9 / tag 1.0 | ROADMAP Э9 · §5 #9 |

Split/merge REQ files by cohesion after reading sources — do not force one REQ per table row if analysis shows otherwise. Do not create empty stub files «so paths exist».

---

## 7. Forbidden

- Create `STORY-AMS-*`, epics, pkg YAML, build windows, or P3 code/kit edits in the REQ wave.
- Touch live sites / MCP write / SSH mutating without explicit operator «да».
- Confuse with blockchain profiles `amanita-bot` / `amanita-contracts` / `amanita-scripts` / `amanita-arweave`.
- Include Alvasar in this profile’s REQ scope.
- Copy Zeya888 method tree into `clients/`.
- Commit/push without explicit operator order.
- Invent AC, lessons, or site facts not evidenced on disk.
- Put this bridge under workspace `docs/analysis/` or invent extract packs for dialog-restore.

---

## 8. Launch / next recipes

| Mode | When |
|------|------|
| **A — Author REQs** | Default for this bridge: INDEX + `REQ-AMS-*` + `!/docs/` |
| **B — PA shaping** | After REQs Present; workflow §PA → intake artifact; still no pkg invent |
| **C — P1.3 stories** | Only after OP orders materialize `STORY-AMS-*` |
| **D — Builder session** | `@builder-session` + contract + `@attach` Amanita-system plan — not Build on plan file |
| **E — Other** | Operator fill |

---

## 9. Smoke checklist

```bash
cd /Users/eslinko/Development/DOGEstonia
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --print-utc-now
grep -E '^1\.4\.87$' docs/methodology/Zeya888-builder-queue/VERSION
python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project amanita-system --verify
test -f docs/methodology/Zeya888-builder-queue/contracts/amanita-system-operator-contract.md
test -f clients/ROADMAP.md && test -f clients/manuals/amanita/SYSTEM-STATE.md
test ! -d clients/docs/requirements
! grep -q '!/docs/' clients/.gitignore
grep -q 'amanita-system-o' docs/methodology/Zeya888-builder-queue/tools/dialog-restore-console.html
```

Report: VERSION · verify ok 1 paths · REQ home Absent · `!/docs/` Absent · O/V cards Present.

---

## 10. Paste-packet — чистому агенту

```markdown
@.cursor/rules/analysis.mdc
@docs/methodology/Zeya888-builder-queue/analysis/dialog-bridges/amanita-system-requirements-bridge.md
@docs/methodology/Zeya888-builder-queue/contracts/amanita-system-operator-contract.md
@docs/methodology/Zeya888-builder-queue/core/workflow.md
@clients/ROADMAP.md
@clients/manuals/amanita/SYSTEM-STATE.md
@clients/manuals/amanita/GOVERNANCE.md
@clients/manuals/amanita/DEVELOPMENT.md
@clients/analysis/2026-12-03-1303-builder-queue-for-amanita-system-filesystem-proposal.md
@.cursor/plans/Amanita-system_builder.plan.md

Ты чистый агент. bridgeScope=full · dialogKind=project_focus · builder_project: amanita-system.
1) Прочитай bridge §0–§7. MODE: analysis.mdc. Facts from disk only.
2) Smoke §9; отрапортуй Present/Absent.
3) Deliverable class = requirements-only:
   - REQ home: clients/docs/requirements/
   - prefix REQ-AMS-*; INDEX.md
   - on first write: add !/docs/ to clients/.gitignore
4) First wave = kit-level from SYSTEM-STATE §5 / ROADMAP open themes. No STORY/pkg/P3. No live MCP/SSH. ≠ blockchain amanita-*. Alvasar OOS.
5) Style etalon: doge-ai-bridge REQ-01 + doge-connector requirements INDEX (structure only).
6) Plan first in chat (map of proposed REQ files + sources). Disk write only after explicit «запиши» / implement from operator.
7) STOP after map unless operator continues.
```

---

## 11. Unknowns

- Whether operator wants one umbrella REQ vs several thin REQs for §5 queue — decide after re-read; ask if ambiguous.
- Whether `SYSTEM+=docs` in `system-check.py` should follow `!/docs/` — **not** required by this bridge; ask before changing system-check.
- Exact commit «Блог 1.5» presence on remote — re-check `git` in `clients/` if a REQ claims it.

---

## 12. End state one-liner

Clean-agent handoff ready: `amanita-system` profile Present (verify ok 1 paths); REQ layer Absent; receiving agent authors `REQ-AMS-*` under `clients/docs/requirements/` with analysis.mdc + kit SSOT, then stops for PA/P1 on operator order.
