# Zeya888 Method — operator manual (dialog restore console)

**UI brand:** **Zeya888 Method** (HTML `<title>` / `<h1>`).  
**HTML:** [`dialog-restore-console.html`](./dialog-restore-console.html)  
**Work catalog:** [`dialog-restore-work-catalog.js`](./dialog-restore-work-catalog.js) (generated)  
**Rebuild catalog:** `python3 docs/methodology/Zeya888-builder-queue/tools/build-dialog-restore-work-catalog.py`  
**Frequent snips SSOT:** [`../prompts/architect/prompts-manual.md`](../prompts/architect/prompts-manual.md)  
**Extracts:** [`../analysis/dialog-restore-extracts/`](../analysis/dialog-restore-extracts/)  
**Peers:** [`../guides/add-builder-profile.md`](../guides/add-builder-profile.md) · [`../prompts/migration/migration-orchestrator.md`](../prompts/migration/migration-orchestrator.md) · [`../prompts/migration/migration-validator.md`](../prompts/migration/migration-validator.md)  
**Rules:** [`.cursor/rules/analysis.mdc`](../../../../.cursor/rules/analysis.mdc)

## Purpose

Один HTML (**Zeya888 Method**) для двух поверхностей:

1. **Инициализация** — после wipe Cursor `state.vscdb` (или cold-start роли): скопировать paste карточки в новый Agent-чат с тем же именем.
2. **Рабочие промпты** — каталог methodology `prompts/` + частые snip’ы из `prompts-manual.md`, без беготни по файлам.

## Root surface

| Surface | UI label | Contents |
|---------|----------|----------|
| `init` (default) | **Инициализация** | Nested restore/fresh + init cards (Method/Root/O/V/…) + Post-init сверка |
| `work` | **Рабочие промпты** | **Markstack** + **High invent-risk** + **Inbound Development Kit** spotlights (top) → Frequent (manual) → architect / operator / migration / ux / training |

## Init modes (только на surface=init)

| Mode | UI label | Paste contents |
|------|----------|----------------|
| `restore` (default) | **Восстановить workspace** | Full Stage1 init + stage-2 `@…/dialog-restore-extracts/{slug}-extract.md` when Present |
| `fresh` | **Запустить новый** | **Bootstrap only** (Stage1) — no extract `@` |

Cards without extract (most **O**, `dogestonia-v`, `floou-v`, …): both modes show the same bootstrap fence.

**Method Zeya888:** restore = skill init + `@zeya888-extract.md`; fresh = skill Stage1 only. Peer bridge under `analysis/dialog-bridges/` stays for clean-agent handoff — not Stage1 `@` in restore mode.

## Work surface

- **Markstack spotlight** (`#method-spotlight`, top of Work only): method pin — residual/screens → L1→L1.5→L2 stories; Guide / Prompt / **UX ZIP** links (`a.ms-doc-link`) **copy** workspace `@path` to clipboard and try `window.open` `_blank` (console stays open); UX ZIP = [`prompts/ux/ux_Browser_Render_to_Design_Review_BOOTSTRAP_v1.0_RU.md`](../prompts/ux/ux_Browser_Render_to_Design_Review_BOOTSTRAP_v1.0_RU.md) (UX dialog → ZIP residual → Markstack); ⎘ copies short Markstack attach-fence only (not UX bootstrap).
- **High invent-risk spotlight** (same `#method-spotlight`): proposal-on-disk + coverage matrix + OP approve before «запиши»; Guide link `guides/high-invent-risk-story-intake.md`; does **not** replace Markstack / fast-path. REQ→package cards in catalog paste the same IF STOP (after rebuild).
- **Inbound Development Kit spotlight** (same `#method-spotlight`): толстый `docs/inbound for requirements/…` → `{focus}/docs` (full REQ + UX text + AGENTS→IMPLEMENTATION-CONTRACT); inbound read-only; Semantic Fidelity Gate; Prompt architect + VAL `inbound-kit-transfer-validation.md`; STORY only via high-invent-risk proposal after remote VAL PASS.
- **Section jumps:** ▴ / ▾ on each spotlight head and each Work `section-bar` (`Частые…`, `prompts/<folder>/`) — anchors on headings (`#sec-markstack`, `#sec-high-invent-risk`, `#sec-inbound-kit`, `h2.section-h[id=sec-…]`); sticky-header offset; ends disabled.
- Cards rendered from `dialog-restore-work-catalog.js` (`window.ZEYA888_WORK_CATALOG`).
- Each card: human blurb + `$params` + scrollable Copy-paste fence; ⎘ copies the fence only.
- **Frequent** order = section order in `prompts-manual.md`.
- After editing prompts or manual → re-run `build-dialog-restore-work-catalog.py` (same directory as HTML for `file://` load).
- PA/P* fences remain in [`workflow-console.html`](./workflow-console.html) / `core/workflow.md` — not duplicated here.

