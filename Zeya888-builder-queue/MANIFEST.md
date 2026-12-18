# MANIFEST — Zeya888 Builder Queue

## Что это

**Zeya888 Builder Queue** — методология вайб-кодинга с жёстким контрактом между оператором и AI-агентом:

- **Requirement / Epic / Story** → декомпозиция в task tree
- **Immutable package** (`pkg-*.yaml`) — машиночитаемая очередь
- **Build window** — производный срез для одной сессии Cursor
- **Phases P0–P8** — onboarding, plan, execute, audit, gap scaffold, commits

## Три слоя SSOT

```mermaid
flowchart TB
  subgraph method [Method layer]
    wf[core/workflow.md]
    contracts[contracts/*]
    tmpl[templates/builder-plan-template.md]
  end
  subgraph tool [Tool layer]
    cli[cli/builder_resolve_queue.py]
    prof[specs/profiles.yaml]
    pkgSpec[specs/input-package-spec.md]
  end
  subgraph runtime [Project runtime]
    plans[.cursor/plans/*_builder.plan.md]
    pkgs[project *-active-packages]
    windows[run-reports/*-build-windows]
  end
  wf --> cli
  prof --> cli
  plans --> runtime
  pkgs --> cli
  cli --> windows
```

| Слой | Где править | Когда |
|------|-------------|-------|
| **Method** | `core/`, `contracts/`, `templates/`, `prompts/` | Изменение процесса, промптов, правил |
| **Tool** | `cli/`, `specs/profiles.yaml` | Новый проект, пути, CLI |
| **Runtime** | `.cursor/plans/`, `pkg-*.yaml` в проекте | Операционная работа, текущий pkg |

## Карта файлов

