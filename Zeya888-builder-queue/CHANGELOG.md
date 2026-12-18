# Changelog — Zeya888 Builder Queue

## 1.4.103 — 2026-12-18

- Dialog-restore Work: demote **Inbound Development Kit** from top spotlight → standard `prompts/architect/` catalog card (+ Frequent snip); spotlights remain Markstack + High invent-risk only

## 1.4.102 — 2026-12-18

- Closed etalon: doge-pay inbound kit transfer VAL PASS @`6d005a9` — retro + prompt bake-in
- Architect inbound kit: AGENTS→IMPLEMENTATION-CONTRACT, semantic matrix statuses, remote VAL before STORY ([`inbound-development-kit-to-project-docs.md`](./prompts/architect/inbound-development-kit-to-project-docs.md))
- Validator pin tip `6d005a9`; AGENTS contract as material unit ([`inbound-kit-transfer-validation.md`](./prompts/validator/inbound-kit-transfer-validation.md))
- Dialog-restore Work spotlight: VAL link + closed retro; Frequent snip + catalog rebuild

## 1.4.101 — 2026-12-18

- Inbound kit transfer: **Semantic Fidelity Gate** — canonization may restructure but must not shrink material AC; V5 = Present/Partial/Absent/Distorted/Residual (not `named`)
- Architect: [`prompts/architect/inbound-development-kit-to-project-docs.md`](./prompts/architect/inbound-development-kit-to-project-docs.md)
- Validator: [`prompts/validator/inbound-kit-transfer-validation.md`](./prompts/validator/inbound-kit-transfer-validation.md) — forbid PASS on path existence alone; pin post-remediation SHA
- Etalon remediation: doge-pay docs FIX-01…09 (VAL FAIL after `75e7967`)

## 1.4.100 — 2026-12-18

- Validator prompt: remote-VAL bootstrap via **git** (`DOGE-Complaints/doge-pay@dev` + kit ZIP attach); no laptop path SSOT ([`inbound-kit-transfer-validation.md`](./prompts/validator/inbound-kit-transfer-validation.md))

## 1.4.99 — 2026-12-18

- Validator: [`prompts/validator/inbound-kit-transfer-validation.md`](./prompts/validator/inbound-kit-transfer-validation.md) — kit ZIP vs project docs purity + full nuance loss matrix (crypto/web3/UX/admin/settlement)

## 1.4.98 — 2026-12-18

- Process: inbound Development Kit → `{focus}/docs` + REQ + dashboard (etalon `doge-pay`); prompt [`inbound-development-kit-to-project-docs.md`](./prompts/architect/inbound-development-kit-to-project-docs.md)
- Dialog-restore Work: spotlight **Inbound Development Kit**; Frequent snip in [`prompts-manual.md`](./prompts/architect/prompts-manual.md)
- Etalon artifacts: `doge-pay/docs/requirements/01–05`, delivery/ux/reference pointers, coverage + story proposal (await OP)

## 1.4.97 — 2026-12-18

- Profile: **`doge-pay`** bootstrap — WordPress plugin (PHP); focus `doge-pay/`; remote https://github.com/DOGE-Complaints/doge-pay.git (empty at clone); pkg-000000 t00 marker; `ok 1 paths`
- Intake archived: [`specs/profile-intakes/done/doge-pay.yaml`](./specs/profile-intakes/done/doge-pay.yaml)
- Contract / plan / console: [`doge-pay-operator-contract.md`](./contracts/doge-pay-operator-contract.md) · [`.cursor/plans/Doge-Pay_builder.plan.md`](../../.cursor/plans/Doge-Pay_builder.plan.md) · workflow-console v1.2.31 · dialog-restore `doge-pay-o` / `doge-pay-v`

## 1.4.96 — 2026-12-13

- Process: backlog↔epic Status — mirror Soft Done into backlog after P3 gate PASS; recount DESYNC fail-closed; package Soft PASS only if 0 Todo in package backlog; REQ header `REQ doc` vs `Program Soft` ([`workflow.md`](./core/workflow.md), [`backlog-dashboard-maintenance.md`](./workflow/backlog-dashboard-maintenance.md), [`build-scope-dashboard-prompt.md`](./workflow/build-scope-dashboard-prompt.md), habits)
- Etalon: [`REQ-AMS-02`](../../clients/requirements/REQ-AMS-02-site-provisioning-temp-address-launch.md) header split; handoff [`2026-12-13-1216-handoff-zeya888-backlog-epic-status-desync.md`](../../clients/docs/analysis/2026-12-13-1216-handoff-zeya888-backlog-epic-status-desync.md)
- New: append-only [`WORKLOG.md`](./WORKLOG.md)

## 1.4.95 — 2026-12-11

- FP1: architect story-intake prompts resolve backlog via `$tasksRoot` (`tasks_dir` from `profiles.yaml`), not hardcoded `{project}/docs/tasks/` — [`req-to-backlog-stories.md`](./prompts/architect/req-to-backlog-stories.md), [`req-to-frontend-mixed-package.md`](./prompts/architect/req-to-frontend-mixed-package.md), [`req-to-ui-admin-layers.md`](./prompts/architect/req-to-ui-admin-layers.md)
- Dashboard stays `{focus}/docs/tasks/…` even when `tasks_dir` overridden (`amanita-system`: stories `clients/tasks`, dashboard `clients/docs/tasks`)
- Sync: [`dialog-restore-work-catalog.js`](./tools/dialog-restore-work-catalog.js) paste Phase 0; [`build-scope-dashboard-prompt.md`](./workflow/build-scope-dashboard-prompt.md) Discover; [`add-builder-profile.md`](./guides/add-builder-profile.md) override note

## 1.4.94 — 2026-12-08

- Bridge: Method Expert compose into method-ops chat **Zeya888** — Expert bridge section in [`zeya888` skill](./integration/cursor-skills/zeya888/SKILL.md); dual-`@` on restore card `id=zeya888`; dual-load note on Method Expert; thin INDEX / 01b / human-entry §6b
- REQ: [`analysis/REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md`](./analysis/REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md) implemented; process [`process-zeya888-method-expert-bridge-2026-12-08.md`](./analysis/process-zeya888-method-expert-bridge-2026-12-08.md)

## 1.4.93 — 2026-12-08

- Training: [`prompts/training/01b-method-skills-and-expert.md`](./prompts/training/01b-method-skills-and-expert.md) — Method Expert vs method-ops vs builder-session; wired INDEX / 01→01b→02 / human-entry / learning-path
- Docs: Method Expert in [`prompts/INDEX.md`](./prompts/INDEX.md), [`integration/cursor-setup.md`](./integration/cursor-setup.md) §2, curriculum/03, self-restore migration, portrait rule SSOT pointers

## 1.4.92 — 2026-12-08

- Skill: **Zeya888 Method Expert** (`.cursor/skills/zeya888-method-expert/` ≡ [`integration/cursor-skills/zeya888-method-expert/`](./integration/cursor-skills/zeya888-method-expert/)); dual-sync README + MANIFEST; Related from method-ops `zeya888`
- Brief: [`analysis/task-zeya888-method-expert-skill-2026-12-08.md`](./analysis/task-zeya888-method-expert-skill-2026-12-08.md) — create wave shipped; console card / extract deferred

## 1.4.91 — 2026-12-08

