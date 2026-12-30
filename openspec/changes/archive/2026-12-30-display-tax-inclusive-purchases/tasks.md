# Tasks

## 1. Service Types and Internationalization

- [x] 1.1 Update `PurchaseRecord` in `src/services/purchase-service.ts` to add `tax_cents: number`.
- [x] 1.2 Add `purchases.record.tax` and `purchases.record.yes` translations across all 11 locale JSON files in `src/assets/i18n/` (`ar.json`, `de.json`, `en.json`, `es.json`, `fr.json`, `hi.json`, `it.json`, `ru.json`, `sr.json`, `tr.json`, `zh.json`).

## 2. Purchase Card and Statistics UI

- [x] 2.1 Update `src/components/PurchaseRecordCard.tsx` to always render the localized `Tax` row (`formatCurrency(record.tax_cents ?? 0)`) inside the expanded `Purchase Info` section and replace `{t("always")}` on the `Discover Fee` row with `{t("purchases.record.yes")}`.
- [x] 2.2 Update `src/components/PurchaseStats.tsx` to sort and display `total_cost_cents` instead of `total_net_cost_cents` in the expandable `By Product` breakdown.

## 3. Linting and Build Verification

- [x] 3.1 Run `bun run lint` from the `abot-web` root to regenerate `src/lib/translation-keys.ts` and pass i18n parity/usage, ESLint, Stylelint, and Tailwind spacing checks.
- [x] 3.2 Run `bun run rebuild` from the `abot-web` root to verify strict TypeScript compilation and Vite production bundle build, and visually verify expanded purchase cards and product breakdowns across mobile/desktop and light/dark/RTL views.
