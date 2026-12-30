# Proposal

## Why

The Purchases page currently displays net seller proceeds (`total_net_cost_cents`) instead of the full tax-inclusive buyer amount in the "By Product" breakdown, omits the tax breakdown line (`tax_cents`) from expanded purchase cards, and renders `"Always"` (`t("always")`) instead of `"Yes"` when a Gumroad Discover fee was charged. Every price surface in the UI should show the full tax-inclusive price paid by the buyer and list tax alongside the other purchase deductions.

## What Changes

- **Purchase service types (`src/services/purchase-service.ts`)**:
  - Add `tax_cents: number` to the `PurchaseRecord` interface (matching `abot-backend`'s updated `PurchaseRecord` schema).
- **Purchase record card (`src/components/PurchaseRecordCard.tsx`)**:
  - Always render a localized **Tax** row (`purchases.record.tax`) formatted from `record.tax_cents ?? 0` inside the expanded **Purchase Info** section alongside **Gumroad Fee**.
  - Replace the erroneous `{t("always")}` value on the **Discover Fee** row (`record.discover_fee_charge`) with a localized `"Yes"` label (`purchases.record.yes`).
- **Purchase statistics (`src/components/PurchaseStats.tsx`)**:
  - Switch the **By Product** breakdown from `total_net_cost_cents` to `total_cost_cents` for both row display and descending sort order so every amount shown on the Purchases page reflects the full tax-inclusive price paid.
- **Internationalization (`src/assets/i18n/*.json`, `src/lib/translation-keys.ts`)**:
  - Add `purchases.record.tax` and `purchases.record.yes` across all 11 supported interface languages (`ar`, `de`, `en`, `es`, `fr`, `hi`, `it`, `ru`, `sr`, `tr`, `zh`) and regenerate typed translation keys via `bun run lint`.

## Capabilities

### New Capabilities

- `purchase-history`: Presentation of tax-inclusive purchase prices, per-product gross totals, and expanded purchase info breakdowns (including always-visible tax and localized Discover fee status) on the user Purchases page.

### Modified Capabilities

None.

## Impact

- **Frontend service & components**: `src/services/purchase-service.ts`, `src/components/PurchaseRecordCard.tsx`, `src/components/PurchaseStats.tsx`.
- **Translations**: All 11 locale files in `src/assets/i18n/` and generated `src/lib/translation-keys.ts`.
- **Backend coordination**: Consumes `tax_cents` and tax-inclusive `price` / `total_cost_cents` from `abot-backend` (`include-purchase-tax-in-price`); `record.tax_cents ?? 0` keeps rendering safe even if loaded against a pre-update payload.