| Файл | Роль |
|------|------|
| [`WORKLOG.md`](./WORKLOG.md) | Append-only method change log (one row per change) |
| [`VERSION`](./VERSION) · [`CHANGELOG.md`](./CHANGELOG.md) | Method version |
| [`core/session-starter.md`](./core/session-starter.md) | Phase 0 onboarding, OPERATOR CONFIG |
| [`core/workflow.md`](./core/workflow.md) | Короткие промпты **PA**, P1–P8 |
| [`core/workflow-legacy.md`](./core/workflow-legacy.md) | Полные self-contained промпты |
| [`prompts/INDEX.md`](./prompts/INDEX.md) | Индекс useful prompts (architect / operator / migration / **training** / housekeeping) |
| [`prompts/training/INDEX.md`](./prompts/training/INDEX.md) | Training dialogues 01–04A/B + optional 05A Markstack (teaching; not operative) |
| [`prompts/training/05a-markstack-story-intake.md`](./prompts/training/05a-markstack-story-intake.md) | Teaching: Markstack L1→L1.5→L2 residual → stories |
| [`curriculum/human-entry-manual.md`](./curriculum/human-entry-manual.md) | Human first entry: routes, chats, prompts |
| [`guides/consultation-positioning.md`](./guides/consultation-positioning.md) | Self-serve vs guided adoption; fintech ceiling |
| [`curriculum/00-guide-for-humans.md`](./curriculum/00-guide-for-humans.md) | Meaning wrapper for humans (legacy RU body may remain) |
| [`prompts/architect/cross-project-system-orientation.md`](./prompts/architect/cross-project-system-orientation.md) | Pre-PA: карта 4 проектов + cross-project docs → story candidates |
| [`prompts/architect/cross-project-requirements-backlog-bootstrap.md`](./prompts/architect/cross-project-requirements-backlog-bootstrap.md) | Pre-PA session lock: parent REQs из `docs/requirements backlog/` across gateway/identity/spa/gpt |
| [`prompts/architect/parent-requirement-to-project-reqs.md`](./prompts/architect/parent-requirement-to-project-reqs.md) | Pre-PA.2: parent product REQ → per-project child REQs + связи |
| [`prompts/architect/cross-project-req-scatter.md`](./prompts/architect/cross-project-req-scatter.md) | Pre-PA.2 write-after-impact: parent → `{project}/docs/requirements/` children (gateway/identity/spa/gpt) |
| [`prompts/architect/cross-project-req-consistency-audit.md`](./prompts/architect/cross-project-req-consistency-audit.md) | Findings-only: parent+child REQ consistency + target-state audit → `docs/analysis/` |
| [`prompts/architect/target-tech-architecture.md`](./prompts/architect/target-tech-architecture.md) | REQ and/or stories → target tech architecture of focus (+ interview); packaging is a theme pack |
| [`prompts/architect/decision-point-human-language.md`](./prompts/architect/decision-point-human-language.md) | Companion: ОЯЗ Decision-point + ethics/architecture fit + advisory recommend |
| [`prompts/architect/req-to-backlog-stories.md`](./prompts/architect/req-to-backlog-stories.md) | Post-REQ: non-UI → backlog STORY package (plan → materialize) |
| [`prompts/architect/req-to-ui-admin-layers.md`](./prompts/architect/req-to-ui-admin-layers.md) | Post-REQ: UI → ADMIN layers (A: 01…06; B: UX-ready 03…06) (plan → materialize) |
| [`prompts/architect/ux-package-bootstrap-universal.md`](./prompts/architect/ux-package-bootstrap-universal.md) | UX dialog: `UX-PROMPTS.md` → ZIP артборд+companion `.md` (post ADMIN-01 / pre ADMIN-02) |
| [`prompts/architect/req-to-frontend-mixed-package.md`](./prompts/architect/req-to-frontend-mixed-package.md) | Post-REQ: FE mixed → classify ui_first/tech_first; ADMIN projected + STORY (plan → materialize) |
| [`prompts/architect/markstack-intake.md`](./prompts/architect/markstack-intake.md) | Residual → Markstack L1→L1.5→L2 story intake (pre-Apply) |
| [`prompts/architect/inbound-development-kit-to-project-docs.md`](./prompts/architect/inbound-development-kit-to-project-docs.md) | Inbound Development Kit → `{focus}/docs` (full AC + AGENTS contract); Semantic Fidelity; VAL before STORY |
| [`prompts/validator/inbound-kit-transfer-validation.md`](./prompts/validator/inbound-kit-transfer-validation.md) | VAL: kit ZIP vs project docs — Semantic Fidelity Gate; etalon doge-pay@6d005a9 |
| [`prompts/operator/operator-root-start.md`](./prompts/operator/operator-root-start.md) | Root OP bootstrap: project only → session bind |
| [`prompts/operator/operator-root-wave.md`](./prompts/operator/operator-root-wave.md) | Root OP: stories → wave plan + handoff packets (BLD/VAL) |
| [`prompts/operator/operator-root-subagent-run.md`](./prompts/operator/operator-root-subagent-run.md) | Root OP Phase B: profile + queueSpec → OP-*.plan.md + two subagents overnight |
| [`prompts/operator/lightweight-followup-triage.md`](./prompts/operator/lightweight-followup-triage.md) | VAL complexity gate for lightweight follow-up |
| [`prompts/operator/lightweight-followup-author.md`](./prompts/operator/lightweight-followup-author.md) | Dual plans + LAUNCH after triage PASS |
| [`prompts/migration/migration-zeya888-brand-landing-infra-transfer.md`](./prompts/migration/migration-zeya888-brand-landing-infra-transfer.md) | `zeya888-brand`: landing infra → `zeya888` (1A, no NC) |
| [`prompts/migration/migration-profile-from-checked-out-dir.md`](./prompts/migration/migration-profile-from-checked-out-dir.md) | Checked-out dir or `$git_repo` → clone → inspect → intake → materialize |
| [`prompts/migration/migration-workspace-chat-export.md`](./prompts/migration/migration-workspace-chat-export.md) | Export workspace Agent chats → markdown handoff packs (`tools/export-workspace-chats.py`) |
| [`prompts/migration/migration-dialog-context-bridge.md`](./prompts/migration/migration-dialog-context-bridge.md) | Dialog → clean-agent handoff; outputs [`analysis/dialog-bridges/`](./analysis/dialog-bridges/) `{dialogName}-bridge.md` |
| [`prompts/migration/migration-dialog-restore-extract.md`](./prompts/migration/migration-dialog-restore-extract.md) | O/V dialog → restore-HTML extract; outputs [`analysis/dialog-restore-extracts/`](./analysis/dialog-restore-extracts/) `{sidebar-slug}-extract.md` |
| [`prompts/migration/migration-dialog-restore-extract-root-cross.md`](./prompts/migration/migration-dialog-restore-extract-root-cross.md) | Root/Cross/system-root → restore extract (orientation + overlay + tip-honesty); same out dir |
| [`prompts/migration/migration-dialog-restore-extract-fixup.md`](./prompts/migration/migration-dialog-restore-extract-fixup.md) | Existing restore extract → tip honesty fixup (Meta vs claims + thin OPEN patch) |
| [`analysis/dialog-restore-extracts/`](./analysis/dialog-restore-extracts/) | Restore docking packs (V + Root/Cross + Method `zeya888`); HTML stage-2 `@extract` |
| [`guides/operator-root-orchestrator.md`](./guides/operator-root-orchestrator.md) | Процесс root→субагенты + roadmap MVP/Task/SDK |
| [`guides/orchestrator-builder-reference.md`](./guides/orchestrator-builder-reference.md) | Proven overnight two-subagent SSOT (universal) |
| [`guides/operator-how-to-run-queue.md`](./guides/operator-how-to-run-queue.md) | Human how-to: запуск очереди стори/багов в OP |
| [`examples/reference-plans/Orchestrator_Builder_Reference.plan.md`](./examples/reference-plans/Orchestrator_Builder_Reference.plan.md) | Teaching snapshot: OP overnight two-subagent эталон |
| [`cli/queue-manual.md`](./cli/queue-manual.md) | Справочник CLI |
| [`specs/input-package-spec.md`](./specs/input-package-spec.md) | Контракт YAML пакета |
| [`specs/profiles.yaml`](./specs/profiles.yaml) | Реестр проектов |
| [`specs/profile-intakes/`](./specs/profile-intakes/) | Pending intake YAML (alias + path) → bootstrap нового профиля |
| [`examples/reference-plans/`](./examples/reference-plans/) | Teaching snapshots — не runtime SSOT (`*_builder` + Orchestrator_Builder_Reference) |
| [`guides/spa-ui-visual-pipeline.md`](./guides/spa-ui-visual-pipeline.md) | Spa UI Visual Pipeline — полный SSOT UI-0..UI-3 (visual/mixed tasks) |
| [`guides/builder-artifact-dates.md`](./guides/builder-artifact-dates.md) | Дисциплина дат pkg / gate / run-summary; `--print-utc-now`, `--check-dates` |
| [`guides/fixed-builder-plan-execution.md`](./guides/fixed-builder-plan-execution.md) | Fixed `*_builder.plan.md`: @attach, не Build; отвязка от чужого чата Cursor |
| [`guides/lightweight-followup.md`](./guides/lightweight-followup.md) | Low-complexity follow-up after Done stories: triage + dual plans + VAL↔BLD |
| [`guides/markstack.md`](./guides/markstack.md) | Markstack: L1→L1.5→L2 story intake from live residual / screens (pre-Apply) |
| [`guides/high-invent-risk-story-intake.md`](./guides/high-invent-risk-story-intake.md) | High invent-risk: proposal-on-disk + OP approve + coverage matrix (pre-materialize) |
| [`templates/story-acceptance-gate-template.md`](./templates/story-acceptance-gate-template.md) | Шаблон story gate с Date discipline |
| [`curriculum/06-architect-studio-and-p1-intakes.md`](./curriculum/06-architect-studio-and-p1-intakes.md) | Studio = PA chat; gap; три P1 intakes |
| [`curriculum/learning-path.md`](./curriculum/learning-path.md) | Routes A/B + modules 0–6 (Human + Operative) |
| [`contracts/scripts-operator-contract.md`](./contracts/scripts-operator-contract.md) | Operator contract для `builder_project: scripts` (tooling) |
| [`contracts/capybara-operator-contract.md`](./contracts/capybara-operator-contract.md) | Operator contract для `builder_project: capybara` (Vue+Node + CLI) |
| [`contracts/landing-operator-contract.md`](./contracts/landing-operator-contract.md) | Operator contract для `builder_project: landing` (Astro+TS+Tailwind) |
| [`contracts/zeya888-operator-contract.md`](./contracts/zeya888-operator-contract.md) | Operator contract для `builder_project: zeya888` (WordPress/PHP, focus `zeya888.me`) |
| [`contracts/arweave-operator-contract.md`](./contracts/arweave-operator-contract.md) | Operator contract для `builder_project: arweave` (Node.js Arweave sidecar) |
| [`contracts/dogestonia-operator-contract.md`](./contracts/dogestonia-operator-contract.md) | Operator contract для `builder_project: dogestonia` (React Native/Expo app) |
| [`contracts/aibridge-operator-contract.md`](./contracts/aibridge-operator-contract.md) | Operator contract для `builder_project: aibridge` (Python Responses bridge) |
| [`contracts/zeya888-brand-operator-contract.md`](./contracts/zeya888-brand-operator-contract.md) | Operator contract для `builder_project: zeya888-brand` (focus `zeya888/`, не `zeya888.me`) |
| [`contracts/threads-operator-contract.md`](./contracts/threads-operator-contract.md) | Operator contract для `builder_project: threads` (focus `doge-threads/`) |
| [`contracts/floou-operator-contract.md`](./contracts/floou-operator-contract.md) | Operator contract для `builder_project: floou` (focus `Floou/`) |
| [`contracts/alvasar-backend-operator-contract.md`](./contracts/alvasar-backend-operator-contract.md) | Operator contract для `builder_project: alvasar-backend` (nested `clients/Alvasar/backend/`) |
| [`contracts/alvasar-ui-operator-contract.md`](./contracts/alvasar-ui-operator-contract.md) | Operator contract для `builder_project: alvasar-ui` (nested `clients/Alvasar/ui/`) |
| [`contracts/alvasar-gpt-operator-contract.md`](./contracts/alvasar-gpt-operator-contract.md) | Operator contract для `builder_project: alvasar-gpt` (nested `clients/Alvasar/gpt/`; skill as GPT UI) |
| [`contracts/telegram-operator-contract.md`](./contracts/telegram-operator-contract.md) | Operator contract для `builder_project: telegram` (focus `doge-telegram/`; channel → ai-bridge) |
| [`contracts/amanita-bot-operator-contract.md`](./contracts/amanita-bot-operator-contract.md) | Operator contract для `builder_project: amanita-bot` (nested peer `amanita/bot/`; not clients.yaml) |
| [`contracts/amanita-contracts-operator-contract.md`](./contracts/amanita-contracts-operator-contract.md) | Operator contract для `builder_project: amanita-contracts` (nested peer `amanita/contracts/`; not clients.yaml) |
| [`contracts/amanita-scripts-operator-contract.md`](./contracts/amanita-scripts-operator-contract.md) | Operator contract для `builder_project: amanita-scripts` (nested peer `amanita/scripts/`; not clients.yaml) |
| [`contracts/amanita-arweave-operator-contract.md`](./contracts/amanita-arweave-operator-contract.md) | Operator contract для `builder_project: amanita-arweave` (nested peer `amanita/arweave-uploader/`; not clients.yaml) |
| [`contracts/connector-operator-contract.md`](./contracts/connector-operator-contract.md) | Operator contract для `builder_project: connector` (focus `doge-connector/`; Vite+TS MetaMask/Arweave) |
| [`contracts/amanita-system-operator-contract.md`](./contracts/amanita-system-operator-contract.md) | Operator contract для `builder_project: amanita-system` (WP/Woo LLM kit `clients/`; ≠ blockchain amanita-*; Alvasar OOS) |
| [`contracts/doge-pay-operator-contract.md`](./contracts/doge-pay-operator-contract.md) | Operator contract для `builder_project: doge-pay` (WordPress plugin PHP; focus `doge-pay/`) |
| [`guides/client-tenancy.md`](./guides/client-tenancy.md) | Nested client tenancy under `clients/<Client>/` + portable plans |
| [`specs/clients.yaml`](./specs/clients.yaml) | Client → profiles registry (pilot: alvasar) |
| [`prompts/architect/client-product-root-orientation.md`](./prompts/architect/client-product-root-orientation.md) | Read-only client root orientation (`$clientId`); not DOGE classic-four |
| [`guides/add-builder-profile.md`](./guides/add-builder-profile.md) | SSOT bootstrap нового профиля + Gateway clone |
| [`guides/from-cross-project-req-to-story-packages.md`](./guides/from-cross-project-req-to-story-packages.md) | EN: parent REQ → child REQ → tech arch → STORY/ADMIN (architect sequence) |
| [`integration/cursor-setup.md`](./integration/cursor-setup.md) | Cursor wiring: method pack ↔ skill ↔ rule ↔ builder plan |
| [`integration/cursor-skills/`](./integration/cursor-skills/) | Portable Cursor skills SSOT (`builder-session`, **Zeya888** method-ops, **Zeya888 Method Expert**, **orchestrator**, **validator**); dual-sync — [`README`](./integration/cursor-skills/README.md) |
| [`tools/dialog-restore-console.html`](./tools/dialog-restore-console.html) | Surfaces: **Инициализация** (restore/fresh) / **Рабочие промпты**; Method Zeya888 = skill + extract |
| [`tools/dialog-restore-console.md`](./tools/dialog-restore-console.md) | Operator manual: surfaces + modes + catalog rebuild + new-profile O/V checklist |
| [`tools/build-dialog-restore-work-catalog.py`](./tools/build-dialog-restore-work-catalog.py) | Generate [`dialog-restore-work-catalog.js`](./tools/dialog-restore-work-catalog.js) from `prompts/` + prompts-manual |
| [`analysis/analysis-triage-2026-11-18.md`](./analysis/analysis-triage-2026-11-18.md) | Analysis KEEP/DELETE triage (Mode A — no rm until ok) |

## Исторические пути

Артеfactы до миграции (build-windows, story gates, run-summaries) могут ссылаться на `docs/methodology/builder-queue/`. Это **исторический контекст**; операционные команды — только `Zeya888-builder-queue/cli/`.

## Propagation checklist

При изменении методологии обновить:

1. `core/workflow.md` (если меняются PA/P* промпты)
2. `prompts/` + `prompts/INDEX.md` (если меняется useful prompt вне PA/P*)
3. `.cursor/skills/builder-session/SKILL.md` **и** [`integration/cursor-skills/builder-session/SKILL.md`](./integration/cursor-skills/builder-session/SKILL.md) (dual-sync; см. [`integration/cursor-skills/README.md`](./integration/cursor-skills/README.md))
4. `.cursor/rules/builder-operator-habits.mdc`
5. Соответствующий `contracts/*-operator-contract.md`
6. `CHANGELOG.md` + bump `VERSION`

**Не** править `examples/reference-plans/` для runtime — только при обновлении учебного снимка.
