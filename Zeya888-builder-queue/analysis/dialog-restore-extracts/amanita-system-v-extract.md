# Dialog restore extract — Amanita system V

**UTC:** 2026-12-08T11:32:47Z  
**Prompt:** [`../../prompts/migration/migration-dialog-restore-extract.md`](../../prompts/migration/migration-dialog-restore-extract.md)

## Identity

| Field | Value |
|-------|-------|
| dialogTitle | `Amanita system V` (restore card `data-title`; operator typed `Amanita System V` — same slug) |
| dialogType | `validator` (operator shorthand `$dialogType=V`) |
| builderProject | `amanita-system` |
| clientId | — (not client_root) |
| workspace_root | `/Users/eslinko/Development/DOGEstonia` |
| focus_folder | `clients/` ([`../../specs/profiles.yaml`](../../specs/profiles.yaml)) |
| agent-store id | `3b24db15-f0d3-4f04-a3f9-426b1c3fe23b` (Current agent store this session) |
| slug | `amanita-system-v` |
| extract path | `docs/methodology/Zeya888-builder-queue/analysis/dialog-restore-extracts/amanita-system-v-extract.md` |

Restore-console card Present: `id="amanita-system-v"` · `data-title="Amanita system V"` · `data-role="V"` in [`../../tools/dialog-restore-console.html`](../../tools/dialog-restore-console.html).

## Bootstrap SSOT

| Item | Path |
|------|------|
| Wrapper | `docs/methodology/Zeya888-builder-queue/prompts/migration/migration-validator.md` |
| Role bootstrap | `docs/methodology/Zeya888-builder-queue/prompts/migration/migration-role-bootstrap.md` |
| Role skill | `.cursor/skills/validator/SKILL.md` |
| Operator contract | `docs/methodology/Zeya888-builder-queue/contracts/amanita-system-operator-contract.md` |

### Filled default paste block

```text
@.cursor/skills/validator/SKILL.md
@docs/methodology/Zeya888-builder-queue/prompts/migration/migration-role-bootstrap.md

builder_project: amanita-system
focus_role: validator
workspace_root: /Users/eslinko/Development/DOGEstonia

Запусти migration bootstrap строго для validator-роли.
Load validator skill role-lock; then role-bootstrap restore packet.
```

## Context transfer

### Mission

Диалог **Amanita system V** — validator / Architect Studio контур профиля `amanita-system` (focus `clients/`): REQ-AMS-01 site migration (crawl without admin), 3-layer story waves, Soft≠Live honesty, tip no invent flip; ≠ blockchain `amanita-*`, Alvasar OOS.

### Dialog arc (ordered · confirmed + on-disk)

1. **Closed — VAL bootstrap** + Architect Studio on REQ-AMS-01 (wave-1 kit-only auto-accept).  
2. **Closed — arch+interview materialize** (`запиши`) under `clients/docs/architecture/req-ams-01-site-migration/`.  
3. **Closed — REQ→backlog** MIG-01…05 (plan → `запиши`).  
4. **Closed — story-waves Ф-01…19** → MIG-06…09 Soft Done.  
5. **Closed — revalidation Н-01…07** → MIG-10…11 Soft Done (`pkg` tip advanced through MIG-11 Soft).  
6. **Closed — §8 residual Р-01/Р-02/Н-08** → MIG-12…13 Soft Done; tip **`pkg-000015`** MIG-13 Soft Done; tip **no flip** on materialize waves.  
7. **Closed on disk — §9 revalidation** (2026-12-05 16:04): Р-01/Р-02/Н-01/Н-07/Н-08 Soft ✅; Soft≠Live; live Apache/Simply + D3 still open.  
8. **Open — Soft≠Live / D3 / Live media-import:** OP-gated; VAL must not invent Live Done.  
9. **This ask — restore extract only:** write `amanita-system-v-extract.md`; no HTML / bridges / product code.

### Verified state

| Check | Result |
|-------|--------|
| `builder_resolve_queue.py --project amanita-system --verify` | **ok 7 paths** · tip `pkg-000015` · STORY-AMS-MIG-13 Soft Done · `2026-12-08T11:32:47Z` |
| Backlog root INDEX | **14** Done Soft · **0** Todo · tip `pkg-000015` |
| Package INDEX MIG-01…13 | All **Done Soft** · residual live/D3 |
| AUD-01 | Done |
| Revalidation §9 | Soft findings closed; Live/Apache/D3 open |
| mvp-dashboard | **Stale** (still shows MIG-12/13 Todo · tip pkg-000013) — trust bullrun + story INDEX |
| Restore card `amanita-system-v` | Present in console HTML |
| Peer bridge | Present: `analysis/dialog-bridges/amanita-system-requirements-bridge.md` (REQ bridge ≠ this V restore pack) |

### File map

**Present:** REQ-AMS-01 · arch 00–06 · analysis gap/revalidation 1113 (+§8/§9) · backlog MIG-01…13 + AUD-01 + INDEX · tip `pkg-000015` · bullrun-launch-index · amanita-system-operator-contract · profiles.yaml `amanita-system` · restore card · this extract · peer requirements bridge · agent-store id above.

