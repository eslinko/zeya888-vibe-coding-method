# Validator — inbound Development Kit → project docs transfer audit

**Категория:** validator (read-only audit)  
**Etalon:** `doge-pay` wave 2026-12-18 · profile `doge-pay`  
**Не заменяет:** [`migration-role-bootstrap.md`](../migration/migration-role-bootstrap.md) · product P4 audit  
**Метод:** [`.cursor/rules/analysis.mdc`](../../../../../.cursor/rules/analysis.mdc) · validator skill role-lock

**Когда:** после materialize канона `{focus}/docs/` из толстого kit; **до** approve STORY / P1.3 / PHP scaffold. Нужна независимая проверка, что **ни одна существенная деталь kit не потеряна**.

**Входы оператора (обязательны):**

| Поле | Значение |
|------|----------|
| `$builderProject=` | напр. `doge-pay` |
| `$focusFolder=` | напр. `doge-pay` |
| `$kitZip=` | ZIP оригинала kit (attach / path). Эталон: `DOGEstonia-Pay-Development-Kit-v1.0.zip` |
| `$projectDocsRoot=` | напр. `doge-pay/docs/` |
| `$coverageMatrix=` | path coverage matrix (если Present) |

Валидатор **распаковывает / читает ZIP как SSOT нюансов**. Канон в проекте — объект проверки, не замена ZIP.

---

## Copy-paste

```text
@.cursor/skills/validator/SKILL.md
@.cursor/rules/analysis.mdc
@docs/methodology/Zeya888-builder-queue/prompts/validator/inbound-kit-transfer-validation.md
$builderProject=
$focusFolder=
$kitZip=
$projectDocsRoot=
$coverageMatrix=

workspace_root: /Users/eslinko/Development/DOGEstonia

Validator — INBOUND KIT TRANSFER AUDIT (read-only).
builder_project: $builderProject · focus: $focusFolder
Kit SSOT (ZIP): @$kitZip
Project canon under audit: @$projectDocsRoot
Coverage (if Present): @$coverageMatrix

MODE: analysis.mdc + validator. Claims with paths. Soft≠Live. name ≠ create.
Do NOT: edit kit ZIP contents; rewrite project docs «to look better»; invent missing nuances;
      mark PASS if any material kit detail is Absent/weak without Residual row;
      approve STORY/pkg/PHP; commit/push.

## 0 — Unpack & inventory
1. List every file in ZIP (requirements/, ux/, delivery/, reference/, assets/, README, AGENTS, SHA256SUMS).
2. List every file under $projectDocsRoot (requirements, delivery, ux, reference, architecture, analysis, tasks pointers).
3. Confirm inbound-on-disk path (if also Present under docs/inbound…) matches ZIP substance (hash/spot-check); report drift if any.

## 1 — Architecture of transfer (purity)
Check and score PASS/FAIL/WARN:
- Inbound / ZIP treated as read-only anti-drift (PROVENANCE / pointers).
- Working SSOT is project docs (not dual silent SSOT).
- Binary policy: PNG/zip/webp — pointer vs copy; no unexplained orphans.
- Layering: REQ ≠ story ≠ task README ≠ plugin code; proposal-only backlog if high invent-risk.
- REQ doc vs Program Soft honesty; plugin Absent → Verified as-is says Absent.
- Order of execution: roadmap/PAY depends (or kit equivalent), not Finder order alone.

## 2 — Full semantic + nuance matching (no lost detail)
Build a **loss matrix**: every material unit from ZIP → project locus → Present | Partial | Absent | Distorted.

### 2.1 Product / FR
Vision, actors, P-01…P-13 (or kit FR table), happy path, scope exclusions (bridges/custody/keys).

### 2.2 Architecture / data / API
Boundaries, entities (route_config, intent, quote, evidence, claim, journal, outbox, scan_cursor), money math (atomic strings), REST dogestonia-pay/v1 (or kit namespace), auth/CSRF/idempotency, state machine, error codes.

### 2.3 Crypto / web3 / adapters (high sensitivity)
- Route registry IDs; chain IDs; asset identity ≠ ticker-only.
- EVM: Transfer log, contract pin, reject approval-only / wrong token / failed receipt, log index.
- TRON: base58/hex, TRC-20 event, solid/finality — not EVM regex.
- Dogecoin UTXO: txid:vout, watch-only / reservation, no xpub public, scan capability gate.
- LOVE / DogeOS: feature gate; no invent contract/peg/rate; testnet facts must be labeled re-verify.
- Quote rules: Woo authoritative; rounding; TTL; no silent 1:1 USD; requote + late evidence.
- Matching: hint ≠ proof; unique recipient vs reservation; partial/excess/wrong → review.

### 2.4 Wallet / encryption / client trust boundary
- No seeds/private keys; server never signs settlement.
- Wallet UX: show chain+dest+amount; no unlimited allowance; no auto-connect abuse.
- Client cannot mark paid; tx-hints non-authoritative.
- Secrets: server-side only; redact logs/diagnostics/exports.

### 2.5 Frontend payment process + UX
Customer checkout specs/states/artboards; no preselection; brand/logo/mascot rules; mobile/dark/a11y; exception paths (cancel, wrong network, expiry, outage). Project may pointer-to-ZIP for PNG — **text nuances from md specs must still appear in REQ/ux INDEX or explicit Residual**.

### 2.6 Merchant / plugin settings
Onboarding steps; route fields; Test vs Save vs Enable; sandbox/live; address change vs existing intents; journal/diagnostics; capabilities; refunds not automated; LOVE draft disabled.

### 2.7 Financial settlement / funds validation
Evidence → claim → outbox → Woo payment_complete; idempotency; crash windows; reorg pre/post paid; provider outage ≠ failure proof; concurrent claim uniqueness.

### 2.8 Security / QA / release / reference
Threat table (SSRF, IDOR, CSRF, supply chain, …); Q01–Q25 ownership; release gates; upstream ZIP provenance/reuse-map/license gate; open-decisions not closed by invent.

### 2.9 Delivery order
PAY-01…13 (or kit roadmap) each owned; milestones M0–M4 / LOVE BLOCKED.

## 3 — Scoring rules
- **PASS:** all material units Present or intentional Residual with OP-visible path; no Distorted money/web3/settlement facts.
- **FAIL:** any Absent/Distorted in §2.3–2.7 or FR P-0* without Residual; dual SSOT; false Done/Soft.
- **WARN:** thin paraphrase that drops operational nuance (list each); pointer-only UX when md detail not restated.

## 4 — Report (write under {focus}/docs/analysis/ only if OP says «запиши отчёт»; else chat)
Filename suggestion: `YYYY-MM-DD-inbound-kit-transfer-validation.md`
Sections: Inventory · Purity · Loss matrix (table) · Domain deep-dives (crypto/UX/admin/settlement) · Verdict PASS|FAIL|WARN · Required remediations (ordered) · Explicit non-goals (no PHP invent).

STOP after report. Do not remediate unless OP orders a fix wave.
```

---

## Примечания

- Worked attach: kit ZIP beside inbound folder or OP-provided upload; project `doge-pay/docs/`.
- Pair with high-invent-risk: STORY proposal validation is **out of scope** unless OP extends `$scope=stories`.
- Dialog-restore: prefer Work catalog card after rebuild; Init O/V not required for this audit.
