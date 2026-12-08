# Task brief — Zeya888 Method Expert skill

**Mode:** analysis.mdc — постановка задачи (requirements / design brief).  
**Date:** 2026-12-08.  
**Operator ask:** нужен skill — эксперт авторского метода Zeya888; если нет — подробно зафиксировать постановку в analysis.  
**Status:** create wave **shipped** (1.4.92); docs+training wave **shipped** 2026-12-08 (VERSION **1.4.93**). Console card / extract **deferred**.  
**Brief wave deliverable:** этот файл (analysis-only).  
**Create wave deliverable:** `.cursor/skills/zeya888-method-expert/` ≡ `integration/cursor-skills/zeya888-method-expert/`.  
**Docs+training deliverable:** `prompts/training/01b-method-skills-and-expert.md` + INDEX/entry/path/cursor-setup/self-restore/portrait.

---

## 1. Verified current state (disk)

| Artifact | Path | Role today |
|----------|------|------------|
| Method-ops skill | [`.cursor/skills/zeya888/SKILL.md`](../../../../.cursor/skills/zeya888/SKILL.md) ≡ [`integration/cursor-skills/zeya888/SKILL.md`](../integration/cursor-skills/zeya888/SKILL.md) | **method-ops session**: wipe restore, profile/tenancy bootstrap, dual-sync, dialog bridges, UX method chain, analysis triage. Explicitly **not** product P0–P8. |
| Method portrait rule | [`.cursor/rules/zeya888-operator-method.mdc`](../../../../.cursor/rules/zeya888-operator-method.mdc) | Авторский метод: слои SSOT, PA/P0–P8, роли OP/BLD/VAL, naming, never/always. Attach при оркестрации; **не** Cursor skill. |
| Claims / scope | [`.cursor/rules/analysis.mdc`](../../../../.cursor/rules/analysis.mdc) | Truth-first; name≠create; ask-scoped. |
| Habits | [`.cursor/rules/builder-operator-habits.mdc`](../../../../.cursor/rules/builder-operator-habits.mdc) | Операционные привычки BQ. |
| Product queue skill | [`builder-session`](../../../../.cursor/skills/builder-session/SKILL.md) | `builder_project` → Phase 0 + P1–P8. |
| OP / VAL | [`orchestrator`](../../../../.cursor/skills/orchestrator/SKILL.md) · [`validator`](../../../../.cursor/skills/validator/SKILL.md) | Product overnight roles. |
| Human curriculum | [`curriculum/`](../curriculum/) · [`prompts/training/`](../prompts/training/) | Обучение людей / teaching dialogues — **не** agent role-lock. |
| Method pack SSOT | [`MANIFEST.md`](../MANIFEST.md) · [`core/workflow.md`](../core/workflow.md) · [`core/session-starter.md`](../core/session-starter.md) | Определение BQ и фазы. |
| Restore card | [`tools/dialog-restore-console.html`](../tools/dialog-restore-console.html) card `id="zeya888"` | `dialogKind=method_ops` · `@` method-ops skill. |
| Dual-sync registry | [`integration/cursor-skills/README.md`](../integration/cursor-skills/README.md) | Lists `zeya888` as **method-ops** only. |

**Absent (verified):**

- No skill whose primary job is **method expertise / coaching / method-design critique** (separate from method-ops restore & profile plumbing).
- No `dialogKind=method_expert` (or equivalent) in restore-extract / migration prompts.
- No `.cursor/skills/zeya888-method-expert/` (or `zeya888-method/`) runtime or portable copy.
- No dedicated restore console card for a Method Expert dialog.

**Conclusion:** «Skill Zeya888» **Present**, but class = **method-ops**, not **method expert**. Gap is real.

---

## 2. Problem

Оператор при вопросах «как устроен метод / правильно ли мы меняем процесс / где граница Method vs Tool vs Runtime / как учить / что never» получает либо:

1. **method-ops** skill — заточен под restore/profiles/bridges, thin SSOT map; или  
2. разрозненные rule + curriculum + training — без единого agent role-lock; или  
3. уход в **builder-session** / product P3 — смешение слоёв.

Нужен отдельный role-lock: **эксперт авторского метода** — объясняет, диагностирует процессные аномалии методологии, предлагает изменения метода по диску, не исполняет product queue.

---

## 3. Goal

Создать (в **отдельной** create-волне) Cursor skill:

**Zeya888 Method Expert** — агент-консультант по методологии Zeya888 Builder Queue.

### Non-goals