## Card roles (init)

| `data-role` | Typical paste |
|-------------|---------------|
| Method | skill `zeya888` (+ extract in restore) |
| Root / Cross | orientation fence (+ extract in restore) |
| A | Capybara A bootstrap |
| O / V | `@orchestrator` / `@validator` + `migration-role-bootstrap` + `builder_project:` |
| Shared | Post-init verify snip |

Do **not** invent Builder (**B**) cards unless operator explicitly asks.

## Extract docking

- Packs live in `analysis/dialog-restore-extracts/{slug}-extract.md` (`slug` = card `id`).
- Stage-2 appears **only** in restore paste (`pre-{slug}`).
- Bootstrap paste (`pre-{slug}-bootstrap`) is always Stage1 before `\n---\nAFTER`.
- Author extracts via migration restore-extract / root-cross / fixup prompts — not by inventing packs for silent HTML completeness.
- **Honesty rule:** `@…/dialog-restore-extracts/{slug}-extract.md` in HTML only if the file exists in the extracts **root** (not under `archive/`). Archived/missing packs → restore paste = Stage1 bootstrap only until re-authored.

### HARD LOCK — `$dialogTitle` ↔ card `id` ↔ `@extract` path

Два разных места, **одно** обязательное совпадение (отдельного registry нет):

| Место | Что задаёт имя |
|-------|----------------|
| [`migration-dialog-restore-extract.md`](../prompts/migration/migration-dialog-restore-extract.md) (и root-cross) | `slug = kebab($dialogTitle)` → пишет `{slug}-extract.md` |
| Этот HTML | `id="{slug}"` + `data-title` + (если есть stage-2) жёсткая строка `@…/dialog-restore-extracts/{slug}-extract.md` |

**Правило:** для стыковки с существующей карточкой `$dialogTitle` = точный `data-title` карточки → kebab = `id` → файл = путь в restore `@`. Консоль **не** сканирует папку и **не** обновляется при создании extract.

**Риски при расхождении** (проверено по коду HTML + промпта):

1. **Тихий промах restore** — Copy «Восстановить» `@`-ит путь карточки; файл лежит под другим slug → Cursor не подтягивает контекст / broken attach; оператор думает, что «восстановил», а overlay нет.
2. **Сирота на диске** — extract написан (`capybara-v-main-extract.md`), карточка ждёт `capybara-v-extract.md` → pack не участвует в wipe-restore из console.
3. **Ложное чувство полноты** — extract «есть», stage-2 в paste есть, но имена разные → smoke «файл Present» врёт относительно того `@`, который реально копируется.
4. **Дубли / рассинхрон** — правят один path, пользуются другим; tip-fixup и HTML merge расходятся.
5. **Новый sidebar title без карточки** — extract создаётся по title, в HTML нет `id`/`@` → из console восстановить нельзя, пока отдельный ask не добавит карточку + stage-2.

**Перед extract:** открой карточку в HTML → скопируй `data-title` / `id` → в `$dialogTitle` только это (не «Capybara V Main», если карточка `Capybara V` / `capybara-v`).

## Adding a new profile → O + V cards

After [`add-builder-profile.md`](../guides/add-builder-profile.md) materializes `profiles.yaml` + contract (+ workflow-console §1.1):