**Absent / Unknown:** dedicated `amanita-system-v-bridge.md`; whether OP scheduled Live Apache / D3 wave; exact full transcript JSONL path beyond agent-store id; Live media-import SUCCESS (Soft≠Live Keep).

### Decisions locked

- Soft Done ≠ Live Done; Soft≠Live honesty.  
- tip no invent flip on story materialize.  
- MIG-01…13 Soft closed; open residual = Live Apache/Simply + D3 + Live media-import (OP).  
- ≠ blockchain amanita-* · Alvasar OOS.  
- analysis.mdc: name ≠ create; no product code in extract-only / analysis runs unless CODE ask.  
- Extract run: no `dialog-restore-console.html` edit; no write under `analysis/dialog-bridges/`.

### Forbidden (for restore VAL paste)

- Claim Live Apache / media-import / D3 Done from Soft evidence.  
- Flip tip / activate pkg without OP.  
- Product code / commit/push unless explicitly ordered.  
- Edit restore console or write dialog-bridges from extract-only runs.  
- Encyclopedia dump — pointers + bootstrap + overlay only.

### Focus paths

- `clients/requirements/REQ-AMS-01-site-migration-crawl-without-admin.md`  
- `clients/docs/architecture/req-ams-01-site-migration/` (00–06)  
- `clients/docs/analysis/2026-12-05-1113-req-ams-01-revalidation-site-migration-hardening-mig-06-09.md` (§8/§9)  
- `clients/tasks/backlog-stories/req-ams-01-site-migration-crawl-without-admin/`  
- `clients/tasks/amanita-system-active-package.current.yaml` → `pkg-000015`  
- `clients/tasks/bullrun-launch-index.md`  
- `docs/methodology/Zeya888-builder-queue/contracts/amanita-system-operator-contract.md`

## Starting focus packet

### 1) Default filled bootstrap

```text
@.cursor/skills/validator/SKILL.md
@docs/methodology/Zeya888-builder-queue/prompts/migration/migration-role-bootstrap.md

builder_project: amanita-system
focus_role: validator
workspace_root: /Users/eslinko/Development/DOGEstonia

Запусти migration bootstrap строго для validator-роли.
Load validator skill role-lock; then role-bootstrap restore packet.
```

### 2) Overlay — must not lose after wipe

<!-- OVERLAY:START — HTML merge may append/replace card body below bootstrap -->

- **Active tip:** `pkg-000015` · STORY-AMS-MIG-13 Soft **Done** (verify ok).  
- **Queue:** MIG-01…13 Soft Done · AUD-01 Done · **0** Todo Soft stories.  
- **Open residual (OP-gated):** Live Apache/Simply proof · D3 / first real migrate (TESTING §6) · Live media-import — Soft≠Live.  
- **Honesty:** Soft≠Live · tip no invent flip · ≠ invent Live Done.  
- **Stale watch:** `clients/docs/tasks/amanita-system-mvp-dashboard.md` still shows MIG-12/13 Todo — prefer bullrun + backlog INDEX.  
- **Last agreed next (disk):** OP only — do not invent Live media-import Done (`bullrun-launch-index` Next default).  
- **Peer bridge (pointer only):** `docs/methodology/Zeya888-builder-queue/analysis/dialog-bridges/amanita-system-requirements-bridge.md`.  
- **Session paths:** focus `clients/` · REQ-AMS-01 · arch 00–06 · revalidation 1113 §9 Soft closed.

<!-- OVERLAY:END -->

## Smoke checklist

- [x] Title matches sidebar / card `data-title="Amanita system V"`
- [x] dialogType `validator` ↔ bootstrap `migration-validator.md` → role-bootstrap
- [x] builderProject `amanita-system` substituted; clientId empty
- [x] Starting focus = bootstrap + overlay
- [x] No invent beyond disk + confirmed arc

## Notes for later HTML merge

| Item | Suggestion |
|------|------------|
| Card id / title | `amanita-system-v` / `Amanita system V` (already Present) |
| Paste strategy | Keep default O/V bootstrap; **append** Stage-2 `@…/dialog-restore-extracts/amanita-system-v-extract.md` (or embed Overlay section) — do **not** replace bootstrap fence |
| Peer bridge | `analysis/dialog-bridges/amanita-system-requirements-bridge.md` — link only; do not copy body into card unless overlay needs a single REQ pointer |
| This run | **Did not** edit `dialog-restore-console.html` |

## Operator context (filled)

- dialogTitle=`Amanita system V` (card) / operator `Amanita System V`
- dialogType=`validator`
- builderProject=`amanita-system`
- clientId= (empty)
- topic= REQ-AMS-01 Soft closed; Live/D3 residual; restore extract
- already Done= MIG-01…13 Soft · AUD-01 · arch 00–06 · §9 Soft findings closed · tip pkg-000015
- must keep after wipe= Soft≠Live · tip pkg-000015 · open Live/D3/media · stale dashboard warning · next=OP only
