# Stock Management System

## Documentation

Main documentation index:

- [docs/README.md](docs/README.md)

Current user guides:

- [docs/guide/README.md](docs/guide/README.md)

Recent change logs:

- [2026-04-19 — Stock math, currency, live smoke, catalogue ref generation, bulk attachments](docs/iteration-change-log-2026-04-19.md)
- [2026-04-17 — Closed SRO item return approval](docs/iteration-change-log-2026-04-17.md)
- [2026-04-10 — Transfer SRO cancellation](docs/iteration-change-log-2026-04-10-transfer-cancel.md)
- [2026-04-01 — Transfer reserve, lazy drafts, low stock, quarantine, snapshots](docs/iteration-change-log-2026-04-01.md)

Current operational notes:

- catalogue values are currency-aware (`UAH` or `EUR`); live data can legitimately be all `UAH`
- dashboard stock/value cards exclude frozen catalogue items from normal totals
- Product List availability subtracts regular SRO reserve, transfer SRO reserve, and quarantine impact
- `Bulk New Items + Movement` supports shared attachments for all rows and item-only attachments per row
- post-deploy live checks can be run with `bash backend/live_smoke_check.sh` on the server

## Production domain configuration

All Nginx templates use the `<YOUR_DOMAIN>` placeholder. Replace it with the real hostname (for example `hi-smc.pp.ua`) before deploying:

```bash
sed -i "s/<YOUR_DOMAIN>/hi-smc.pp.ua/g" docker/nginx/default.conf
```

Adjust the command with your actual domain if it differs.

## Management commands

All commands run inside the backend container (or virtualenv):

```bash
docker compose exec backend python manage.py <command>
```

---

### `check_stock_integrity`

Проверяет консистентность `total_stock` и `reserved_stock` у всех `CatalogueItem`. Сравнивает сохранённые значения в БД с пересчитанными из движений (total) и открытых СРО DRAFT+APPROVED (reserved).

```bash
# Только проверка (read-only), выведет список расхождений:
python manage.py check_stock_integrity

# Проверка + автоматическое исправление:
python manage.py check_stock_integrity --fix
```

| Флаг | Описание |
|---|---|
| `--fix` | Перезаписать `total_stock` и `reserved_stock` правильными значениями |

**Когда использовать:** регулярно (cron/вручную) для мониторинга целостности данных. Безопасна без `--fix`.

---

### `recalc_reserved_stock`

Пересчитывает `reserved_stock` у всех `CatalogueItem` на основании реальных открытых СРО (DRAFT + APPROVED). Показывает таблицу с diff.

```bash
# Dry-run — показать что изменится, ничего не трогая:
python manage.py recalc_reserved_stock

# Применить изменения:
python manage.py recalc_reserved_stock --apply
```

| Флаг | Описание |
|---|---|
| `--apply` | Записать исправленные значения в БД. Без флага — только вывод diff |

**Когда использовать:** одноразово после деплоя фикса резервирования, или если `reserved_stock` «поплыл» из-за багов/ручных правок.

---

### `backfill_catalogue`

Массовая перегенерация `catalogue_ref`, `product_ref` и создание начальных ADD-движений для позиций без истории. Также чинит PostgreSQL sequences.

```bash
# Dry-run — показать что будет сделано:
python manage.py backfill_catalogue --location-id=1 --user-id=1 --only-missing-movements --dry-run

# Создать ADD-движения для позиций без движений:
python manage.py backfill_catalogue --location-id=1 --user-id=1 --only-missing-movements

# Полная перегенерация refs + движения:
python manage.py backfill_catalogue --location-id=1 --user-id=1 --regen-catalogue-refs --regen-product-refs
```

| Флаг | Описание |
|---|---|
| `--location-id` | **(обязательно)** ID склада для начальных ADD-движений |
| `--user-id` | **(обязательно)** ID пользователя-автора движений |
| `--regen-catalogue-refs` | Перегенерировать `catalogue_ref` по категориям |
| `--regen-product-refs` | Перегенерировать `product_ref` (по умолчанию = catalogue_ref) |
| `--only-missing-movements` | Создавать ADD только для позиций без единого движения |
| `--dry-run` | Только показать план, без записи в БД |

**Когда использовать:** при первичной миграции данных или импорте из внешних систем.

---

### `fix_sro_certificates`

Исправляет аттачменты СРО, у которых одновременно стоят `is_sro_pdf=True` и `is_certificate=True`. Сбрасывает `is_certificate=False`.

```bash
python manage.py fix_sro_certificates
```

Без флагов. Выполняется атомарно. Безопасна для повторного запуска.

**Когда использовать:** одноразово, если обнаружены дублирующие флаги на аттачментах.

---

## Recent fixes

### 2026-02-25 — Catalogue total_stock not reflecting REMOVE movements

**File:** `backend/stock_app/views.py` — `CatalogueRowViewSet.build_catalogue_data()`

**Problem:** After closing an SRO (which creates a REMOVE movement and unreserves stock), the catalogue continued showing the original stock quantity instead of the reduced one. Example: item had 5 in stock, SRO for 2 was closed → movements showed correctly, but catalogue still displayed 5 instead of 3.

