# Dialog restore extracts — output home

**Назначение:** стыковочные packs «живой диалог → restore HTML».  
Полный перенос контекста + **стартовый фокус** из дефолтного bootstrap по классификации диалога.  
**HTML:** [`../../tools/dialog-restore-console.html`](../../tools/dialog-restore-console.html) — mode **Восстановить workspace** = init + stage-2 `@extract`; **Запустить новый** = bootstrap only. Manual: [`../../tools/dialog-restore-console.md`](../../tools/dialog-restore-console.md).

**Naming:** `{sidebar-slug}-extract.md`  
Slug = kebab от точного sidebar title (`AIBridge V` → `aibridge-v-extract.md`, `Zeya888` → `zeya888-extract.md`).

**HARD LOCK (обязательно):** имя файла должно совпасть с `id` карточки и с stage-2 `@` в [`dialog-restore-console.html`](../../tools/dialog-restore-console.html).  
`$dialogTitle` в extract-промпте = `data-title` карточки → kebab = `id` → `{id}-extract.md` = путь в restore paste.  
Консоль не сканирует эту папку. Расхождение slug ↔ `@` → тихий промах wipe-restore (Copy тянет другой path; pack-сирота). Полный текст + риски: [`dialog-restore-console.md`](../../tools/dialog-restore-console.md) § Extract docking → HARD LOCK.

**Prompt SSOT:**
- O/V / role: [`../../prompts/migration/migration-dialog-restore-extract.md`](../../prompts/migration/migration-dialog-restore-extract.md)
- Root / Cross / system-root: [`../../prompts/migration/migration-dialog-restore-extract-root-cross.md`](../../prompts/migration/migration-dialog-restore-extract-root-cross.md) (`$rootKind=client_tenancy|doge_platform`; tip-honesty)
- Already-written pack fixup: [`../../prompts/migration/migration-dialog-restore-extract-fixup.md`](../../prompts/migration/migration-dialog-restore-extract-fixup.md)
- Method **Zeya888:** extract authored from peer bridge (see below); class `method_ops`

**Rules:** [`.cursor/rules/analysis.mdc`](../../../../../.cursor/rules/analysis.mdc)

## vs dialog-bridges/

| | [`../dialog-bridges/`](../dialog-bridges/) | **this folder** |
|--|---------------------------------------------|-----------------|
| Job | Handoff → **чистый агент** / method meta | Стыковка под **dialog-restore** карточки |
| Naming | `{dialogName}-bridge.md` | `{sidebar-slug}-extract.md` |
| Prompt | `migration-dialog-context-bridge.md` | restore-extract (+ root-cross / fixup) |

**Archive (2026-12-08):** stale packs moved to [`archive/`](./archive/) — not Stage-2 SSOT. Re-author into this folder when carrying a dialog through wipe.

**Zeya888:** peer bridge [`../dialog-bridges/alvasar-gpt-profile-bootstrap-bridge.md`](../dialog-bridges/alvasar-gpt-profile-bootstrap-bridge.md) kept; restore card expects a fresh [`zeya888-extract.md`](./zeya888-extract.md) here after re-extract.  
Still **without** extract (init-only in HTML): `dogestonia-v`, `floou-v`, most O cards.

## Operator flow

1. Copy-paste extract prompt in live dialog → `{slug}-extract.md` here.  
2. Tip drift → fixup prompt `$extractPath=`.  
3. HTML **Восстановить**: Copy = Stage1 init + `@this/{slug}-extract.md` (one paste).