- Remediation (audit 1A/2B): `zeya888` `enabled: false` + dropped from workflow-console `BUILDER_PROJECTS` (`zeya888.me` Absent)
- Dialog-restore: O/V for `arweave`; O for `floou` / `zeya888-brand`; Stage-2 `@extract` only when file Present in extracts root (17 archived refs stripped); wired `amanita-system-v-extract.md`
- Hygiene: build-windows README for gateway/gpt/spa/identity; GPT thin `backlog-stories/INDEX.md` → epics/bullrun
- Docs: queueless waiver in [`guides/add-builder-profile.md`](./guides/add-builder-profile.md) + [`specs/profiles-fields.md`](./specs/profiles-fields.md); extract honesty in [`tools/dialog-restore-console.md`](./tools/dialog-restore-console.md)

## 1.4.90 — 2026-12-08

- Docs: HARD LOCK `$dialogTitle` ↔ card `id` ↔ restore `@extract` path — [`tools/dialog-restore-console.md`](./tools/dialog-restore-console.md) § Extract docking; risks (silent miss / orphan / false Present); sync extract README + [`migration-dialog-restore-extract.md`](./prompts/migration/migration-dialog-restore-extract.md) + root-cross
- Note: stale extracts moved under `analysis/dialog-restore-extracts/archive/` (re-author into folder root for Stage-2)

## 1.4.89 — 2026-12-04

- Fix: dialog-restore pins survive page reload — browser triple-store (`localStorage` + `sessionStorage` + `window.name`); empty `.local.js` stub ignored in merge; toolbar status `pins: ok` / `pins: Save pins`
- Docs: [`dialog-restore-console.md`](./tools/dialog-restore-console.md) § Pins

## 1.4.88 — 2026-12-04

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — pin (☆/★) on init/work cards; Pinned section; dual-store `localStorage` + [`dialog-restore-pins.local.js`](./tools/dialog-restore-pins.local.js) (gitignored); toolbar **Save pins** / **Copy pins JSON**
- Docs: [`dialog-restore-console.md`](./tools/dialog-restore-console.md) § Pins; example [`dialog-restore-pins.local.js.example`](./tools/dialog-restore-pins.local.js.example)

## 1.4.87 — 2026-12-03

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — O/V bootstrap cards **Amanita system O** / **Amanita system V** (`amanita-system-o` / `amanita-system-v`)

## 1.4.86 — 2026-12-03

- Profile: `amanita-system` — focus `clients/` (WordPress/WooCommerce LLM kit; MCP + SSH/WP-CLI)
- `tasks_dir` override `clients/tasks` (no `clients/docs/`); skill `wordpress-pro` / `python-pro`; test `system-check.py`
- Contract + plan: [`contracts/amanita-system-operator-contract.md`](./contracts/amanita-system-operator-contract.md) · `.cursor/plans/Amanita-system_builder.plan.md`
- Tasks SSOT: `clients/tasks/` pkg-000000 bootstrap (ok 1 paths); `.gitignore` `!/tasks/`; `SYSTEM+=tasks` in system-check
- Boundaries: ≠ blockchain `amanita-*`; Alvasar OOS
- Sync: profiles.yaml, input-package-spec, workflow / session-starter / queue-manual / MANIFEST, workflow-console v1.2.30, builder-session + habits; intake → `profile-intakes/done/amanita-system.yaml`

## 1.4.85 — 2026-11-27

- Frequent: [`prompts/architect/prompts-manual.md`](./prompts/architect/prompts-manual.md) — **Стори-wave · 3 слоя · без отдельных REQ** (top priority; `$packages` / `$keys`)
- Sync: regenerate [`dialog-restore-work-catalog.js`](./tools/dialog-restore-work-catalog.js) (frequent=12)

## 1.4.84 — 2026-11-26

- Profile: `connector` — focus `doge-connector/` (relocated from `wallet POC/connector`, nested `.git` preserved)
- Stack: Vite + TypeScript + Vitest + Playwright + viem; skills `typescript-pro` / `javascript-pro`
- Contract + plan: [`contracts/connector-operator-contract.md`](./contracts/connector-operator-contract.md) · `.cursor/plans/Connector_builder.plan.md`
- Tasks SSOT: `doge-connector/docs/tasks/` pkg-000000 bootstrap (ok 1 paths)
- Sync: profiles.yaml, input-package-spec, workflow / session-starter / queue-manual / MANIFEST, workflow-console v1.2.29, dialog-restore O/V, builder-session + habits; intake → `profile-intakes/done/connector.yaml`

## 1.4.83 — 2026-11-25

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — Markstack spotlight link **UX ZIP** → [`prompts/ux/ux_Browser_Render_to_Design_Review_BOOTSTRAP_v1.0_RU.md`](./prompts/ux/ux_Browser_Render_to_Design_Review_BOOTSTRAP_v1.0_RU.md) (ZIP residual for Markstack intake)
- Sync: [`dialog-restore-console.md`](./tools/dialog-restore-console.md)

## 1.4.82 — 2026-11-24

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — Work spotlight **High invent-risk** (guide attach + jumps) beside Markstack
- Prompts: IF high invent-risk STOP lines inside Copy-paste of `req-to-backlog-stories` / `req-to-ui-admin-layers` (A+B) / `req-to-frontend-mixed-package`
- Tools: `build-dialog-restore-work-catalog.py` — match `## Copy-paste A|B…` headings (fixes ui-admin paste extract)
- Sync: regenerate [`dialog-restore-work-catalog.js`](./tools/dialog-restore-work-catalog.js); [`dialog-restore-console.md`](./tools/dialog-restore-console.md)

## 1.4.81 — 2026-11-24

- Guide: [`guides/high-invent-risk-story-intake.md`](./guides/high-invent-risk-story-intake.md) — OP scope **only** proposal-on-disk + coverage matrix (practices 2+3); not a full wallet ritual import
- Advisory on [`req-to-backlog-stories`](./prompts/architect/req-to-backlog-stories.md) / [`req-to-ui-admin-layers`](./prompts/architect/req-to-ui-admin-layers.md) / [`req-to-frontend-mixed-package`](./prompts/architect/req-to-frontend-mixed-package.md): IF high invent-risk → STOP materialize, run guide first
- Analysis plan lock: [`analysis/plan-modernize-zeya888-quality-depth-2026-11-23.md`](./analysis/plan-modernize-zeya888-quality-depth-2026-11-23.md) — extract 1,4–10 / M3–M6 cancelled for this wave
- Sync: MANIFEST

## 1.4.80 — 2026-11-21

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — section jump anchors on `h2` (`sec-*`); scroll offset = sticky `header` height (заголовок не под тулбаром)
- Sync: [`dialog-restore-console.md`](./tools/dialog-restore-console.md)

## 1.4.79 — 2026-11-21

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — UI brand **Zeya888 Method**; Markstack links copy `@path` + open `_blank`; Work section ▴/▾ jump (no collapse)
- Sync: [`dialog-restore-console.md`](./tools/dialog-restore-console.md)

## 1.4.78 — 2026-11-20

- Profiles: `amanita-bot` / `amanita-contracts` / `amanita-scripts` / `amanita-arweave` — nested peer under `amanita/` (**not** `clients.yaml`)
- Guides: nested ≠ only client tenancy (`add-builder-profile` §0, `profiles-fields` §Nested)
- Contracts + Gateway-clone plans + tasks SSOT bootstrap ×4; restore O/V cards (no Root)
- Sync: workflow / session-starter / queue-manual / MANIFEST / builder-session SKILL / habits / workflow-console / input-package-spec

