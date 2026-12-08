# REQ — Bridge Method Expert capabilities into skill Zeya888 (method-ops)

**Mode:** analysis.mdc — requirements + **Implemented** 2026-12-08 (VERSION **1.4.94**).  
**Date:** 2026-12-08.  
**Operator ask:** сформировать задачу подключения функционала skill [`zeya888-method-expert`](../../../../.cursor/skills/zeya888-method-expert/SKILL.md) к skill [`zeya888`](../../../../.cursor/skills/zeya888/SKILL.md) в отдельный подробный requirement.  
**REQ deliverable:** этот файл.  
**Implement:** compose bridge shipped — see process [`process-zeya888-method-expert-bridge-2026-12-08.md`](./process-zeya888-method-expert-bridge-2026-12-08.md). Expert-only card / extract still **deferred**.

**Layer:** Method (method pack / Cursor skills) — **не** product `builder_project` REQ/STORY/pkg.  
**Parent / prior design:** [`task-zeya888-method-expert-skill-2026-12-08.md`](./task-zeya888-method-expert-skill-2026-12-08.md) (split expert ≠ ops; create+docs shipped 1.4.92 / 1.4.93).

---

## 1. Verified current state (disk)

| Artifact | Path | Fact |
|----------|------|------|
| Method-ops skill | [`.cursor/skills/zeya888/SKILL.md`](../../../../.cursor/skills/zeya888/SKILL.md) ≡ portable | Job = wipe restore, profiles, dual-sync, bridges, UX method chain, analysis triage. **Related** → Method Expert (link only). |
| Method Expert skill | [`.cursor/skills/zeya888-method-expert/SKILL.md`](../../../../.cursor/skills/zeya888-method-expert/SKILL.md) ≡ portable | Job = explain / critique / process anomalies / teach route. Handoff to method-ops for wipe/profile ops. |
| Dual-sync registry | [`integration/cursor-skills/README.md`](../integration/cursor-skills/README.md) | Both skills listed separately. |
| Restore card **Zeya888** | [`tools/dialog-restore-console.html`](../tools/dialog-restore-console.html) `id="zeya888"` | Paste attaches **only** `@.cursor/skills/zeya888/SKILL.md`. `dialogKind=method_ops`. **No** `@` Method Expert. |
| Method Expert restore card | — | **Absent** (deferred in parent brief). |
| Training | [`prompts/training/01b-method-skills-and-expert.md`](../prompts/training/01b-method-skills-and-expert.md) | Teaches **separate** chats / skill map; does not wire expert into method-ops paste. |
| prompts/INDEX | [`prompts/INDEX.md`](../prompts/INDEX.md) | Documents ops vs expert split. |
| VERSION | [`VERSION`](../VERSION) | **1.4.93** (verified at REQ authoring). |

**Gap (operator-visible):** в чате **Zeya888** (method root) агент по умолчанию получает только method-ops role-lock. Функционал Method Expert (explain / diagnose / teach) **не подключён** к этому skill и к restore paste-packet — только Related-ссылка и отдельный skill/чат.

---

## 2. Problem

Оператор работает в одном method-root диалоге **Zeya888**, но:

1. Skill `zeya888` **не обязан** применять behaviors Method Expert при вопросах про устройство метода / process anomalies.  
2. Restore console card **Zeya888** не `@` Method Expert — после wipe экспертный контракт не поднимается вместе с method-ops.  
3. Обучение (01b) учит **раздельным** skill; без явного bridge оператор вынужден вручную открывать второй чат или `@` второй skill — это не «подключение функционала к Zeya888».

Нужна **зафиксированная requirement** на интеграцию: функционал Method Expert доступен **из / через** skill Zeya888 (method-ops dialog), без потери границ product queue.

---

## 3. Goal

Сделать так, чтобы **skill Zeya888 (method-ops)** и его операционный контур (чат **Zeya888**, restore card) **подключали** возможности Method Expert:

- explain / locate SSOT / diagnose process anomaly / advise method change / teach route / boundary guard / honesty — как в Method Expert § Behaviors;
- при сохранении method-ops обязанностей (restore, profiles, dual-sync, bridges);
- без превращения Zeya888 в product `builder-session`.

### Success (operator)

В чате sidebar **Zeya888** после стандартного restore/bootstrap оператор может задать method-expert вопрос («что такое Soft≠Live?», «где SSOT для queueless?») и получить ответ **по контракту Method Expert** (path cites, bans, handoff), не открывая отдельный чат **обязательно**.

