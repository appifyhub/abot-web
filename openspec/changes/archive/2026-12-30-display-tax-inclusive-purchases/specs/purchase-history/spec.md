# Spec Delta

## Purpose

Presents a user's purchase history, expanded purchase fee and tax breakdowns, and tax-inclusive aggregate statistics across all supported interface languages on the Purchases page.

## ADDED Requirements

### Requirement: Tax-inclusive purchase totals and product breakdowns
Every monetary purchase figure displayed on the Purchases page—including the top-level total paid, each product row in the expandable product breakdown, and each individual purchase card's price—SHALL display the full tax-inclusive USD amount, and the product breakdown SHALL sort products primarily by their tax-inclusive total descending.

#### Scenario: Viewing per-product breakdown for taxed purchases
- **WHEN** the user expands the breakdowns section on the Purchases page for a product with `total_cost_cents` of `1000` and `total_net_cost_cents` of `673`
- **THEN** the product row MUST display `$10.00` (matching the top-level total paid) and sort by `total_cost_cents` descending before purchase count and product name

### Requirement: Always-visible tax row in expanded purchase details
When a purchase record card is expanded on the Purchases page, the purchase info panel SHALL always render a localized tax row displaying the record's `tax_cents` formatted as USD currency (`$X.XX`), even when `tax_cents` is `0`.

#### Scenario: Expanded purchase with non-zero tax
- **WHEN** the user expands a purchase record with `price` of `1000`, `tax_cents` of `167`, and `gumroad_fee` of `110`
- **THEN** the product details panel MUST display `$10.00` for price and the purchase info panel MUST display localized rows for tax (`$1.67`) and Gumroad fee (`$1.10`)

#### Scenario: Expanded purchase with zero tax
- **WHEN** the user expands a purchase record with `tax_cents` of `0`
- **THEN** the purchase info panel MUST still display the localized tax row with `$0.00`

### Requirement: Localized Discover fee indicator
When a purchase record has `discover_fee_charge` equal to `true`, the expanded purchase info panel SHALL display a localized affirmative `"Yes"` value for the Discover fee row in all supported interface languages rather than frequency copy such as `"Always"`.

#### Scenario: Expanded purchase with Discover fee charged
- **WHEN** the user expands a purchase record with `discover_fee_charge` equal to `true`
- **THEN** the purchase info panel MUST render the localized Discover fee label paired with the localized `"Yes"` value in the active interface language