| Non-goal | Why |
|----------|-----|
| Заменить method-ops `zeya888` | Ops restore/profile bootstrap остаются отдельным skill |
| Заменить `builder-session` / OP / VAL | Product queue ≠ method design |
| Заменить `analysis.mdc` | Claims rule остаётся always-attachable; expert skill **подчиняется** ему |
| Дублировать curriculum целиком в SKILL.md | Pointers only; curriculum = human SSOT |
| Создать skill / console card в этой постановке | name ≠ create |

---

## 4. Locked design decision: **split**

| Skill | dialogKind (proposed) | Job |
|-------|----------------------|-----|
| Existing `zeya888` | `method_ops` (keep) | Wipe restore, profiles, tenancy, dual-sync ops, bridges, UX method chain wiring, analysis KEEP/DELETE triage ops |
| **New** `zeya888-method-expert` (slug below) | `method_expert` | Explain / critique / design method; process anomaly diagnosis; method CHANGELOG advice; teaching pointers |

**Reject (this brief):** merge expert duties into existing `zeya888` SKILL.md — раздует triggers, смешает «почини console» и «перепроектируй never/always».

**Slug (acceptance target):** `zeya888-method-expert`  
**Display name:** `Zeya888 Method Expert`  
**Sidebar title (future chat):** `Zeya888 Method` или `Zeya888 Expert` — зафиксировать при create (kebab = card `id`).

---

## 5. Role contract (для будущей SKILL.md)

### 5.1 When to apply

- Оператор спрашивает про **устройство метода**, фазы PA/P0–P8, роли OP/BLD/VAL, Soft≠Live, never/always, слои Method/Tool/Runtime.
- Нужна **экспертиза / ревью** process-доков методологии (guides, contracts, curriculum, skills, rules) — без product execute.
- Диагностика **процессных аномалий метода** (пример: Soft Soft Soft spam в process files; dual SSOT backlog vs epic; broken INDEX links; stub creep) — с опорой на disk + `analysis.mdc`.
- Проектирование **изменения метода** (новый guide, waiver, skill split, console honesty) — план/постановка; Write method files только по явной команде.
- Обучение: указать curriculum / training prompt; не invent новый курс в чате.

### 5.2 When **not** to apply (handoff)

| Situation | Handoff |
|-----------|---------|
| Product `builder_project` P1–P8 / pkg / build window | `builder-session` + profile |
| Overnight OP fences / session YAML | `orchestrator` |
| Read-only product audit wave | `validator` |
| Wipe restore / add-profile / dual-sync file copy | existing `zeya888` method-ops |
| Language/stack code style | profile `execution_skill_*` |

### 5.3 Hard bans

- Не запускать product P3/P6 / не invent AC / Live Pass / REQ Accepted.
- Не invent profiles, empty REQ INDEX stubs, extract packs «для зелёной таблицы».
- Не удалять analysis / skills bulk без explicit ok.
- Не копировать длинные тела workflow/curriculum в ответы — **pointers + verified quotes**.
- Name ≠ create: future paths в ответах помечать Absent until create wave.
- Не править immutable `pkg-*.yaml` / не Build на `*_builder.plan.md`.

### 5.4 Rules to load

Always-respect: `analysis.mdc`.  
Portrait: `zeya888-operator-method.mdc` (attach when advising method design).  
Habits: `builder-operator-habits.mdc` when discussing operator practice.  
Не дублировать эти файлы в skill body.

---

## 6. SSOT map (pointers only — expert skill)

| Topic | Path |
|-------|------|
| What is BQ | [`MANIFEST.md`](../MANIFEST.md) |
| Phases / prompts | [`core/workflow.md`](../core/workflow.md) · [`core/session-starter.md`](../core/session-starter.md) |
| Portrait | [`zeya888-operator-method.mdc`](../../../../.cursor/rules/zeya888-operator-method.mdc) |
| Human entry | [`curriculum/human-entry-manual.md`](../curriculum/human-entry-manual.md) · [`curriculum/00-guide-for-humans.md`](../curriculum/00-guide-for-humans.md) · [`curriculum/learning-path.md`](../curriculum/learning-path.md) |
| Training dialogues | [`prompts/training/INDEX.md`](../prompts/training/INDEX.md) |
| Task / git | [`docs/methodology/task-standard.md`](../../task-standard.md) · [`docs/methodology/git-commit.md`](../../git-commit.md) |
| Profiles / add | [`specs/profiles.yaml`](../specs/profiles.yaml) · [`guides/add-builder-profile.md`](../guides/add-builder-profile.md) · [`specs/profiles-fields.md`](../specs/profiles-fields.md) |
| Queueless waiver | `profiles-fields.md` + `add-builder-profile.md` §1 |
| Console / restore | [`tools/dialog-restore-console.md`](../tools/dialog-restore-console.md) HARD LOCK |
| Method-ops sibling | [`zeya888/SKILL.md`](../../../../.cursor/skills/zeya888/SKILL.md) |
| Product sibling | [`builder-session/SKILL.md`](../../../../.cursor/skills/builder-session/SKILL.md) |
| VERSION | [`VERSION`](../VERSION) · [`CHANGELOG.md`](../CHANGELOG.md) |

