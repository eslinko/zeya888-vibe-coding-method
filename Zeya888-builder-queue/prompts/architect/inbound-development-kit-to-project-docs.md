# Architect — inbound Development Kit → project docs SSOT

**Категория:** architect (pre-PA / profile bootstrap follow-on)  
**Etalon wave:** [`doge-pay/docs/analysis/2026-12-18-inbound-kit-process-context-lock.md`](../../../../doge-pay/docs/analysis/2026-12-18-inbound-kit-process-context-lock.md)  
**Etalon closed:** [`doge-pay/docs/analysis/2026-12-18-inbound-kit-process-retro.md`](../../../../doge-pay/docs/analysis/2026-12-18-inbound-kit-process-retro.md) · canon tip `6d005a9` · VAL PASS  
**Plan shape:** [`.cursor/plans/doge-pay_inbound_kit_process.plan.md`](../../../../../.cursor/plans/doge-pay_inbound_kit_process.plan.md)  
**Pair VAL:** [`../validator/inbound-kit-transfer-validation.md`](../validator/inbound-kit-transfer-validation.md)  
**Не заменяет:** [`req-to-backlog-stories.md`](./req-to-backlog-stories.md) · [`high-invent-risk-story-intake.md`](../../guides/high-invent-risk-story-intake.md) · add-builder-profile  
**Метод:** [`.cursor/rules/analysis.mdc`](../../../../../.cursor/rules/analysis.mdc)

**Когда:** в `docs/inbound for requirements/` лежит объёмный Development Kit (requirements + UX + delivery + reference + AGENTS), профиль Builder Queue уже Present, а `{focus}/docs/requirements/` ещё Absent или не покрывает kit.

**Не этот промпт:** одиночный parent REQ scatter → [`cross-project-req-scatter.md`](./cross-project-req-scatter.md); invent STORY без proposal → high-invent-risk guide.

**Подстановка оператором:**

| Поле | Значение |
|------|----------|
| `$builderProject=` | ключ `profiles.yaml` (напр. `doge-pay`) |
| `$focusFolder=` | focus path (напр. `doge-pay`) |
| `$inboundKit=` | path to kit root under `docs/inbound for requirements/…` |
| `$planTitleCase=` | опц. TitleCase для `*_builder.plan.md` уже Present |

---

## Copy-paste

```text
@.cursor/rules/analysis.mdc
@docs/methodology/Zeya888-builder-queue/prompts/architect/inbound-development-kit-to-project-docs.md
@docs/methodology/Zeya888-builder-queue/guides/high-invent-risk-story-intake.md
@docs/methodology/Zeya888-builder-queue/contracts/$builderProject-operator-contract.md
@$inboundKit/README.md
@$inboundKit/AGENTS.md
$builderProject=
$focusFolder=
$inboundKit=

workspace_root: /Users/eslinko/Development/DOGEstonia

Architect — INBOUND DEVELOPMENT KIT → PROJECT DOCS SSOT.
builder_project: $builderProject · focus: $focusFolder
Inbound (READ-ONLY anti-drift): @$inboundKit

MODE: supervisor with OP. analysis.mdc. Claims path-based.
Do NOT: edit inbound kit; invent plugin/product code; materialize STORY/pkg without proposal+OP approve;
      invent LOVE/contracts/addresses; false Soft/Done; commit/push without OP.
Do NOT declare transfer complete on path existence / Status=named alone.

## Phase 0 — Context lock (chat)
Role, out-of-scope, Soft≠Live. Confirm profile --verify ok (or note FAIL).

## Phase 1 — Docs canon research (chat → OP lock)
Propose {focus}/docs/ tree from peers (requirements/, delivery/, ux/, reference/, architecture/, analysis/).
U2: pointer-to-inbound for binaries (PNG/zip) vs copy — default POINTER.
STOP for OP tree + mirror policy.

## Phase 2 — Coverage map (chat → OP lock)
Matrix: every kit file + PAY-* (or kit roadmap ids) → owner REQ/delivery path.
Statuses must be Present|Partial|Absent|Distorted|Residual — never `named` as completeness.
REQ granularity: prefer 1:1 kit requirements/* + delivery SSOT for roadmap (hybrid); do not invent 1 REQ per PAY unless OP asks.
Include kit AGENTS.md → {focus}/docs/IMPLEMENTATION-CONTRACT.md (or equivalent) as material unit.
STOP for OP.

## Phase 3 — Waves (materialize only after «запиши» / «волна N»)
A) docs tree + PROVENANCE + delivery/ux/reference INDEX; inbound untouched.
   Canonize AGENTS.md as IMPLEMENTATION-CONTRACT (full body); wire README + execution pipeline as mandatory coding-agent pre-read.
B) Canonical REQs under {focus}/docs/requirements/ (Purpose, Locked, Verified as-is, **full** AC bodies from kit, Related, name≠create) + INDEX with REQ doc vs Program Soft honesty.
   UX **text** specs in-repo; PNG remain pointers. QA: full scenarios + explicit **no real payments in test**.
C) Thin architecture if needed; mvp-dashboard + bullrun/backlog INDEX sync; high-invent-risk **proposal** only (no STORY files).
4) Drift audit §V → PASS/FAIL — **V5 = semantic coverage**, not path existence.
5) Push project canon → independent VAL ([inbound-kit-transfer-validation.md](../validator/inbound-kit-transfer-validation.md) + kit ZIP) **before** STORY approve / P1.3 / PHP.
6) Retro → prompt refinements if needed → dialog-restore Work catalog rebuild.

## Semantic fidelity (non-negotiable)
Canonization may change structure (reorg, dedupe, layer split, binary pointers). It must **not** reduce semantic completeness of material requirements without an explicit intentional Residual row visible to OP.
Forbidden without OP Residual: summarizing away acceptance criteria; shrinking security/ops constraints; dropping exception states; entity name-lists instead of field/constraint tables; Q-id ranges instead of scenarios; AGENTS via inbound pointer only; declaring transfer complete because target files exist (`named` ≠ Present).
Allowed: restructuring; terminology normalize; binary pointer-to-inbound; intentional Residual for plugin code Absent.

## Drift vulnerabilities (check each wave)
V1 scope inflation · V2 plan-over-ask · V3 inbound mutation · V4 dual SSOT · V5 **semantic** coverage hole (Present/Partial/Absent/Distorted/Residual — not `named`) ·
V6 order drift · V7 Soft≠Live · V8 invent facts · V9 layer smash · V10 method ghost ·
V11 console extract honesty · V12 nested git.

Handoff: coverage matrix path + IMPLEMENTATION-CONTRACT path + dashboard + proposal path (await approve) + VAL tip/SHA + --verify line.
```

---

## Примечания

- Worked example: doge-pay kit v1.0 → `doge-pay/docs/` (2026-12-18); closed at tip `6d005a9` after Semantic Fidelity + AGENTS contract remediations.
- After editing this file or prompts-manual: rebuild  
  `python3 docs/methodology/Zeya888-builder-queue/tools/build-dialog-restore-work-catalog.py`