1. Choose sidebar titles (e.g. `Foo O` / `Foo V`) and kebab `id`s (`foo-o` / `foo-v`).
2. Add two `<details class="card">` in the HTML (`#init-main`):
   - `data-title` / `data-role="O"|"V"` / `id="{slug}"`
   - **Bootstrap** fence from migration-orchestrator / migration-validator wrappers: `@.cursor/skills/{orchestrator|validator}/SKILL.md` + `@…/migration-role-bootstrap.md` + `builder_project: {profile_key}` + `focus_role` + `workspace_root`.
   - Dual `<pre>`: `paste-restore` and `paste-bootstrap` — initially **identical** (no extract yet).
3. Bump method VERSION/CHANGELOG when shipping the HTML change.
4. Optional later: run extract prompt in the live V/O dialog → write `{slug}-extract.md` → append stage-2 **only** to restore `<pre>`; regenerate bootstrap `<pre>` from Stage1 (split on `\n---\nAFTER`).

## Pins (☆ / ★)

Stores so pins survive **page reload** and (with Save) **Grok Build browser wipe**:

| Layer | Where | Role |
|-------|--------|------|
| Browser triple-store | `localStorage` + `sessionStorage` (`zeya888.dialogRestore.pins.v1`) + `window.name` (`ZEYA888_PINS:`…) | Immediate toggle; survives F5 even when `file://` localStorage is flaky |
| Durable disk | [`dialog-restore-pins.local.js`](./dialog-restore-pins.local.js) next to HTML | Loaded on boot; **gitignored** — **Save pins** overwrite in `tools/` for profile wipe |

- ☆ on each init/work card (not Markstack / High invent-risk spotlights).
- **Pinned** section at top of the active surface; work cards appear only once (moved out of Frequent/folders).
- Toolbar: **Save pins** · **Copy pins JSON** · status `pins: ok` / `pins: Save pins`.
- Boot merge: newest meaningful `updatedAt` among browser stores and disk. Empty stub (`.local.js` with `ids: []` and no `updatedAt`) is **ignored** — does not wipe browser pins.
- Example empty file: [`dialog-restore-pins.local.js.example`](./dialog-restore-pins.local.js.example). Ignore rule: [`tools/.gitignore`](./.gitignore).

## Forbidden

- Invent extract files «so the path exists».
- Writing extract under a slug that ≠ target card `id` / restore `@…/{slug}-extract.md` (see HARD LOCK above).
- One-sided Cursor skill dual-sync edits.
- Claiming restore mode without disk extract Present **at the exact `@` path** in the restore paste.
- Mixing `$clientId` Root cards with `builder_project` O/V keys.
- Hand-editing `dialog-restore-work-catalog.js` (regenerate instead).
- Committing operator pin state (`dialog-restore-pins.local.js`).

## Smoke

- Header shows **Zeya888 Method** (not «Dialog console»).
- Toggle surface init ↔ work; work shows Markstack + High invent-risk + Inbound Development Kit → Frequent then folder sections.
- Markstack Guide/Prompt click: toast with `@docs/methodology/…`; console page not replaced.
- Work section ▴/▾: jumps to section **heading** below sticky toolbar (title fully visible; first card not clipped); Markstack ↔ High invent-risk ↔ Inbound Kit ↔ Frequent ↔ `prompts/…`; first ▴ / last ▾ disabled.
- Toggle restore ↔ fresh; V-with-extract: fresh has no `@dialog-restore-extracts`.
- Copy uses the visible paste for the active mode (init) or work fence (work).
- New profile: O+V bootstrap cards Copy works in **Запустить новый** before any extract exists.
- After manual edit: rebuild catalog; refresh HTML; Frequent order matches manual headings.
- Pin card → F5 → still pinned (triple-store; no Save pins required).
- Clear localStorage only → F5 → pin remains (sessionStorage / `window.name`).
- Empty `.local.js` stub does not clear browser pins.
- **Save pins** → wipe browser profile → reopen with saved `.local.js` → pins from disk.
