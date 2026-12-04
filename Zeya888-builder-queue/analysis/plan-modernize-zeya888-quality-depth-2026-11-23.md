# Plan: modernize Zeya888 — quality depth (additive only)

**UTC:** `2026-11-23` · **OP lock:** `2026-11-24` — **делать только практики 2 и 3**  
**Kind:** method-ops analysis / modernization backlog  
**Rules:** [`.cursor/rules/analysis.mdc`](../../../../.cursor/rules/analysis.mdc)  
**Source extract:** [`../../../../capybara/docs/analysis/analysis-wallet-poc-vs-zeya888-methodology-2026-11-23.md`](../../../../capybara/docs/analysis/analysis-wallet-poc-vs-zeya888-methodology-2026-11-23.md) · wallet gate [`../../../../capybara/docs/architecture/10-wallet-address-proof-client/03-story-coverage-gate.md`](../../../../capybara/docs/architecture/10-wallet-address-proof-client/03-story-coverage-gate.md)  
**Operative SSOT (2+3):** [`../guides/high-invent-risk-story-intake.md`](../guides/high-invent-risk-story-intake.md)

## 0. OP decision (2026-11-24)

| Practice | Decision | Why |
|----------|----------|-----|
| **2** Proposal-on-disk + OP approve | **Do** | Real gap vs chat plan → «запиши» |
| **3** Coverage matrix | **Do** | Owner-alone insufficient (wallet gate) |
| 1, 4, 5, 6, 7, 8, 9, 10 | **Out of scope** | Mostly formalization of existing Studio/interview; avoid duplicate rituals |

Additive-only still holds: do not remove fast-path, Markstack, P1–P8.

## 1. Delivered this wave

| Id | Artifact | State |
|----|----------|--------|
| **M1 slim** | [`../guides/high-invent-risk-story-intake.md`](../guides/high-invent-risk-story-intake.md) | Present — proposal + matrix only |
| **M2 slim** | Advisory IF-block on req-to-backlog / ui-admin / mixed | Present (see CHANGELOG) |
| M3–M6 / extract 1,4–10 | — | **Cancelled** for this modernization (may revisit only on new OP ask) |

## 2. Trigger (unchanged)

Use guide when crypto/auth/one-shot URL/dual Sign / P3 invent = security fail. Else fast-path.

## 3. Historical extract (reference only — not a backlog)

Full 1–10 table from first draft kept in git history of this file / wallet mapping note. Not scheduled.

## 4. Next

No further method waves unless OP re-opens scope. Product wallet path independent (stories/Builder as already decided elsewhere).
