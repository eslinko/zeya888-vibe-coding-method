# Validator — inbound Development Kit → project docs transfer audit

**Категория:** validator (read-only audit)  
**Etalon:** `doge-pay` wave 2026-12-18 · profile `doge-pay`  
**Не заменяет:** [`migration-role-bootstrap.md`](../migration/migration-role-bootstrap.md) · product P4 audit  
**Метод:** [`.cursor/rules/analysis.mdc`](../../../../../.cursor/rules/analysis.mdc) · validator skill role-lock

**Когда:** после materialize канона в git; **до** approve STORY / P1.3 / PHP scaffold. Нужна независимая проверка, что **ни одна существенная деталь kit не потеряна**.

**Среда валидатора:** часто **другой агент / другая машина без доступа к локальному workspace OP**. Поэтому канон проекта и (при необходимости) текст этого промпта берутся из **git remote**, а оригинал kit — из **ZIP**, который OP прикладывает к чату. Не полагаться на пути `/Users/…/DOGEstonia` как на SSOT.

---

## Git remotes (etalon doge-pay — заполнять / сверять)

| Артефакт | Remote | Branch | Tip (wave) | Что клонировать |
|----------|--------|--------|------------|-----------------|
| **Project canon (объект аудита)** | https://github.com/DOGE-Complaints/doge-pay.git | `dev` | `6d005a9` (VAL PASS closed cycle 2026-12-18) | весь репо; корень аудита = `docs/` |
| **Method prompt (этот файл)** | https://github.com/eslinko/zeya888-vibe-coding-method.git *(redirect с cursor-rules)* | `dev` | method `1.4.102+` | опц.; path `Zeya888-builder-queue/prompts/validator/inbound-kit-transfer-validation.md` |
| **Kit SSOT (нюансы)** | — | — | — | **только ZIP от OP** (не в product git) |

Browse (без clone):  
- Project tree: https://github.com/DOGE-Complaints/doge-pay/tree/dev/docs  
- Coverage matrix: https://github.com/DOGE-Complaints/doge-pay/blob/dev/docs/analysis/2026-12-18-kit-coverage-matrix.md  
- Requirements INDEX: https://github.com/DOGE-Complaints/doge-pay/blob/dev/docs/requirements/INDEX.md

**Входы оператора:**

| Поле | Значение |
|------|----------|
| `$gitProjectUrl=` | default `https://github.com/DOGE-Complaints/doge-pay.git` |
| `$gitProjectBranch=` | default `dev` |
| `$gitProjectCommit=` | **обязателен для re-VAL после remediation** — pin exact SHA (не полагаться на «latest tip» без записи) |
| `$kitZip=` | **обязателен:** attach ZIP оригинала kit (etalon filename `DOGEstonia-Pay-Development-Kit-v1.0.zip`) |
| `$builderProject=` | default `doge-pay` |
| `$projectDocsRoot=` | relative after clone: `docs/` (не путь OP laptop) |
| `$coverageMatrix=` | after clone: `docs/analysis/2026-12-18-kit-coverage-matrix.md` (если Present) |
| `$gitMethodUrl=` | опц. `https://github.com/eslinko/zeya888-vibe-coding-method.git` |
| `$gitMethodBranch=` | опц. `dev` |

Валидатор **распаковывает ZIP как SSOT нюансов**. Канон в **cloned git `docs/`** — объект проверки, не замена ZIP.

---

## Copy-paste (remote VAL — без локального monorepo OP)