## 1.4.77 — 2026-11-20

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — Work surface **Markstack** spotlight (links + attach ⎘); not Init
- Sync: [`dialog-restore-console.md`](./tools/dialog-restore-console.md)

## 1.4.76 — 2026-11-20

- Tools: fix Work Frequent copy — unique `frequent-{idx}` ids (RU slug collision); `copyPromptById` uses `pre` inside card
- Prompts: [`architect/prompts-manual.md`](./prompts/architect/prompts-manual.md) — snip «Стыковки в REQ после всех стори» → Frequent via catalog rebuild
- Sync: regenerate [`dialog-restore-work-catalog.js`](./tools/dialog-restore-work-catalog.js)

## 1.4.75 — 2026-11-19

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — root surface **Инициализация** / **Рабочие промпты**; init keeps restore/fresh
- Tools: [`build-dialog-restore-work-catalog.py`](./tools/build-dialog-restore-work-catalog.py) → [`dialog-restore-work-catalog.js`](./tools/dialog-restore-work-catalog.js) (prompts/ + frequent)
- Prompts: structure [`architect/prompts-manual.md`](./prompts/architect/prompts-manual.md) (Frequent order = UI priority)
- Sync: [`dialog-restore-console.md`](./tools/dialog-restore-console.md), prompts INDEX

## 1.4.74 — 2026-11-18

- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — modes **Восстановить workspace** / **Запустить новый** (dual paste restore vs bootstrap)
- Tools: [`dialog-restore-console.md`](./tools/dialog-restore-console.md) — operator manual + new-profile O/V checklist
- Extract: [`zeya888-extract.md`](./analysis/dialog-restore-extracts/zeya888-extract.md) — console↔profiles linkage; peer in add-builder-profile §1.1
- Sync: MANIFEST, extracts README

## 1.4.73 — 2026-11-18

- Analysis: [`analysis/dialog-restore-extracts/zeya888-extract.md`](./analysis/dialog-restore-extracts/zeya888-extract.md) — Method card from peer bridge (bridge kept)
- Tools: [`dialog-restore-console.html`](./tools/dialog-restore-console.html) — stage-2 `@extract` on 14 V + Root + Cross + Zeya888; Method Stage1 = skill (no `@bridge`)
- Sync: extracts README, dialog-bridges peer note, MANIFEST

## 1.4.72 — 2026-11-18

- Migration: rename repair lane → [`migration-dialog-restore-extract-fixup.md`](./prompts/migration/migration-dialog-restore-extract-fixup.md) (доработка существующего extract; убран misnamed `*-mirror`)
- Sync: peers / INDEX / MANIFEST / extracts README

## 1.4.71 — 2026-11-18

- Migration: harden [`migration-dialog-restore-extract-root-cross.md`](./prompts/migration/migration-dialog-restore-extract-root-cross.md) — tip-honesty (disk Meta > chat), Tip honesty table, Overlay OPEN gate
- Migration: repair prompt for existing `*-extract.md` (Meta vs claims + thin patch) — later renamed fixup in 1.4.72
- Sync: prompts INDEX, MANIFEST, dialog-restore-extracts README, O/V extract peer

## 1.4.70 — 2026-11-18

- Migration: [`prompts/migration/migration-dialog-restore-extract-root-cross.md`](./prompts/migration/migration-dialog-restore-extract-root-cross.md) — Root/Cross/system-root extract (`$rootKind=client_tenancy|doge_platform`; orientation init + overlay)
- Sync: peer on O/V restore-extract; prompts INDEX; MANIFEST; dialog-restore-extracts README
- Note: HTML concat (V + Root/Cross) — later wave after extracts filled

## 1.4.69 — 2026-11-18

- Migration: [`prompts/migration/migration-dialog-restore-extract.md`](./prompts/migration/migration-dialog-restore-extract.md) — живой диалог → restore extract (контекст + bootstrap starting focus по `$dialogType`)
- Analysis: output home [`analysis/dialog-restore-extracts/`](./analysis/dialog-restore-extracts/) (`{sidebar-slug}-extract.md`); peer note в dialog-bridges README
- Sync: prompts INDEX, MANIFEST; HTML merge из extracts — later wave

## 1.4.68 — 2026-11-18

- Skills: **orchestrator** + **validator** role-lock (`.cursor/skills/{orchestrator,validator}/` ≡ `integration/cursor-skills/…`)
- Migration: wrappers + role-bootstrap `@` / branch by `focus_role` → role skills
- Tools: regenerate [`dialog-restore-console.html`](./tools/dialog-restore-console.html) O/V pastes with role skills
- Sync: cursor-skills README, cursor-setup, MANIFEST; Related on Zeya888 / builder-session

## 1.4.67 — 2026-11-18

- Tools: [`tools/dialog-restore-console.html`](./tools/dialog-restore-console.html) — collapsed cards + one-click copy for existing O/V/Root/special Agent chats (no B)
- Skill: **Zeya888** method-ops (`.cursor/skills/zeya888/` ≡ [`integration/cursor-skills/zeya888/`](./integration/cursor-skills/zeya888/)); dual-sync README
- Bridge: refresh [`analysis/dialog-bridges/alvasar-gpt-profile-bootstrap-bridge.md`](./analysis/dialog-bridges/alvasar-gpt-profile-bootstrap-bridge.md) (sidebar **Zeya888** paste-packet)
- Analysis: triage report [`analysis/analysis-triage-2026-11-18.md`](./analysis/analysis-triage-2026-11-18.md) (Mode A — no deletes)
- Sync: migration wrappers + role-bootstrap enum += `alvasar-gpt`

## 1.4.66 — 2026-11-16

- Architect: [`prompts/architect/ux-package-bootstrap-universal.md`](./prompts/architect/ux-package-bootstrap-universal.md) — UX dialog: `UX-PROMPTS.md` (post ADMIN-01) → ZIP артборд+companion `.md` → ADMIN-02
- Sync: req-to-ui-admin-layers (A handoff) / req-to-frontend-mixed-package ui_first / prompts INDEX / MANIFEST / curriculum 06 / from-cross-project-req-to-story-packages §2–§3

## 1.4.65 — 2026-11-16

- Vendor: portable Cursor skill [`integration/cursor-skills/builder-session/SKILL.md`](./integration/cursor-skills/builder-session/SKILL.md) (= workspace `.cursor/skills/builder-session/`); dual-sync rule in [`integration/cursor-skills/README.md`](./integration/cursor-skills/README.md)
- Docs: [`integration/cursor-setup.md`](./integration/cursor-setup.md) §0/§2 — package **Yes** + restore one-liner; MANIFEST row + Propagation п.3 → оба пути

## 1.4.64 — 2026-11-15

- Profile: `alvasar-gpt` (`focus_folder: clients/Alvasar/gpt`, GPT Instructions; skill `openai-custom-gpt-builder` as GPT UI) — nested under Alvasar client tenancy; `profiles.yaml`, console v1.2.27, tasks bootstrap pkg-000000, [alvasar-gpt-operator-contract.md](./contracts/alvasar-gpt-operator-contract.md), `.cursor/plans/Alvasar-GPT_builder.plan.md` (+ portable copy in client git)
- Registry: [`specs/clients.yaml`](./specs/clients.yaml) / `CLIENT.yaml` += `alvasar-gpt`; instruction corpora remain Absent (`analysis.mdc` name ≠ create)
- Sync: queue-manual §5n, workflow / session-starter / input-package-spec / builder-session / habits / MANIFEST; intake → `specs/profile-intakes/done/alvasar-gpt.yaml`

