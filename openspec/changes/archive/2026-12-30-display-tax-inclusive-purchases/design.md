# Design

## Context

In `abot-web`, the Purchases page (`src/pages/PurchasesPage.tsx`) renders `PurchaseStats` (`src/components/PurchaseStats.tsx`) above a list of `PurchaseRecordCard` items (`src/components/PurchaseRecordCard.tsx`), backed by `src/services/purchase-service.ts`. Once `abot-backend` (`include-purchase-tax-in-price`) deploys, `PurchaseRecord.price` and `PurchaseAggregates.total_cost_cents` carry the full tax-inclusive USD cents paid by the buyer, and each `PurchaseRecord` includes a non-nullable `tax_cents: number` field. See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**
- Ensure every monetary summary and breakdown on the Purchases page displays the full tax-inclusive price (`total_cost_cents` and `record.price`), never net seller proceeds (`total_net_cost_cents`).
- Always display `Tax` in the expanded `Purchase Info` card box without breaking mobile or desktop layout across all 11 supported languages (including RTL Arabic).
- Fix the `Discover Fee` row value from `t("always")` to a dedicated localized `"Yes"` string across all 11 locale files.

**Non-Goals:**
- Changing the shop picker modal (`ProductPickerDialog.tsx`), which displays pack names and links without prices.
- Removing `total_net_cost_cents` from the `PurchaseAggregates` / `ProductAggregateStats` TypeScript response interfaces (kept aligned with the backend OpenAPI schema).

## Decisions

### 1. Always render `Tax` above `Gumroad Fee` in `Purchase Info` with `record.tax_cents ?? 0`
- **Choice**: Add an unconditional key-value row for `t("purchases.record.tax")` displaying `formatCurrency(record.tax_cents ?? 0)` inside the **Purchase Info** panel of `PurchaseRecordCard.tsx`, using the exact `flex justify-between gap-4` + `min-w-0 truncate` / `shrink-0` structure used by `Gumroad Fee`.
- **Rationale**:
  - Expand/collapse uses CSS Grid `gridTemplateRows: isExpanded ? "1fr" : "0fr"`, so adding a row animates to its natural height with zero clipping on mobile (`flex-col`) or desktop (`md:grid-cols-2`).
  - On desktop, the left **Product Details** card always has 4 rows, whereas **Purchase Info** typically had `License Key` (~2 rows) + `Gumroad Fee` (1 row); adding `Tax` balances both columns cleanly.
  - Fallback `?? 0` prevents `$NaN` if a cached client or rolling deploy briefly encounters a record missing `tax_cents`.
- **Alternatives considered**:
  - *Hide `Tax` when `tax_cents === 0`*: Rejected per product decision—almost every buyer pays tax and `Tax` should always be visible right alongside `Gumroad Fee`.

### 2. Switch `PurchaseStats` "By Product" breakdown to `total_cost_cents`
- **Choice**: In `PurchaseStats.tsx`, sort `Object.entries(data)` by `statsB.total_cost_cents - statsA.total_cost_cents` (falling back to `record_count` then localized product name) and display `formatCurrency(aggregateStats.total_cost_cents)`.
- **Rationale**: Aligns the per-product breakdown with the top **Total Paid** card (`stats.total_cost_cents`) so the UI exclusively shows full tax-inclusive buyer prices everywhere.

### 3. Add `purchases.record.tax` and `purchases.record.yes` across all 11 locales
- **Choice**: Add `"tax"` and `"yes"` under `purchases.record` in all 11 JSON files in `src/assets/i18n/` (`ar`, `de`, `en`, `es`, `fr`, `hi`, `it`, `ru`, `sr`, `tr`, `zh`), then run `bun run lint` so `scripts/generate-translation-keys.ts` and `scripts/check-translation-usage.ts` update `src/lib/translation-keys.ts` and verify key ordering and parity.
- **Rationale**: Scoping `"yes"` under `purchases.record.yes` keeps purchase card terminology self-contained (rather than coupling to `sponsorship.details.yes` or misusing top-level `"always"` from spontaneous reply frequency).

## Risks / Trade-offs

- **[Frontend deployed before backend]** → Using `record.tax_cents ?? 0` renders `$0.00` safely until `abot-backend` is deployed; deploying `abot-backend` first (our planned sequence) avoids even that window.
- **[Long localized labels on narrow viewports]** → Existing `min-w-0 truncate` on labels and `shrink-0` on currency values prevent horizontal overflow in verbose locales (e.g., German, Russian) and RTL (`ar`).
