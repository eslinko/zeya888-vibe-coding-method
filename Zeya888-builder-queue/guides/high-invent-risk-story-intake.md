# High invent-risk story intake (proposal + coverage matrix)

> **Scope (OP 2026-11-24):** только два приёма — **(2) proposal-on-disk + OP approve** и **(3) coverage matrix**. Остальное из wallet extract **не** входит в этот guide.  
> **Plan:** [`../analysis/plan-modernize-zeya888-quality-depth-2026-11-23.md`](../analysis/plan-modernize-zeya888-quality-depth-2026-11-23.md)  
> **Worked example:** [`../../../../capybara/docs/architecture/10-wallet-address-proof-client/03-story-coverage-gate.md`](../../../../capybara/docs/architecture/10-wallet-address-proof-client/03-story-coverage-gate.md) · [`../../../../capybara/docs/analysis/proposal-wproof-stories-2026-11-23.md`](../../../../capybara/docs/analysis/proposal-wproof-stories-2026-11-23.md)  
> **Claims:** [`.cursor/rules/analysis.mdc`](../../../../.cursor/rules/analysis.mdc)  
> **Не заменяет:** [`markstack.md`](./markstack.md) · fast-path [`req-to-backlog-stories.md`](../prompts/architect/req-to-backlog-stories.md) · Builder P1.3–P8 · Architect interview / `target-tech-architecture`

## 1. Когда включать

| Include | Skip (остаётся fast-path) |
|---------|---------------------------|
| Crypto / signature / auth-challenge semantics | Low invent-risk CRUD |
| One-shot token or fail-closed URL | OP locks already enough in REQ; no invent-risk table needed |
| Dual-channel human Sign (или аналог dual matrix) | Live UI residual → Markstack |
| P3 invent на seam = security / contract fail | |

Studio-интервью узких мест **остаётся** как есть. Этот guide **не** требует повторного интервью: если invent-risk уже в arch/interview — **ссылайся**, не дублируй prose.

## 2. Алгоритм (только 2 и 3)

```text
1. Confirm trigger (§1) — else use req-to-backlog / ui-admin / mixed as usual
2. Write proposal file under {focus}/docs/analysis/ (or path OP names)
   - story keys + one-line scopes + depends
   - coverage matrix (§3) — owner alone insufficient
3. STOP for OP approve of that proposal file
4. Only after OP approve → materialize STORY/ADMIN via existing «запиши» / P1.3 path
5. Builder P2–P8 unchanged
```

**Запрет:** materialize backlog STORY/ADMIN package files while proposal awaits OP approve.

## 3. Coverage matrix (обязательный шаблон)

Каждая строка = один invent-risk id **или** один AC id из REQ/arch. Колонки:

| Column | Required |
|--------|----------|
| Id (C… / AC…) | yes |
| Owner story key | yes |
| Architectural lock (file + §) | yes — or **OOS** with basis |
| Verification (unit / channel / manual) | yes — or **OOS** with basis |

Owner story alone is **insufficient** (wallet gate rule).

Minimal proposal skeleton:

```markdown
# Proposal: <feature> stories — YYYY-MM-DD

Status: draft — await OP approve · name ≠ create STORY until approve

## Stories
| Key | Scope (one line) | Depends |
|-----|------------------|---------|

## Coverage matrix
| Id | Owner story | Arch lock | Verification |
|----|-------------|-----------|--------------|
| C1 | STORY-… | arch/…/01 §… | unit / manual / OOS: … |
| AC-… | STORY-… | … | … |
```

## 4. After OP approve

1. Run existing materialize («запиши» on req-to-backlog / ui-admin / mixed, or P1.3).  
2. Stories/tasks should stay consistent with the approved matrix (no silent invent of uncovered seams).  
3. Do **not** invent a parallel Builder / POC queue — product acceptance stays inside story AC.