```text
@.cursor/skills/validator/SKILL.md
@.cursor/rules/analysis.mdc
(опц. после clone method) @Zeya888-builder-queue/prompts/validator/inbound-kit-transfer-validation.md

$gitProjectUrl=https://github.com/DOGE-Complaints/doge-pay.git
$gitProjectBranch=dev
$gitProjectCommit=6d005a9eb9562691dc65ef35250c181af0639680
$kitZip=   # ATTACH: DOGEstonia-Pay-Development-Kit-v1.0.zip (обязателен)
$builderProject=doge-pay
$projectDocsRoot=docs/
$coverageMatrix=docs/analysis/2026-12-18-kit-coverage-matrix.md

Validator — INBOUND KIT TRANSFER AUDIT (read-only, remote environment).
Semantic Fidelity Gate: PASS only if material kit units are Present in cloned docs (or intentional Residual).
Include kit AGENTS.md → project IMPLEMENTATION-CONTRACT (or equivalent) as material unit.
Status `named` / file existence alone = FAIL for V5 / completeness.
builder_project: $builderProject

## Bootstrap from git (обязательно — нет доступа к диску OP)
1. Clone project canon:
   git clone --branch $gitProjectBranch $gitProjectUrl doge-pay-audit
   cd doge-pay-audit
   if $gitProjectCommit set: git checkout $gitProjectCommit
2. Record: remote URL, branch, `git rev-parse HEAD`, `git log -1 --oneline`.
3. Project docs root = ./$projectDocsRoot (etalon ./docs/).
4. Unpack OP-attached $kitZip into a sibling dir (e.g. ./_kit_zip/). Do NOT treat missing local docs/inbound as FAIL if ZIP Present.
5. Optional: clone $gitMethodUrl @$gitMethodBranch only to load this prompt text; audit object remains doge-pay docs/.

Kit SSOT: unpacked ZIP.
Project canon under audit: cloned $projectDocsRoot.
Coverage (if Present): $coverageMatrix in clone.

MODE: validator. Claims with paths in the clone / ZIP.
Do NOT: edit kit ZIP or push to remotes; rewrite project docs «to look better»; invent missing nuances;
      mark PASS if any material kit detail is Absent/weak without Residual row;
      approve STORY/pkg/PHP; commit/push.

## 0 — Unpack & inventory
1. List every file in ZIP (requirements/, ux/, delivery/, reference/, assets/, README, AGENTS, SHA256SUMS).
2. List every file under cloned $projectDocsRoot (requirements, delivery, ux, reference, architecture, analysis, tasks).
3. Spot-check: PROVENANCE / Related links may point at monorepo inbound paths — in remote VAL treat those as **pointer intent**; verify substance against ZIP, not against Absent laptop paths. Report WARN if project text assumes inbound-on-disk without restating nuance.

## 1 — Architecture of transfer (purity)
Check and score PASS/FAIL/WARN:
- ZIP / inbound treated as read-only anti-drift (PROVENANCE / pointers).
- Working SSOT is project docs in git (not dual silent SSOT).
- Binary policy: PNG/zip/webp — pointer vs copy; no unexplained orphans in git tree.
- Layering: REQ ≠ story ≠ task README ≠ plugin code; proposal-only backlog if high invent-risk.
- REQ doc vs Program Soft honesty; plugin Absent → Verified as-is says Absent.
- Order of execution: roadmap/PAY depends (or kit equivalent), not Finder order alone.
- Early push intent: canon must be fully auditable from $gitProjectUrl@$gitProjectBranch alone (+ ZIP).

## 2 — Full semantic + nuance matching (no lost detail)
Build a **loss matrix**: every material unit from ZIP → project locus (path in clone) → Present | Partial | Absent | Distorted.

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
Customer checkout specs/states/artboards; no preselection; brand/logo/mascot rules; mobile/dark/a11y; exception paths (cancel, wrong network, expiry, outage). Project may pointer-to-inbound for PNG — **text nuances from md specs must still appear in REQ/ux INDEX or explicit Residual** (ZIP has the md/PNG).

### 2.6 Merchant / plugin settings
Onboarding steps; route fields; Test vs Save vs Enable; sandbox/live; address change vs existing intents; journal/diagnostics; capabilities; refunds not automated; LOVE draft disabled.

### 2.7 Financial settlement / funds validation
Evidence → claim → outbox → Woo payment_complete; idempotency; crash windows; reorg pre/post paid; provider outage ≠ failure proof; concurrent claim uniqueness.

### 2.8 Security / QA / release / reference
Threat table (SSRF, IDOR, CSRF, supply chain, …); Q01–Q25 ownership; release gates; upstream ZIP provenance/reuse-map/license gate; open-decisions not closed by invent.

### 2.9 Delivery order
PAY-01…13 (or kit roadmap) each owned; milestones M0–M4 / LOVE BLOCKED.

## 3 — Scoring rules (Semantic Fidelity Gate)
- **PASS:** all material units Present or intentional Residual with OP-visible path in clone; no Distorted money/web3/settlement facts; git identity recorded; coverage matrix (if Present) uses Present/Partial/Absent/Distorted/Residual — **not** `named` as completeness.
- **FAIL:** any Absent/Distorted in §2.3–2.7 or FR P-0* without Residual; dual SSOT; false Done/Soft; cannot clone / wrong branch without OP note; **or** project claims completeness from path coverage / `named` alone.
- **WARN:** thin paraphrase that drops operational nuance (list each); pointer-only UX **text** when md detail not in clone; broken monorepo-only links that still have ZIP coverage. PNG/ZIP pointer Residual is OK when text specs are Present in clone.

## 4 — Report
Prefer chat report to OP (remote VAL may lack write access to product remote).
If OP says «запиши отчёт» and write access exists: `docs/analysis/YYYY-MM-DD-inbound-kit-transfer-validation.md` on a local clone only — **do not push** unless OP orders.
Sections: Git identity (URL/branch/SHA) · Inventory · Purity · Loss matrix · Domain deep-dives (crypto/UX/admin/settlement) · Verdict PASS|FAIL|WARN · Required remediations (ordered) · Explicit non-goals (no PHP invent).

STOP after report. Do not remediate unless OP orders a fix wave.
```

---

## Примечания

- **Зачем ранний push:** remote VAL клонирует `doge-pay@dev`; без git URL в промпте аудит в чужой среде невозможен.
- Kit ZIP **не** лежит в product remote — OP всегда аттачит ZIP (локальный эталон: `docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0.zip`).
- Pair with high-invent-risk: STORY proposal validation **out of scope** unless OP extends `$scope=stories`.
- Dialog-restore: Work catalog `validator/` after rebuild.