**Root cause (two issues):**

1. `build_catalogue_data()` computed `totals_by_item` from location-grouped queries with `source_location__isnull=False` filter on ALL outgoing operations. The model's `get_total_stock()` counts REMOVE/SCRAP **regardless** of `source_location`. REMOVE movements with `source_location=None` were invisible to the catalogue. Also, ADJUST operations were missing entirely.

2. `source_loc` in both close methods could resolve to `None` when `stock_responsible` exists but has `base=None` (Staff without assigned location). The fallback to `place_of_delivery` only triggered when `stock_responsible` itself was `None`.

**Fix:**

1. Separated `totals_by_item` computation from per-location balances. Now uses the same `Q()` logic as `CatalogueItem.get_total_stock()` — counts all REMOVE/SCRAP regardless of `source_location`, includes ADJUST operations.

2. Changed `source_loc` fallback in both `SROViewSet.close()` and `SRORequestViewSet.close()`:
```python
# Before:
source_loc = sro.stock_responsible.base if sro.stock_responsible else sro.place_of_delivery
# After:
source_loc = (
    sro.stock_responsible.base if sro.stock_responsible and sro.stock_responsible.base
    else sro.place_of_delivery
)
```

**Post-deploy:** Run `python manage.py recalc_reserved_stock --apply` to fix any historically drifted `reserved_stock` values.

---

### 2025-02-25 — Atomic unreserve in legacy SRO close (SRORequestViewSet)

**File:** `backend/stock_app/views.py` — `SRORequestViewSet.close()`

**Problem:** When closing an SRO through the legacy `/api/sro/` endpoint, `reserved_stock` was decremented using a non-atomic read-modify-write pattern:

```python
ci.reserved_stock = max(0, (ci.reserved_stock or 0) - qty)
ci.save(update_fields=["reserved_stock"])
```

If two SROs referencing the same catalogue item were closed concurrently, one update could overwrite the other. This caused `reserved_stock` to remain artificially high, making the catalogue show less available stock than actually existed — while movements (incoming/outgoing) displayed correctly.

**Fix:** Replaced with an atomic SQL `UPDATE` using Django `F()` expressions and `Case/When` (matching the already-correct implementation in `services/reservation.py`):

```python
CatalogueItem.objects.filter(pk=ci.pk).update(
    reserved_stock=Case(
        When(reserved_stock__gte=qty, then=F("reserved_stock") - qty),
        default=Value(0),
        output_field=IntegerField(),
    )
)
```

**Impact:** Catalogue balances after SRO close are now consistent with movement history. The race condition that caused "phantom reserves" is eliminated.

### 2025-02-25 — Lazy draft creation in SRO form

**File:** `frontend/src/components/SRORequestForm.tsx`

**Problem:** Every time the SRO creation form was opened, an empty `SRODraftSession` was immediately created via `POST /api/sro-draft-sessions/`. If the user navigated away without submitting or cancelling, the empty draft remained in the database permanently.

**Fix:** Draft is now created lazily — only on the first auto-save (when the user has actually added items) or on submit. Added `userTouched` ref to skip the initial effect run with default values. Submit now cancels pending auto-save timers and clears draft refs after share to prevent race conditions.

### 2025-02-25 — Stock reservation at SRO creation (DRAFT stage)

**Files:** `backend/stock_app/services/sro_creation.py`, `sro_transitions.py`, `views.py`

**Problem:** `reserved_stock` was only incremented when an SRO transitioned from DRAFT → APPROVED. Users could not see that stock was "spoken for" until an approver acted, leading to over-ordering.

**Fix:** `reserve_items_for_sro()` is now called immediately when the SRO is created from a draft. The full reservation lifecycle:

| Transition | Action |
|---|---|
| SRO created (DRAFT) | `+qty` reserve |
| DRAFT → APPROVED | no change (already reserved) |
| DRAFT → REJECTED | `-qty` unreserve |
| REJECTED → DRAFT (re-submit) | `+qty` re-reserve |
| APPROVED → CLOSED | `-qty` unreserve + REMOVE movement |
| DELETE (DRAFT/APPROVED) | `-qty` unreserve |

### 2025-02-25 — Catalogue stock column now reflects reservations

**File:** `backend/stock_app/views.py` — `CatalogueRowViewSet.build_catalogue_data()`

**Problem:** The catalogue table (`/api/catalogue-rows/`) displayed `total_stock` without subtracting `reserved_stock`. The `reserved_map` was computed from fresh DB queries but never used — line 539 read from a stale cached ORM object instead.

**Fix:** Changed `reserved = getattr(item, "reserved_stock", 0)` to `reserved = reserved_map.get(item_id, 0)`. The Stock column now shows `total - reserved` (available quantity).

### 2025-02-25 — Total/Reserved/Available tooltips

**Files:** `frontend/src/components/Catalogue.tsx`, `catalogue/CatalogueMobileCard.tsx`, `SRORequestForm.tsx`

**Fix:** Added tooltips showing `Total | Reserved | Available` breakdown:
- Catalogue table: hover over stock cell
- Catalogue mobile card: hover over stock chip
- SRO form: in the autocomplete dropdown and in the added items table (new "Stock" column)