---

## 7. Behaviors (acceptance behaviors)

Expert skill должен уметь (по явному ask):

1. **Explain** — ответить на «что такое X в методе» с path citations.  
2. **Locate SSOT** — указать единственный logical home; сказать, если дубль/дрейф Present.  
3. **Diagnose process anomaly** — как audit Soft spam / verify green but prose corrupt / status SSOT split; severity P0–P3 process-only.  
4. **Advise method change** — план правки Method layer (guide/skill/rule/console); не silent invent.  
5. **Teach route** — pointer на curriculum/training step; не пересказывать весь курс.  
6. **Boundary guard** — остановить уход в product execute; предложить handoff skill + `builder_project`.  
7. **Honesty** — Soft≠Live / name≠create / absent paths explicit.

---

## 8. Artifact paths (create wave 2026-12-08)

| Artifact | Target path | Status |
|----------|-------------|--------|
| Runtime skill | `.cursor/skills/zeya888-method-expert/SKILL.md` | **Present** |
| Portable skill | `docs/methodology/Zeya888-builder-queue/integration/cursor-skills/zeya888-method-expert/SKILL.md` | **Present** (dual-sync) |
| Dual-sync README row | [`integration/cursor-skills/README.md`](../integration/cursor-skills/README.md) | **Present** |
| Optional restore card | `tools/dialog-restore-console.html` | **Deferred** (not this wave) |
| Optional extract | `analysis/dialog-restore-extracts/zeya888-method-expert-*-extract.md` | **Deferred** |
| Migration prompt enum | `migration-dialog-restore-extract.md` / context-bridge | **Deferred** (needs card) |
| Method VERSION/CHANGELOG | 1.4.93 | **Present** |
| Cross-links | method-ops Related; MANIFEST; prompts/INDEX; training 01b; cursor-setup; human-entry; learning-path | **Present** |
| Training dialog 01b | `prompts/training/01b-method-skills-and-expert.md` | **Present** |

---

## 9. Suggested SKILL.md outline (create wave)

```text
---
name: Zeya888 Method Expert
description: >-
  Expert consultant for the Zeya888 Builder Queue methodology (not product
  builder_project P0–P8; not method-ops wipe/profile plumbing). Use when the
  operator asks how the method works, reviews/changes method docs, diagnoses
  process anomalies, or needs teaching pointers into curriculum/training.
---

# Zeya888 Method Expert

## Relation to siblings
## When to apply / handoff
## Hard bans
## Rules to attach
## SSOT map (pointers)
## Behaviors
## Dual-sync
## Related skills
```

Body: **short**; no paste of workflow.md. Prefer tables of pointers + bans + handoff.

---

## 10. Acceptance criteria (create wave)

- [x] Runtime + portable `SKILL.md` Present; `cmp` dual-sync OK.  
- [x] `integration/cursor-skills/README.md` lists expert skill + restore `cp`.  
- [x] Description/triggers distinguish **method_expert** vs existing **method_ops** `zeya888`.  
- [x] Hard bans include: no product P3/P6; name≠create; no invent Live Pass; handoff table Present.  
- [x] SSOT map points to MANIFEST, workflow, portrait rule, curriculum, training, analysis.mdc — no full copies.  
- [x] Method-ops skill «Related» links to expert; expert links back to method-ops + builder-session.  
- [x] VERSION/CHANGELOG note for methodology pack (**1.4.92**).  
- [x] Console card / extract: **deferred** (operator did not ask in create wave).  
- [ ] Smoke (operator): `@.cursor/skills/zeya888-method-expert/SKILL.md` → «чем ты отличаешься от method-ops zeya888?» — manual chat check.
---

## 11. Implementation order (create wave — later)

1. Draft both SKILL.md (runtime + portable) from §9.  
2. Update dual-sync README + method-ops Related.  
3. Bump VERSION/CHANGELOG.  
4. Operator smoke §10.  
5. Optional: restore card + extract (separate ask).  
6. ~~Optional: curriculum one-liner~~ → **done** as training 01b + human-entry §6b + learning-path (1.4.93).

---

## 12. Out of scope (this brief / create wave)