## 1.4.63 — 2026-10-31

- Profile: `telegram` (`focus_folder: doge-telegram`, Python Telegram channel transport → doge-ai-bridge `/v1/channel/*`) — clone [DOGE-Complaints/doge-telegram](https://github.com/DOGE-Complaints/doge-telegram.git) `dev`, `profiles.yaml`, console v1.2.26, tasks bootstrap pkg-000000, [telegram-operator-contract.md](./contracts/telegram-operator-contract.md), `.cursor/plans/Telegram_builder.plan.md`
- Sync: queue-manual §5n, workflow / session-starter / input-package-spec / migration enums / builder-session / habits / MANIFEST; intake → `specs/profile-intakes/done/telegram.yaml`

## 1.4.62 — 2026-10-24

- Architect: [`prompts/architect/client-product-root-orientation.md`](./prompts/architect/client-product-root-orientation.md) — client tenancy root chat (`$clientId`); DOGE classic-four prompts labeled as DOGE-only
- Training/docs: from-cross-project guide branch client vs DOGE; curriculum 05/06 + human-entry; training 03A/04A @ client-tenancy; scatter/audit Alvasar `$targetProjects` cheat
- Operator: [`operator-root-subagent-run.md`](./prompts/operator/operator-root-subagent-run.md) — `hasUxPipeline` from profile/console; Alvasar example keys
- Sync: prompts/INDEX, MANIFEST

## 1.4.61 — 2026-10-24

- Client tenancy: [`guides/client-tenancy.md`](./guides/client-tenancy.md) · [`specs/clients.yaml`](./specs/clients.yaml) — nested `focus_folder` under `clients/<Client>/`; DOGE flat peers unchanged
- Nested path docs: [`specs/profiles-fields.md`](./specs/profiles-fields.md) §Nested · [`guides/add-builder-profile.md`](./guides/add-builder-profile.md) §0
- Profiles: `alvasar-backend` / `alvasar-ui` (pilot Alvasar — Python + RN Web; bootstrap pkg-000000; portable plans under `clients/Alvasar/.cursor/plans/`)
- Contracts: [alvasar-backend-operator-contract.md](./contracts/alvasar-backend-operator-contract.md) · [alvasar-ui-operator-contract.md](./contracts/alvasar-ui-operator-contract.md)
- Sync: console v1.2.25, queue-manual §5l/§5m, workflow / session-starter / input-package-spec / migration enums / builder-session / habits / MANIFEST; intakes → `specs/profile-intakes/done/`
- Gap/triage: `docs/analysis/zeya888-multi-client-layout-*-2026-10-24.md` · OP plan `.cursor/plans/OP-zeya888-multi-client-alvasar-pilot-20261024.plan.md`

## 1.4.60 — 2026-10-21

- Training: [`prompts/training/05a-markstack-story-intake.md`](./prompts/training/05a-markstack-story-intake.md) — Markstack L1→L1.5→L2 (route A, optional after 04A)
- Sync: training/INDEX, prompts/INDEX, learning-path, human-entry-manual, 04A handoff, curriculum/06, guides/markstack training pointer

## 1.4.59 — 2026-10-21

- Markstack (L1 → L1.5 → L2 story intake from live residual / screens): [`guides/markstack.md`](./guides/markstack.md)
- Prompt: [`prompts/architect/markstack-intake.md`](./prompts/architect/markstack-intake.md)
- Provenance: `spa-app/docs/analysis/method-l1-l15-l2-story-intake-and-retrospective-2026-10-21.md` (alias Markstack)
- Sync: prompts/INDEX, MANIFEST, curriculum/06, from-cross-project-req-to-story-packages, req-to-backlog-stories advisory, builder-operator-habits, zeya888-operator-method

## 1.4.58 — 2026-10-16

- Profile: `floou` (`focus_folder: Floou`, Solidity / LSP7 token, skill `solidity-auditor`) — clone [eslinko/floou](https://github.com/eslinko/floou.git) `dev`, `profiles.yaml`, console v1.2.24, tasks bootstrap pkg-000000, [floou-operator-contract.md](./contracts/floou-operator-contract.md), `.cursor/plans/Floou_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5k / MANIFEST / input-package-spec / builder-session SKILL / builder-operator-habits / migration role lists; intake → `specs/profile-intakes/done/floou.yaml`

## 1.4.57 — 2026-10-16

- Migration: [`prompts/migration/migration-profile-from-checked-out-dir.md`](./prompts/migration/migration-profile-from-checked-out-dir.md) — optional `$git_repo` / `$git_branch`; empty git → existing `$focus_folder`; non-empty → clone into `$focus_folder` on verb
- Sync: guides/add-builder-profile §0/§3, migration-add-builder-profile note, prompts/INDEX, MANIFEST

## 1.4.56 — 2026-10-13

- Architect: [`prompts/architect/req-to-ui-admin-layers.md`](./prompts/architect/req-to-ui-admin-layers.md) — dual copy-paste: **A** full ADMIN-01…06; **B** UX-ready (omit 01/02; first = ADMIN-03; artboards+per-artboard specs → full file table in Вход)
- Sync: prompts/INDEX, MANIFEST, curriculum/06, guide

## 1.4.55 — 2026-10-11

- Migration: [`tools/export-workspace-chats.py`](./tools/export-workspace-chats.py) — read-only export of workspace Agent/Composer chats → markdown handoff packs (no sidebar rehydrate)
- Prompt: [`prompts/migration/migration-workspace-chat-export.md`](./prompts/migration/migration-workspace-chat-export.md)
- Sync: INDEX, MANIFEST; pointer from `migration-self-restore-zeya888-method.md`

## 1.4.54 — 2026-09-25

- Architect companion: [`prompts/architect/decision-point-human-language.md`](./prompts/architect/decision-point-human-language.md) — ОЯЗ Decision-point + ethics/architecture fit (parent: target-tech-architecture)
- Sync: INDEX, MANIFEST, target-tech-architecture notes, curriculum 06, guide

## 1.4.53 — 2026-09-23

- Architect: rename `req-to-target-tech-architecture.md` → [`target-tech-architecture.md`](./prompts/architect/target-tech-architecture.md); inputs on equal footing: `$requirementDoc` and/or `$storyPackageDir` / `$storyList`
- New interview prefix: `zeya888.target-tech-arch-interview-…` (historical `zeya888.req-*-tech-arch-interview-*` unchanged)
- Sync: INDEX, MANIFEST, curriculum 06, guide (+ cheat-sheet vars), workflow, story/mixed advisories, REQ7 step 3 paths

## 1.4.52 — 2026-09-21

- Architect: один промпт target-tech-architecture (тогда как `req-to-target-tech-architecture.md`) — functional и deployability-gap; packaging (Git ownership ≠ image packaging) — пакет тем того же прогона; renamed in 1.4.53
- Удалён прежний узкий промпт infra/deployability; новые interview только `zeya888.req-target-tech-arch-interview-…` (старые файлы отчётов не переименовывать)
- Sync: INDEX, MANIFEST, curriculum 06, guide, workflow, story/mixed advisories, REQ7 шаг 3 / 3e

## 1.4.51 — 2026-09-21

- Profile `threads`: stack lock — `Python 3.11 + FastAPI + uvicorn + httpx`; skill `python-pro`; `test_command` → `cd doge-threads && python3 -m pytest -q`
- Sync: `profiles.yaml`, console v1.2.23, contract, `Threads_builder.plan.md`, pipeline / bullrun / t00, workflow / queue-manual §5j / session-starter / builder-session SKILL / habits; intake archive `done/threads.yaml`
- Note: product FastAPI scaffold remains REQ0 (Phase 0 fails until pytest lands)

## 1.4.50 — 2026-09-19

- Guide (EN): [`guides/from-cross-project-req-to-story-packages.md`](./guides/from-cross-project-req-to-story-packages.md) — human sequence parent → child REQ → tech arch → STORY/ADMIN
- REQ7 copy-paste (RU): [`docs/requirements backlog/REQ7-architect-copy-paste-process.md`](../../requirements%20backlog/REQ7-architect-copy-paste-process.md) — filled Wave 1 fences
- Architect Projects map: `threads` → `doge-threads/docs/requirements/` in parent-requirement + scatter; consistency-audit resolve includes doge-threads
- Sync: prompts/INDEX, MANIFEST

## 1.4.49 — 2026-09-19

- Profile: `threads` (`focus_folder: doge-threads`, stack Unknown) — clone [DOGE-Complaints/doge-threads](https://github.com/DOGE-Complaints/doge-threads) `dev`, `profiles.yaml`, console v1.2.22, tasks bootstrap pkg-000000, [threads-operator-contract.md](./contracts/threads-operator-contract.md), `.cursor/plans/Threads_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5j / MANIFEST / input-package-spec / builder-session SKILL / builder-operator-habits; migration role wrappers; intake → `specs/profile-intakes/done/threads.yaml`
- Note: alias `threads` ≠ folder `doge-threads/`

## 1.4.48 — 2026-09-19

- Migration: [`prompts/migration/migration-profile-from-checked-out-dir.md`](./prompts/migration/migration-profile-from-checked-out-dir.md) — checked-out dir → inspect → intake → materialize (wrapper; delegates checklist to add-builder-profile)
- Sync: prompts/INDEX, MANIFEST; pointers in `migration-add-builder-profile.md` + `guides/add-builder-profile.md`

## 1.4.47 — 2026-09-19

- Lightweight follow-up (post-Done, no new STORY): [`guides/lightweight-followup.md`](./guides/lightweight-followup.md) — hard-fail complexity gate (fail closed)
- Prompts: [`lightweight-followup-triage.md`](./prompts/operator/lightweight-followup-triage.md) (1A) → [`lightweight-followup-author.md`](./prompts/operator/lightweight-followup-author.md) (dual plans + LAUNCH + thin Task 2B)
- Sync: prompts/INDEX, MANIFEST, migration-validator VAL branches, migration-role-bootstrap validator pointer; observe note link

## 1.4.46 — 2026-09-18

- Migration: [`prompts/migration/migration-zeya888-brand-landing-infra-transfer.md`](./prompts/migration/migration-zeya888-brand-landing-infra-transfer.md) — execute landing→`zeya888` infra transfer (1A, static, 7 locales, no NC)
- Sync: `zeya888-brand` in migration-role-bootstrap + builder/validator/orchestrator wrappers + self-restore; prompts/INDEX; MANIFEST

## 1.4.45 — 2026-09-18

- Profile: `zeya888-brand` (`focus_folder: zeya888`, stack Unknown, provisional skill `javascript-pro`) — clone [eslinko/zeya888](https://github.com/eslinko/zeya888) `dev`, `profiles.yaml`, console v1.2.21, tasks bootstrap pkg-000000, [zeya888-brand-operator-contract.md](./contracts/zeya888-brand-operator-contract.md), `.cursor/plans/Zeya888-Brand_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5i / MANIFEST / input-package-spec / builder-session SKILL / builder-operator-habits; intake → `specs/profile-intakes/done/zeya888-brand.yaml`
- Note: **не** путать с profile `zeya888` / focus `zeya888.me` (WordPress)

## 1.4.44 — 2026-09-16

- Translate human learning entry layer to **English**: `curriculum/human-entry-manual.md`, `curriculum/learning-path.md`, `guides/consultation-positioning.md`, `prompts/training/*`, README first-entry, related routing strings
- Note: older curriculum modules 01–06 body text may remain Russian; entry path is EN

## 1.4.43 — 2026-09-16

- Human learning layer: [`curriculum/human-entry-manual.md`](./curriculum/human-entry-manual.md); dual routes in [`curriculum/learning-path.md`](./curriculum/learning-path.md); [`prompts/training/`](./prompts/training/) (01–02–03A/03B–04A); [`guides/consultation-positioning.md`](./guides/consultation-positioning.md)
- Canon: session-starter §3.5 P5 scaffold (not P4); verify FAIL semantics in curriculum/04; cursor-setup delivery composition
- Sync: README first-entry, prompts/INDEX training/, MANIFEST; reconcile note [`analysis/zeya888.product-docs-gap-reconcile-local-2026-09-16.md`](./analysis/zeya888.product-docs-gap-reconcile-local-2026-09-16.md)

## 1.4.42 — 2026-09-13

- Architect interview: Decision-point protocol in `req-to-target-tech-architecture.md` — on every choice question: options analytics + architecture/project fit + mandatory recommendation; operator decides

## 1.4.41 — 2026-09-13

- Architect: `req-to-target-tech-architecture.md` — functional / mid-lifecycle REQ → target tech architecture of focus (+ CTO/CPO interview); use-case table; not STORY/tasks (renamed → `target-tech-architecture.md` in 1.4.53)
- Clarify: прежний узкий infra/deployability промпт сведён в `req-to-target-tech-architecture.md` (запись 1.4.52)
- Sync: prompts/INDEX, MANIFEST, curriculum/06, workflow §PA Pre-PA

## 1.4.40 — 2026-09-12

- Architect: per-project REQ → interactive CTO/CPO interview → `{focus}/docs/architecture/` + interview report; packaging seam checklist (Git ownership ≠ image packaging). Промпт позже сведён в `req-to-target-tech-architecture.md` (1.4.52)
- Sync: prompts/INDEX, MANIFEST, curriculum/06, workflow §PA Pre-PA; advisory in req-to-backlog-stories / req-to-frontend-mixed-package

## 1.4.39 — 2026-09-10

- Profile: `aibridge` (`focus_folder: doge-ai-bridge`, Python Responses→Story Intake bridge, skill `python-pro`) — clone [doge-ai-bridge](https://github.com/DOGE-Complaints/doge-ai-bridge) `dev`, `profiles.yaml`, console v1.2.20, tasks bootstrap pkg-000000, [aibridge-operator-contract.md](./contracts/aibridge-operator-contract.md), `.cursor/plans/aibridge_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5h / MANIFEST / input-package-spec / builder-session SKILL / builder-operator-habits; intake → `specs/profile-intakes/done/aibridge.yaml`
- Note: REQ-47.1 relocated → `doge-ai-bridge/docs/requirements/REQ-01-doge-ai-bridge-runtime.md` (2026-09-10)

## 1.4.38 — 2026-09-02

- Profile: `dogestonia` (`focus_folder: dogestonia-app`, React Native/Expo iOS/Android/web, skill `react-native-expert`, `hasUxPipeline` + spa UI visual pipeline) — `profiles.yaml`, console v1.2.19, tasks bootstrap pkg-000000, [dogestonia-operator-contract.md](./contracts/dogestonia-operator-contract.md), `.cursor/plans/DOGEstonia_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5g / MANIFEST / input-package-spec / builder-session SKILL / builder-operator-habits; intake → `specs/profile-intakes/done/dogestonia.yaml`

## 1.4.37 — 2026-09-02

- Profile: `arweave` (`focus_folder: dogestonia-arweave-uploader`, Node.js Arweave/crypto, skill `javascript-pro`) — `profiles.yaml`, console v1.2.18, tasks bootstrap pkg-000000, [arweave-operator-contract.md](./contracts/arweave-operator-contract.md), `.cursor/plans/Arweave_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5f / MANIFEST / input-package-spec / builder-session SKILL / builder-operator-habits; intake → `specs/profile-intakes/done/arweave.yaml`

## 1.4.36 — 2026-09-02

- Profile intake: [`specs/profile-intakes/`](./specs/profile-intakes/) — alias (`profile_key`) + path (`focus_folder`) YAML; template + `done/` archive
- Prompt: [`prompts/migration/migration-add-builder-profile.md`](./prompts/migration/migration-add-builder-profile.md) — plan→materialize bootstrap по [`guides/add-builder-profile.md`](./guides/add-builder-profile.md) §1
- Sync: add-builder-profile §0/§3, add_builder_profile.plan.md, profiles-fields, curriculum/05, prompts/INDEX, MANIFEST

## 1.4.35 — 2026-09-01

- Architect: [`prompts/architect/req-to-frontend-mixed-package.md`](./prompts/architect/req-to-frontend-mixed-package.md) — FE mixed REQ → classify `ui_first`/`tech_first`; ADMIN projected + product STORY in one NEW package (plan → materialize)
- Sync: prompts/INDEX, MANIFEST, curriculum/06, workflow §PA Pre-PA, req-to-backlog-stories / req-to-ui-admin-layers, scatter/bootstrap, zeya888-operator-method.mdc

## 1.4.34 — 2026-08-28

- Architect audit: [`prompts/architect/cross-project-req-consistency-audit.md`](./prompts/architect/cross-project-req-consistency-audit.md) — parent+child REQ vs operator target; report in `docs/analysis/`; mandatory clarify if goal unclear

## 1.4.33 — 2026-08-25

- Architect scatter: [`prompts/architect/cross-project-req-scatter.md`](./prompts/architect/cross-project-req-scatter.md) — parent → child REQs in `{project}/docs/requirements/` (write after impact; без STORY/pkg)

## 1.4.32 — 2026-08-25

- Architect session lock: [`prompts/architect/cross-project-requirements-backlog-bootstrap.md`](./prompts/architect/cross-project-requirements-backlog-bootstrap.md) — parent REQs из `docs/requirements backlog/` across gateway/identity/spa/gpt

## 1.4.31 — 2026-08-16

- Prompts: `operator-root-start` / `wave` / `subagent-run` — секция **Юзкейсы** + таблица идентификации (MVP titles vs Phase B `*_agent_id`)

## 1.4.30 — 2026-08-14

- Profile: `zeya888` (`focus_folder: zeya888.me`, WordPress/PHP, skill `wordpress-pro`) — `profiles.yaml`, console, tasks bootstrap, [zeya888-operator-contract.md](./contracts/zeya888-operator-contract.md), `.cursor/plans/Zeya888_builder.plan.md`
- Sync: workflow / session-starter / queue-manual §5e / MANIFEST / builder-session SKILL / builder-operator-habits

## 1.4.29 — 2026-08-14

- Prompt: [`prompts/operator/operator-root-subagent-run.md`](./prompts/operator/operator-root-subagent-run.md) — transpose etalon → `.cursor/plans/OP-<project>-<slug>.plan.md` (profile + queue, console-fill fences), then process/session/wave + overnight
- Sync: how-to §1/§5, orchestrator-builder-reference §3, prompts/INDEX

## 1.4.28 — 2026-08-13

- Archive: [`examples/reference-plans/Orchestrator_Builder_Reference.plan.md`](./examples/reference-plans/Orchestrator_Builder_Reference.plan.md) — teaching snapshot эталона OP overnight рядом с builder plans
- Sync: reference-plans/README, MANIFEST

## 1.4.27 — 2026-08-13

- Guide: [`guides/operator-how-to-run-queue.md`](./guides/operator-how-to-run-queue.md) — простой мануал: как задать очередь стори/багов и запустить OP overnight
- Sync: curriculum/00 FAQ, operator-root-orchestrator, subagent-run, reference Related, MANIFEST

## 1.4.26 — 2026-08-13

- Guide: [`guides/orchestrator-builder-reference.md`](./guides/orchestrator-builder-reference.md) — universal proven Phase B overnight (two subagents, non-stop, plan-sim v1)
- Prompt: [`prompts/operator/operator-root-subagent-run.md`](./prompts/operator/operator-root-subagent-run.md) — `$builderProject` + free-form `$queueSpec` → process/session/wave + run
- Sync: operator-root-orchestrator §Phase B proven path; `.cursor/plans/Orchestrator_Builder_Reference.md` → pointer; INDEX/MANIFEST

## 1.4.25 — 2026-08-12

- Prompt: [`prompts/operator/operator-root-start.md`](./prompts/operator/operator-root-start.md) — bootstrap OP: `$builderProject=` only → session YAML + bind Ask (reuse|create|task)
- Guide: Bootstrap § + `DELIVER_TO` in handoff packet; START vs WAVE links
- Sync: operator-root-wave presuppose session; prompts/INDEX, MANIFEST

## 1.4.24 — 2026-08-12

- Guide: [`guides/operator-root-orchestrator.md`](./guides/operator-root-orchestrator.md) — root OP → builder/validator subagents (process + MVP/Task/SDK roadmap)
- Prompt: [`prompts/operator/operator-root-wave.md`](./prompts/operator/operator-root-wave.md) — wave MD + handoff packets
- Sync: prompts/INDEX (category `operator/`), MANIFEST

## 1.4.23 — 2026-08-09

- Architect prompts materialize: sync package INDEX + `{project}-mvp-dashboard.md` (backlog-dashboard-maintenance) — parent-REQ, req-to-backlog-stories, req-to-ui-admin-layers

## 1.4.22 — 2026-08-09

- REQ→backlog prompts: drop `$backlogPackage` input; non-UI auto reuse|new; UI always NEW package — [`req-to-backlog-stories.md`](./prompts/architect/req-to-backlog-stories.md), [`req-to-ui-admin-layers.md`](./prompts/architect/req-to-ui-admin-layers.md)

## 1.4.21 — 2026-08-09

- Architect: [`prompts/architect/req-to-backlog-stories.md`](./prompts/architect/req-to-backlog-stories.md) — non-UI REQ → backlog STORY package (plan → materialize)
- Architect: [`prompts/architect/req-to-ui-admin-layers.md`](./prompts/architect/req-to-ui-admin-layers.md) — UI REQ → ADMIN-01…06 + BRIEF/INDEX (канон public-home)
- Sync: prompts/INDEX, MANIFEST, curriculum/06, workflow §PA Pre-PA

## 1.4.20 — 2026-08-09

- Orientation prompt: MODE read-only + STOP after A–C; Handoff none; no PA/P1 suggestions — [`prompts/architect/cross-project-system-orientation.md`](./prompts/architect/cross-project-system-orientation.md)

## 1.4.19 — 2026-08-09

- Architect pre-PA.2: [`prompts/architect/parent-requirement-to-project-reqs.md`](./prompts/architect/parent-requirement-to-project-reqs.md) — parent product REQ → per-project child requirements + link matrix; materialize по команде
- Sync: prompts/INDEX, MANIFEST, curriculum/06, workflow §PA Pre-PA note

## 1.4.18 — 2026-08-09

- Каталог [`prompts/`](./prompts/) + [`prompts/INDEX.md`](./prompts/INDEX.md) — useful prompts по функции (architect / operator-wave / housekeeping)
- Architect pre-PA: [`prompts/architect/cross-project-system-orientation.md`](./prompts/architect/cross-project-system-orientation.md) — карта gateway/identity/spa/GPT UI + cross-project docs → story candidates
- Propagation: MANIFEST, curriculum/06, workflow §PA note

## 1.4.17 — 2026-08-07

- P5 **auto-decide** disposition/follow_up (без AskQuestion): quality-first / complex→`new_story` draft / docs only вне analysis — [`core/workflow.md`](./core/workflow.md)
- P7: drop follow-up interview; `P5_DISPOSITION_INCOMPLETE` при неполном map; verify `new_story` path
- [`tools/workflow-console.html`](./tools/workflow-console.html) v1.2.16 — sync P5/P7
- Sync: curriculum/03, spa/landing operator contracts

## 1.4.16 — 2026-08-03

- Profile **`landing`** (Astro + TypeScript + Tailwind): [`specs/profiles.yaml`](./specs/profiles.yaml), [`contracts/landing-operator-contract.md`](./contracts/landing-operator-contract.md), [`.cursor/plans/Landing_builder.plan.md`](../../../.cursor/plans/Landing_builder.plan.md)
- Tasks SSOT bootstrap: `landing/docs/tasks/` bullrun-launch-index + pipeline + pkg-000000 marker; living map `bullrun-landing-index.md` preserved
- [`tools/workflow-console.html`](./tools/workflow-console.html) v1.2.15 — `BUILDER_PROJECTS` + `PROJECT_PROFILES.landing`
- Propagation: workflow, session-starter, queue-manual §5d, MANIFEST, builder-session, operator-habits; dashboard registry + `landing-mvp-dashboard.md`

## 1.4.15 — 2026-08-03

- P5 **WAIVED follow_up** + условный AskQuestion (новый скоуп) — [`core/workflow.md`](./core/workflow.md)
- P7 **WAIVED follow-up interview** на `WAVE_STALLED_NO_DELTA`; handoff `new_story→PA.3`
- [`tools/workflow-console.html`](./tools/workflow-console.html) v1.2.14 — sync P5/P7
- Sync: curriculum/03, spa-operator-contract §5

## 1.4.14 — 2026-08-03

- P5 gap **disposition** (`CLOSED` | `TASKED` | `WAIVED reason=…`); запрет silent ignore working-doc — [`core/workflow.md`](./core/workflow.md)
- P7 **wave complete** (0 OPEN / incomplete TASKED); WAIVED без обязательных правок; stop-rule `WAVE_STALLED_NO_DELTA`; Story Done ≠ empty OPEN gap-list
- [`tools/workflow-console.html`](./tools/workflow-console.html) v1.2.13 — sync P5/P7; `$priorReaudit`
- Sync: curriculum/03, spa-operator-contract §5

## 1.4.13 — 2026-07-26

- P4 **spa UX** (code + screenshots vs artboard): dual audit, match matrix, `icon-asset: placeholder-ok` — [`core/workflow.md`](./core/workflow.md)
- [`tools/workflow-console.html`](./tools/workflow-console.html) v1.2.12 — блок **P4 (spa UX)**
- Sync: spa-operator-contract §5

## 1.4.12 — 2026-07-25

- P1.3 UX decision tree + appendix **UX ready mockups** (артборд уже в story → `@mockup:` в tasks, без `STORY-UX-MOCKUP-BRIEF`) — [`core/workflow.md`](./core/workflow.md)
- [`tools/workflow-console.html`](./tools/workflow-console.html) v1.2.9 — блок **P1.3 (spa UX ready)**
- Sync: spa-operator-contract §6, spa-ui-visual-pipeline Path A

## 1.4.11 — 2026-07-24

- Per-scope backlog dashboard канон: [`workflow/backlog-dashboard-template.md`](./workflow/backlog-dashboard-template.md), [`workflow/backlog-dashboard-maintenance.md`](./workflow/backlog-dashboard-maintenance.md)
- Focus prompt `$scope`: [`workflow/build-scope-dashboard-prompt.md`](./workflow/build-scope-dashboard-prompt.md) · Cursor `/build-scope-dashboard`
- Aggregate Layer-2 automation: [`analysis/backlog-dashboard-status-automation.md`](./analysis/backlog-dashboard-status-automation.md) · [`tools/backlog-dashboard.html`](./tools/backlog-dashboard.html)
- workflow variables `$scope` / `$scopeId` / `$dashboardFile`; gateway/gpt operator contracts §sync → `*-mvp-dashboard.md`

## 1.4.10 — 2026-07-02

- [`workflow-console.html`](./tools/workflow-console.html) v1.2.6 — профиль **`capybara`** в `BUILDER_PROJECTS` / `PROJECT_PROFILES`
- [`guides/add-builder-profile.md`](./guides/add-builder-profile.md) — шаг workflow-console propagation; правило `profile_key` = имя директории
- [add_builder_profile.plan.md](../../../.cursor/plans/add_builder_profile.plan.md) — полная параметризация `{profile_key}` + §workflow-console

## 1.4.9 — 2026-07-02

- Профиль **`capybara`** (Vue 3 + Node.js UI+API monolith + CLI) в [`profiles.yaml`](./specs/profiles.yaml)
- Split от `scripts`: tasks SSOT → `capybara/docs/tasks/`; scripts сужен до `EPIC-SCR-02-tooling`
- [`guides/add-builder-profile.md`](./guides/add-builder-profile.md) — SSOT bootstrap + Gateway structural clone + operative prompt
- [`capybara-operator-contract.md`](./contracts/capybara-operator-contract.md), [`capybara-story-execution-pipeline.md`](../../../capybara/docs/tasks/capybara-story-execution-pipeline.md)
- [Capybara_builder.plan.md](../../../.cursor/plans/Capybara_builder.plan.md); propagation workflow, session-starter, queue-manual §5c, builder-session, operator-habits
- Reusable plan: [add_builder_profile.plan.md](../../../.cursor/plans/add_builder_profile.plan.md)

## 1.4.8 — 2026-06-04

- [`guides/fixed-builder-plan-execution.md`](./guides/fixed-builder-plan-execution.md) — fixed `*_builder.plan.md`: @attach + workflow P3/P6; запрет Build / Execute plan (Cursor local registry)
- Propagation: `builder-plan-template.md` §Build, `workflow.md` §анти-ошибки, `session-starter.md`, `builder-operator-habits.mdc`, `builder-session/SKILL.md`, `cursor-setup.md`, `curriculum/01-first-session.md`, все `contracts/*-operator-contract.md` §1

## 1.4.7 — 2026-06-20

- Профиль **`scripts`** (Node.js / Hardhat / Web3) в [`profiles.yaml`](./specs/profiles.yaml)
- Bootstrap: `scripts/docs/tasks/` (active pkg, bullrun, backlog INDEX first)
- [`scripts-operator-contract.md`](./contracts/scripts-operator-contract.md), [`scripts-story-execution-pipeline.md`](../../../scripts/docs/tasks/scripts-story-execution-pipeline.md)
- [Scripts_builder.plan.md](../../../.cursor/plans/Scripts_builder.plan.md); propagation workflow, session-starter, queue-manual, builder-session, operator-habits

## 1.4.6 — 2026-06-20

- [`guides/builder-artifact-dates.md`](./guides/builder-artifact-dates.md) — SSOT дат артефактов (pkg, gate, run-summary, bullrun)
- [`builder_resolve_queue.py`](./cli/builder_resolve_queue.py) — `--print-utc-now`, `--verify --check-dates`, `--strict-dates`; [`date-gate-grandfather.txt`](./specs/date-gate-grandfather.txt)
- workflow §P1/P3/P5 date appendix; templates story-acceptance-gate + pkg-scaffold-snippet; sync gateway-operator-contract, builder-session, operator-habits

## 1.4.5 — 2026-06-17

- [`templates/story-ux-mockup-brief-template.md`](./templates/story-ux-mockup-brief-template.md) — UX-brief в папке materialized story
- [`core/workflow.md`](./core/workflow.md) §P1.3 п.8 + §P1.UX; sync spa-ui-visual-pipeline, spa-operator-contract, spa-story-execution-pipeline

## 1.4.4 — 2026-06-17

- Новый SSOT: [`guides/spa-ui-visual-pipeline.md`](./guides/spa-ui-visual-pipeline.md) — extract UI Visual Pipeline из Spa_builder.plan
- [Spa_builder.plan.md](../../../.cursor/plans/Spa_builder.plan.md) — каркас связки; `ui_visual_pipeline_doc` в profiles.yaml

## 1.4.3 — 2026-06-17

- Post SEARCH-02 UI pipeline patch: [`workflow.md`](./core/workflow.md) §P3 spa UI appendix — шаг 0b pre-flight Puppeteer, story-anchor model, MCP UI-0, hard STOP rules
- [`builder_resolve_queue.py`](./cli/builder_resolve_queue.py) — auto-inject UI appendix в spa build window (`--ui-appendix auto|force|off`); anchor/mockup/`puppeteer_gate` из task README
- Sync [Spa_builder.plan.md](../../../.cursor/plans/Spa_builder.plan.md), [spa-story-execution-pipeline.md](../../../spa-app/docs/tasks/spa-story-execution-pipeline.md) §P3 attach checklist, [queue-manual.md](./cli/queue-manual.md) §spa
- Источник: [methodology-spa-ui-pipeline-gaps-search-02-2026-06-17.md](../../../spa-app/docs/analysis/methodology-spa-ui-pipeline-gaps-search-02-2026-06-17.md)

## 1.4.2 — 2026-06-17

- [`core/workflow.md`](./core/workflow.md) §P3 — **spa UI appendix**: полный клон базового P3 + блок UI Visual Pipeline (`ui_gate`, `@mockup:`, UI-0..UI-3, human gate, puppeteer verify)
- Переменная `$uiPipelineDoc` в spa-таблице workflow; sync [Spa_builder.plan.md](../../../.cursor/plans/Spa_builder.plan.md) §P3 и [spa-story-execution-pipeline.md](../../../spa-app/docs/tasks/spa-story-execution-pipeline.md)

## 1.4.1 — 2026-06-16

- Hybrid **execution skill**: `execution_skill_*` + `stack_label` в [`profiles.yaml`](./specs/profiles.yaml); резолв в [builder-session/SKILL.md](../../../../.cursor/skills/builder-session/SKILL.md) §Execution skill resolution
- Универсальные промпты [`core/workflow.md`](./core/workflow.md) §P1–P8: `$executionSkill*`, `$p13Appendix`; убран захардкоженный `python-pro` из P1.3
- §6 P1.3 appendix: [spa-operator-contract.md](./contracts/spa-operator-contract.md), [identity-operator-contract.md](./contracts/identity-operator-contract.md)
- session-starter Phase 0, curriculum/03, workflow-legacy — builder-session vs execution skill

## 1.4.0 — 2026-06-04

- Runtime SSOT [`.cursor/plans/Spa_builder.plan.md`](../../../.cursor/plans/Spa_builder.plan.md) для `builder_project: spa` (P3/P6, unified INPUT SOURCE, bootstrap pending)
- [spa-operator-contract.md](./contracts/spa-operator-contract.md) — primary `backlog_story`, paths `spa-app`
- [spa-story-execution-pipeline.md](../../../spa-app/docs/tasks/spa-story-execution-pipeline.md) + `spa-active-packages/` skeleton
- Профиль `spa` `enabled: true` в [`profiles.yaml`](./specs/profiles.yaml); обновлены SKILL, workflow §profiles, session-starter, queue-manual §5, README, curriculum 06, bullrun-launch-index
- Legacy [`DASHBOARD (SPA)_builder.plan.md`](../../../.cursor/plans/DASHBOARD%20(SPA)_builder.plan.md) — redirect в Spa_builder.plan.md

## 1.3.0 — 2026-06-07

- Фаза **PA — Intake Analysis** в [`core/workflow.md`](./core/workflow.md): PA.1/PA.2/PA.3, переменные `$intakeArtifact` / `$etalonDir`, базовый маршрут Phase 0 → PA → P1 → …
- Полные промпты PA в [`core/workflow-legacy.md`](./core/workflow-legacy.md) (пример REQ-42 shaping)
- Curriculum 06: Architect Studio = чат для PA; обновлены 00-guide, 03-workflow, learning-path, session-starter, builder-session SKILL

## 1.2.0 — 2026-06-06

- Новый модуль: `curriculum/06-architect-studio-and-p1-intakes.md` — Architect Studio (per-project диалог), gap analysis, три intake (P1.1 / P1.2 / P1.3), decision tree, handoff checklist
- Обновлены `learning-path.md` (модуль 6), `00-guide-for-humans.md` §8, cross-link в `03-workflow-phases-explained.md` §P1
- README, MANIFEST

## 1.1.0 — 2026-06-06

- Human learning layer: `curriculum/00-guide-for-humans.md` (wrapping, ценность, роль архитектора)
- Расширены модули 01–02 (шаги с «что происходит / зачем архитектору»)
- Новые модули: `03-workflow-phases-explained.md`, `04-cli-and-contracts-explained.md`, `05-connect-your-project.md`
- Обновлены `learning-path.md`, README, MANIFEST

## 1.0.0 — 2026-06-06

- Переименование `builder-queue` → `Zeya888-builder-queue`
- Реструктуризация: `core/`, `cli/`, `specs/`, `contracts/`, `examples/`, `curriculum/`, `integration/`
- Reference plans перенесены в `examples/reference-plans/` (teaching only)
- Runtime SSOT builder plans: `.cursor/plans/*_builder.plan.md`
- Добавлены: MANIFEST, curriculum skeleton, gateway operator contract, profiles-fields, cursor-setup
