# Process plan — Method Expert bridge into skill Zeya888

**Mode:** analysis.mdc — process plan; **Implemented** 2026-12-08 (VERSION **1.4.94**).  
**Date:** 2026-12-08.  
**REQ:** [`REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md`](./REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md)  
**Design lock:** compose bridge (не merge); dual `@` на карточке `zeya888`; Expert card deferred.  
**This file:** процедура инициализации агента + волны правок (shipped).

---

## 1. Class / vehicle

| Item | Decision |
|------|----------|
| Layer | Method pack |
| Vehicle | Method implement wave по REQ (Cursor plan или прямой create по этому process) |
| Not | Product REQ/STORY/pkg / `builder-session` execute |

---

## 2. Инициализация агента — подбор skills

Отдельный Agent chat (sidebar e.g. **`Zeya888 Bridge`**). Контекст **чистый**.  
Цель init: агент сразу видит **оба** method skill + claims + HARD LOCK restore + REQ AC.

### 2.1 Attach matrix (обязательный набор)

| # | Path | Why selected |
|---|------|----------------|
| 1 | [`.cursor/rules/analysis.mdc`](../../../../.cursor/rules/analysis.mdc) | Claims, ask-scope, name≠create |
| 2 | [`.cursor/rules/zeya888-operator-method.mdc`](../../../../.cursor/rules/zeya888-operator-method.mdc) | Portrait Method layer; ops vs expert pointers |
| 3 | [`.cursor/skills/zeya888/SKILL.md`](../../../../.cursor/skills/zeya888/SKILL.md) | **Target** method-ops — сюда Expert bridge |
| 4 | [`.cursor/skills/zeya888-method-expert/SKILL.md`](../../../../.cursor/skills/zeya888-method-expert/SKILL.md) | **SSOT** behaviors/bans; dual-load note |
| 5 | [`analysis/REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md`](./REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md) | FR / AC / order |
| 6 | [`tools/dialog-restore-console.md`](../tools/dialog-restore-console.md) | HARD LOCK title↔id↔extract при правке HTML |
| 7 | [`integration/cursor-skills/README.md`](../integration/cursor-skills/README.md) | Dual-sync registry |

### 2.2 Do **not** attach at init

| Path | Why skip |
|------|----------|
| `builder-session` | Product queue; только упоминание handoff в тексте bridge |
| `orchestrator` / `validator` | Product OP/VAL |
| Training 01 / full curriculum bodies | Не нужны для thin honesty 01b/INDEX; подключать точечно при шаге docs |
| Product focus `capybara/…` | Out of scope |

### 2.3 Intent routing **во время** implement-чата

Агент в этом чате сам использует ту же логику, что REQ §5:

| Operator / task signal | Skill contract to follow |
|------------------------|--------------------------|
| Править restore / dual-sync / profile text in ops skill | **method-ops** (`zeya888`) |
| Формулировать Expert bridge / bans / Soft≠Live smoke | **Method Expert** |
| Claims «Present/Absent» | **analysis.mdc** |
| Менять `id` / sidebar title card | **Forbid** unless REQ says otherwise — console.md HARD LOCK |

### 2.4 Copy-paste — init packet

```text
@.cursor/rules/analysis.mdc
@.cursor/rules/zeya888-operator-method.mdc
@.cursor/skills/zeya888/SKILL.md
@.cursor/skills/zeya888-method-expert/SKILL.md
@docs/methodology/Zeya888-builder-queue/analysis/REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md
@docs/methodology/Zeya888-builder-queue/analysis/process-zeya888-method-expert-bridge-2026-12-08.md
@docs/methodology/Zeya888-builder-queue/tools/dialog-restore-console.md
@docs/methodology/Zeya888-builder-queue/integration/cursor-skills/README.md

Sidebar title = Zeya888 Bridge (implement chat; not the method-root Zeya888 card).

Реализуй REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08 по этому process:
- compose bridge (не merge, не удалять zeya888-method-expert);
- Expert bridge section в skill zeya888 + dual-sync;
- dual-load note в zeya888-method-expert + dual-sync;
- card id=zeya888: dual @ в paste-restore и paste-bootstrap; title/id/dialogKind=method_ops без изменений;
- thin honesty: prompts/INDEX, training 01b, human-entry §6b;
- VERSION 1.4.94 + CHANGELOG + closeout REQ;
- без отдельной Expert card / extract / method_expert enum;
- без product P3; без commits unless asked.

Сначала кратко подтверди attach matrix и AC §7 REQ, затем правь по order §3 ниже.
```

---

## 3. Execution order (implement wave)

```mermaid
flowchart TD
  init[Init_packet_dual_skills] --> ops[Patch_zeya888_Expert_bridge]
  ops --> expert[Patch_expert_dual_load_note]
  expert --> html[Patch_console_card_dual_at]
  html --> docs[Thin_INDEX_01b_human_entry]
  docs --> ver[VERSION_1_4_94_CHANGELOG]
  ver --> smoke[Smoke_and_cmp]
```

| Step | Action | Skills in play |
|------|--------|----------------|
| 1 | Expert bridge + description + Related/SSOT в `zeya888` (runtime+portable) | ops + Expert (read bans) + analysis |
| 2 | Dual-load note в `zeya888-method-expert` (runtime+portable) | Expert + ops |
| 3 | `dialog-restore-console.html` card `zeya888`: add `@…/zeya888-method-expert/SKILL.md` after ops `@` | ops + console.md HARD LOCK |
| 4 | Thin: `prompts/INDEX.md`, `01b-…`, `human-entry-manual.md` §6b | Expert teaching honesty |
| 5 | `VERSION` → **1.4.94**, CHANGELOG, REQ §7/status | analysis |
| 6 | `cmp` both skills; smoke Soft≠Live / dual-sync Q / P3 handoff | both skills |

Paste order on card (REQ FR-2):

`analysis.mdc` → `zeya888` → `zeya888-method-expert` → `MANIFEST` → `cursor-skills/README`.

---

## 4. Done when (smoke)

- [x] Card **Zeya888** paste поднимает оба skill (HTML verified).  
- [ ] Soft≠Live / SSOT-вопрос → контракт Method Expert (operator chat smoke).  
- [ ] Dual-sync / wipe вопрос → method-ops (operator chat smoke).  
- [ ] «Сделай P3…» → handoff `builder-session` (operator chat smoke).  
- [x] `cmp` OK; Expert skill file **Present**.  
- [x] REQ AC §7 (disk items) отмечены; Expert-only card всё ещё deferred.

---

## 5. Out of scope

Merge/delete Expert skill; separate Method Expert console card; extract / `method_expert` enum; product code; commits without ask.

---

## 6. Operator next

Implement **shipped** (1.4.94). Re-paste card **Zeya888** in a fresh chat for operator smoke §4.