---

## 4. Non-goals

| Non-goal | Why |
|----------|-----|
| Product P1–P8 / pkg / Live Pass из Zeya888 | Product остаётся у `builder-session` |
| Удалить skill `zeya888-method-expert` как файл | Portable SSOT и training 01b на него опираются; удаление = отдельное решение |
| Полный paste `workflow.md` / curriculum в skill body | Pointers only (оба skill уже так устроены) |
| Реализация в этой волне | REQ-only; name ≠ create |
| Обязательный merge двух `SKILL.md` в один файл | См. §5 — merge **не** default; только если отдельное решение оператора |

---

## 5. Locked design decision (default for future implement wave)

**Default = Compose bridge (не merge тел):**

| Element | Requirement |
|---------|-------------|
| Keep two dual-sync skills | `zeya888` + `zeya888-method-expert` остаются отдельными файлами |
| Method-ops skill gains **Expert bridge** section | Явный контракт: при method-expert intents — **обязан** следовать behaviors/bans Method Expert (Read/`@` sibling skill или эквивалентный inlined pointer set **без** дублирования длинных тел) |
| Restore card **Zeya888** | Paste-packet **должен** включать `@.cursor/skills/zeya888-method-expert/SKILL.md` **в дополнение** к method-ops (порядок: analysis → zeya888 → zeya888-method-expert → MANIFEST/README…) |
| dialogKind | Корневой чат остаётся `method_ops`; expert = **capability on the same dialog**, не обязательный новый `dialogKind` (отдельная card Expert — по-прежнему optional) |
| Priority when intents conflict | Ops tasks (wipe/profile/dual-sync) → method-ops procedures; method Q&A / process critique → Method Expert contract; product execute → handoff `builder-session` |
| Training | 01b / human-entry: добавить факт «Zeya888 chat = ops **+** bridged Expert»; не отменять skill map |

**Rejected as default (requires explicit operator override before implement):**

- Слить оба skill в один `zeya888/SKILL.md` и удалить `zeya888-method-expert/`.  
- Заменить method-ops description triggers только на expert (сломает restore/profile triggers).

**Rationale vs parent brief §4:** parent brief запретил merge expert **duties into ops without structure**. Compose bridge = expert остаётся отдельным SSOT file; ops **подключает** его через `@` + role section — соответствует «подключение функционала», не «слияние файлов».

---

## 6. Functional requirements

### FR-1 — Intent routing inside skill Zeya888

Skill `zeya888` SHALL document an **Expert bridge** (или эквивалентное имя) that:

1. Lists Method Expert intents (explain method, process anomaly, method-doc design advice, teach route).  
2. Requires agent to apply Method Expert hard bans + behaviors for those intents.  
3. Keeps existing method-ops when-to-apply for wipe/profile/bridges/dual-sync.  
4. Keeps product handoff to `builder-session` / OP / VAL unchanged.

### FR-2 — Dual attachment on restore/bootstrap

Card `id="zeya888"` paste-restore **and** paste-bootstrap SHALL `@` both:

- `.cursor/skills/zeya888/SKILL.md`  
- `.cursor/skills/zeya888-method-expert/SKILL.md`  

HARD LOCK title↔id: sidebar title остаётся **Zeya888** / `id="zeya888"` (см. [`tools/dialog-restore-console.md`](../tools/dialog-restore-console.md)).

### FR-3 — Description / triggers honesty

Frontmatter `description` of skill `zeya888` SHALL mention that the Zeya888 method-root dialog also covers Method Expert Q&A via bridged sibling skill — **without** claiming it replaces `zeya888-method-expert` file.

### FR-4 — Bidirectional Related / SSOT

- `zeya888` Related: Expert = bridged capability (not «go away to another chat only»).  
- `zeya888-method-expert`: MAY keep standalone use; SHALL note that method-root **Zeya888** may load both.  
- SSOT map in `zeya888`: pointer to Method Expert skill + training 01b + this REQ.

### FR-5 — No product execute creep

Bridge SHALL NOT authorize P3/P6, invent AC/Live Pass, or Build on `*_builder.plan.md` from Zeya888 chat.

### FR-6 — Dual-sync

Any edit to either skill body SHALL update runtime + portable in one wave ([`integration/cursor-skills/README.md`](../integration/cursor-skills/README.md)).

### FR-7 — Docs / training consistency (same implement wave or immediate follow-up)