- Product code; capybara Soft detox; profile enablement.  
- Rewriting curriculum/training bodies.  
- Merging OP/VAL/builder-session.  
- Commits/push unless operator asks.  
- Creating any path in §8 in **this** analysis-only wave.

---

## 13. Related on-disk context

- Method-ops skill: [`.cursor/skills/zeya888/SKILL.md`](../../../../.cursor/skills/zeya888/SKILL.md)  
- Portrait: [`zeya888-operator-method.mdc`](../../../../.cursor/rules/zeya888-operator-method.mdc)  
- BQ profiles audit r2: [`bq-profiles-methodology-audit-2026-12-08-r2.md`](./bq-profiles-methodology-audit-2026-12-08-r2.md)  
- Capybara process anomalies (example expert diagnosis): [`../../../../capybara/docs/analysis/capybara-process-anomalies-audit-2026-12-08.md`](../../../../capybara/docs/analysis/capybara-process-anomalies-audit-2026-12-08.md)  

---

## 14. Triage — plan vs STORY vs REQUIREMENT (2026-12-08)

**Mode:** analysis.mdc. Сравнение с фактами метода на диске (MANIFEST слои, workflow input_mode, curriculum 05/06, прецедент skill method-ops в CHANGELOG).

### 14.1 What this work is (layer)

| Question | Fact |
|----------|------|
| Touches product `focus_folder` / `src`? | **No** — Method pack: `.cursor/skills/` + `integration/cursor-skills/` (+ optional console/CHANGELOG) |
| Needs `builder_project` + pkg + P1–P8? | **No** — no product AC, no execution skill, no build window |
| MANIFEST layer | **Method** (skills portable SSOT) — same class as existing `zeya888` method-ops skill ship |
| Precedent | CHANGELOG: skill **Zeya888** method-ops shipped as methodology bump, **not** as STORY under a product backlog |

### 14.2 Class fit

| Class | Fit? | Why |
|-------|------|-----|
| **Product REQUIREMENT** (`docs/requirements/REQ-*` under a focus) | **No** | Нет user/product FR; нет owning product focus. Method tooling ≠ product capability. Inventing REQ without product owner = wrong layer. |
| **Product STORY** (`backlog-stories/STORY-*` → P1.3 → pkg) | **No (default)** | STORY кормит product queue. Нет профиля «methodology» в `profiles.yaml`. Тащить в `scripts` tooling STORY — возможно как учёт, **не требуется** методом для ship skill (прецедент method-ops без STORY). |
| **PA / Architect Studio intake** | **Partial / already done** | Brief в `analysis/` = pre-create постановка. PA.3 product story **не** нужен. |
| **Cursor / method create plan** (plan-first → materialize) | **Yes — recommended** | Scope fixed (§4 split, §8 paths, §10 AC); thin dual-sync skill + README + VERSION; same pattern as add-profile / method skill bumps. |
| **Direct create wave** («создай по brief») | **Yes — equivalent** | Brief already = acceptance; plan file optional if operator prefers one-shot create. |

### 14.3 Verdict

| Item | Decision |
|------|----------|
| **Primary vehicle** | **Plan** (или прямой create по этому brief) на **Method layer** |
| **NOT** | Product **REQUIREMENT** |
| **NOT (default)** | Product **STORY** / epic / pkg / P3 |
| **Optional later** | Console card + extract + `method_expert` enum — отдельный thin plan/ask; всё ещё Method layer, не REQ |
| **If operator wants queue tracking** | Можно завести tooling STORY под `scripts` (WFCONSOLE-like) — **учёт**, не обязательный gate; AC всё равно = §10 этого brief |

### 14.4 Size / risk (why not inflate to REQ)

- Create surface: 2× `SKILL.md` + README row + Related links + VERSION/CHANGELOG.  
- Optional: 1 HTML card.  
- No schema/runtime product behavior.  
- Risk = role confusion with method-ops (mitigated by §4 split) — process design, not product FR.

### 14.5 Recommended next command

```text
Создай skill zeya888-method-expert по analysis/task-zeya888-method-expert-skill-2026-12-08.md
(без console card в первой волне)
```

Или: «сначала план CreatePlan / .cursor/plans/… затем запиши» — тот же class, plan-first.

---

## 15. Operator next

Create wave **done** (1.4.92). Docs+training **done** (1.4.93: training 01b + system wiring). Optional follow-ups:

- Smoke: `@.cursor/skills/zeya888-method-expert/SKILL.md` — отличие от method-ops; или прогон training 01b.  
- Bridge Expert → method-ops chat: REQ [`REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md`](./REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md) (requirements only; implement separately).  
- «добавь карточку Method Expert в dialog-restore-console» (+ extract / `method_expert` enum).
