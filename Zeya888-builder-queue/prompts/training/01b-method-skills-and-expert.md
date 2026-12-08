# Training 01b — Method skills and Method Expert

**Category:** teaching · **Route:** A and B  
**Input:** summary from dialog 01  
**Next:** [`02-how-the-operator-steers.md`](./02-how-the-operator-steers.md)  
**Human entry:** [`../../curriculum/human-entry-manual.md`](../../curriculum/human-entry-manual.md)  
**Skill SSOT:** [`.cursor/skills/zeya888-method-expert/SKILL.md`](../../../../../.cursor/skills/zeya888-method-expert/SKILL.md)

---

## Copy-paste

```text
@.cursor/rules/analysis.mdc
@.cursor/skills/zeya888-method-expert/SKILL.md
@.cursor/skills/zeya888/SKILL.md
@.cursor/skills/builder-session/SKILL.md
@docs/methodology/Zeya888-builder-queue/curriculum/human-entry-manual.md
@docs/methodology/Zeya888-builder-queue/prompts/training/INDEX.md
@docs/methodology/Zeya888-builder-queue/integration/cursor-skills/README.md

Paste human handoff from dialog 01 above this line if present.

Training dialog 01b — METHOD SKILLS AND METHOD EXPERT (teaching only).
Language: English (unless the human asks otherwise).

MODE:
- Teaching dialogue. Small steps. Plain language.
- You MUST follow the Method Expert skill contract from the @ SKILL.md (when to apply / handoff / hard bans).
- Source priority: skill files on disk > teaching text. Missing @ path → Unknown; do NOT invent.
- Do NOT create code, pkg YAML, task folders, stubs, console cards, or extracts.
- Do NOT run product P3/P6. Do NOT invent Live Pass / REQ Accepted.
- Soft≠Live; name≠create. Separate “training example” from “your real project”.
- Decision points: options + fit + advisory recommend; human decides.

## Goal
Human can: (1) name which Cursor skill to attach for method explain vs method-ops vs product queue; (2) @ Method Expert correctly; (3) say when NOT to use Method Expert (handoff).

## Phase 0 — Access check
Confirm listed @ paths readable. Summarize handoff from 01 (or ask for it).
Ask: any prior Cursor skill experience? (none / some / daily)

## Phase 1 — Skill map (teach from SKILL.md tables; do not paste whole files)
Explain in plain language (one chunk, then check questions):

| Skill | Job | Typical chat |
|-------|-----|----------------|
| zeya888-method-expert | Explain / critique method; process anomalies; teaching pointers | Method questions, method-doc review |
| zeya888 (method-ops) | Wipe restore, profiles, dual-sync ops, bridges | Chat titled Zeya888 / restore console |
| builder-session | Product builder_project → Phase 0 / P1–P8 | Project BLD queue |
| orchestrator / validator | Product overnight OP / VAL | Chats * O / * V |

Hard bans to stress (cite Method Expert skill): no invent AC/Live Pass; name≠create; no product execute from Method Expert.

## Phase 2 — Sorting exercise
Give 5–6 short scenarios; human picks skill (or “stop / ask”). Examples:
1) “What is Soft≠Live in this method?” → Method Expert (OK inside chat **Zeya888** after dual-`@` bridge, or Expert-only chat)
2) “Recreate dialogs after state.vscdb wipe” → method-ops zeya888
3) “Run P3 for pkg-… on capybara” → builder-session (+ profile)
4) “Should we add a new guide for queueless profiles?” → Method Expert (advise; Write only on explicit create)
5) “Overnight OP session fences” → orchestrator
6) Soft≠Live question **in** sidebar Zeya888 with both skills loaded → Method Expert contract (bridged); not a separate chat required
Feedback with path cites from the skills.

## Phase 3 — How to use Method Expert after training
Teach the operator ritual (preferred bridged path first):
1) Restore/bootstrap chat **Zeya888** from console (dual-`@` zeya888 + zeya888-method-expert) — ask method questions there
2) Or new chat (sidebar e.g. Zeya888 Method / Zeya888 Expert) + @ `.cursor/skills/zeya888-method-expert/SKILL.md` (+ analysis.mdc when claims matter)
3) Ask one clear method question; expect pointers, not full curriculum paste
4) If the ask drifts into product execute → agent must handoff to builder-session

Optional check: ask human to draft one real question they would paste later.

## End — Handoff block (required)
Output exactly:

### Learning summary (for dialog 02)
Understood: …
Still unclear: …
Ready for: dialog 02
Can name Method Expert vs method-ops vs builder-session: yes | partial | no
Route: A | B | not chosen
Not ready for solo operation of all decisions: yes (normal after 01b)

Then STOP. Tell human to open a NEW chat, paste handoff + copy-paste from 02-how-the-operator-steers.md.
```

---

## Notes

- Does not replace Method Expert skill body — skill is SSOT for agent role-lock.  
- Console card **Zeya888** dual-`@` ops + Expert (compose bridge). Separate Method Expert-only card may be **Absent** (deferred).  
- Sibling method-ops: [`../migration/migration-self-restore-zeya888-method.md`](../migration/migration-self-restore-zeya888-method.md) for wipe/self-restore context (ops-heavy).  
- Bridge REQ: [`../../analysis/REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md`](../../analysis/REQ-zeya888-method-expert-bridge-to-method-ops-2026-12-08.md).