Minimal honesty updates (not a new course):

- [`prompts/INDEX.md`](../prompts/INDEX.md) — Zeya888 card/chat bridges Expert.  
- [`prompts/training/01b-…`](../prompts/training/01b-method-skills-and-expert.md) — scenario: method Q&A **in** Zeya888 chat after bridge = OK.  
- [`curriculum/human-entry-manual.md`](../curriculum/human-entry-manual.md) §6b — optional note: Expert also via Zeya888 dual-`@`.  
- Parent brief / CHANGELOG / VERSION bump on ship.

### FR-8 — Optional (out of default AC unless operator asks in implement wave)

| Optional | Status until asked |
|----------|-------------------|
| Separate restore card Method Expert | Deferred (parent brief) |
| `dialogKind=method_expert` + extract enum | Deferred |
| Stage-2 extract for Zeya888 including expert overlay | Only after paste Present; HARD LOCK |

---

## 7. Acceptance criteria (implement wave 1.4.94)

- [x] Skill `zeya888` (runtime ≡ portable, `cmp` OK) contains **Expert bridge** section satisfying FR-1.  
- [x] Console card `zeya888` restore + bootstrap pastes `@` Method Expert (FR-2); sidebar title/id unchanged.  
- [ ] Smoke (operator): paste card **Zeya888** → Soft≠Live → Expert contract; dual-sync Q → method-ops.  
- [ ] Smoke (operator): «сделай P3…» → handoff `builder-session`.  
- [x] `zeya888-method-expert` skill file **Present** (not deleted).  
- [x] FR-7 thin doc/training honesty updates Present.  
- [x] VERSION/CHANGELOG note (**1.4.94**).  
- [x] This REQ marked Implemented / linked from CHANGELOG; console card Expert **still deferred**.

---

## 8. Artifact paths (implement 1.4.94)

| Change target | Status |
|---------------|--------|
| `.cursor/skills/zeya888/SKILL.md` + portable | **Present** (Expert bridge) |
| `.cursor/skills/zeya888-method-expert/SKILL.md` + portable | **Present** (dual-load note) |
| `tools/dialog-restore-console.html` card `zeya888` | **Present** (dual `@`) |
| `prompts/INDEX.md`, training 01b, human-entry §6b | **Present** |
| `VERSION` / `CHANGELOG.md` | **1.4.94** |
| Extract / `method_expert` card | **Deferred** |

---

## 9. Suggested implement order (later)

1. Patch method-ops skill (bridge section) + dual-sync.  
2. Patch Method Expert skill (dual-load note) + dual-sync.  
3. Patch console card `zeya888` pastes.  
4. Thin training/INDEX/human-entry honesty.  
5. VERSION/CHANGELOG + closeout this REQ.  
6. Operator smoke §7.

---

## 10. Risks / open decisions (for implement — not invent here)

| Risk | Mitigation in REQ |
|------|-------------------|
| Trigger conflict (Cursor picks wrong skill) | Keep both skills; dual `@` in Zeya888 chat forces both in context |
| Skill body bloat | Bridge = short table + pointer to Expert SKILL; no curriculum paste |
| Training contradiction | Update 01b scenario; keep skill map (files remain two) |
| Operator later wants full merge | Requires **new** explicit ask; out of default AC |

**No unresolved blocker** for writing this REQ: default = compose bridge (§5).

---

## 11. Related

- Method Expert design brief: [`task-zeya888-method-expert-skill-2026-12-08.md`](./task-zeya888-method-expert-skill-2026-12-08.md)  
- Method Expert skill: [`.cursor/skills/zeya888-method-expert/SKILL.md`](../../../../.cursor/skills/zeya888-method-expert/SKILL.md)  
- Method-ops skill: [`.cursor/skills/zeya888/SKILL.md`](../../../../.cursor/skills/zeya888/SKILL.md)  
- Restore HARD LOCK: [`tools/dialog-restore-console.md`](../tools/dialog-restore-console.md)  
- Training 01b: [`prompts/training/01b-method-skills-and-expert.md`](../prompts/training/01b-method-skills-and-expert.md)

---

## 12. Operator next

Implement **done** (1.4.94). Process: [`process-zeya888-method-expert-bridge-2026-12-08.md`](./process-zeya888-method-expert-bridge-2026-12-08.md).

Operator smoke: restore card **Zeya888** → Soft≠Live / dual-sync / P3-handoff checks. Optional: separate Method Expert console card.
