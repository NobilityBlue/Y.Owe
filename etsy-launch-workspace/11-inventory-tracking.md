# 11 — Inventory Tracking Structure

A simple system sized for a five-product launch. Use the companion spreadsheet
`11a-inventory-tracker-template.csv` (opens in Excel, Numbers, or Google Sheets).

---

## SKU system

| SKU | Product | Price |
|---|---|---|
| NBA-AMARA-01 | Amara — Angel of Grace (individual) | $225 |
| NBA-AMANI-01 | Amani — Angel of Peace (individual) | $225 |
| NBA-AMARA-BNDL-01 | Amara Signature Gift Bundle | $249 |
| NBA-AMANI-BNDL-01 | Amani Signature Gift Bundle | $249 |
| NBA-TWIN-01 | Grace & Peace Twin Set | $425 |

Component SKUs (for anything used inside sellable products):

| SKU | Component |
|---|---|
| NBA-C-AMARA | Amara angel unit (raw stock) |
| NBA-C-AMANI | Amani angel unit (raw stock) |
| NBA-C-BOX-STD | Individual presentation box |
| NBA-C-BOX-BNDL | Bundle presentation box |
| NBA-C-BOX-TWIN | Twin set presentation box [confirm: one box or two] |
| NBA-C-CARD-GIFT | Gift message card stock |
| NBA-C-[ITEM] | [One SKU per confirmed bundle item — add when bundle contents are final] |

Enter each sellable SKU in the listing's SKU field on Etsy so orders arrive pre-labeled.

---

## The critical rule: shared components

Amara stock is consumed by **three** listings (individual, bundle, twin set); Amani likewise.
Etsy tracks each listing's quantity independently — it will not know that selling a Twin Set
consumed one Amara and one Amani.

**Working rule:** after every sale, subtract components in the tracker, then recalculate and
manually update the *quantity available* on every Etsy listing that shares those components.

Sale → component deduction:

| Sale of | Deduct |
|---|---|
| NBA-AMARA-01 | 1 × Amara unit, 1 × individual box, 1 × gift card stock |
| NBA-AMANI-01 | 1 × Amani unit, 1 × individual box, 1 × gift card stock |
| NBA-AMARA-BNDL-01 | 1 × Amara unit, 1 × bundle box, 1 × gift card stock, 1 × each bundle item |
| NBA-AMANI-BNDL-01 | 1 × Amani unit, 1 × bundle box, 1 × gift card stock, 1 × each bundle item |
| NBA-TWIN-01 | 1 × Amara unit, 1 × Amani unit, twin packaging, 1 × gift card stock |

Listing quantity formula (recalculate after every sale):

- Amara individual listing qty = min(Amara units, individual boxes) − safety reserve
- Amani individual listing qty = min(Amani units, individual boxes) − safety reserve
- Amara bundle listing qty = min(Amara units, bundle boxes, each bundle item) − safety reserve
- Amani bundle listing qty = min(Amani units, bundle boxes, each bundle item) − safety reserve
- Twin set listing qty = min(Amara units, Amani units, twin packaging) − safety reserve

Safety reserve: hold back [SAFETY RESERVE QUANTITY — owner to set, e.g., 1–2 units] per angel to cover damage or replacement needs.

---

## Spreadsheet tabs (mirrored in the CSV template)

**Tab 1 — Stock on hand** (one row per component SKU):
`SKU | Component | Qty on hand | Reorder point | Reorder lead time | Supplier/source | Last counted | Notes`

**Tab 2 — Sales log** (one row per Etsy order):
`Date | Etsy order # | Listing SKU | Qty | Gift message? (Y/N) | Ship-to state/country | Components deducted (Y/N) | Etsy qtys updated (Y/N) | Shipped date | Delivered date | Thank-you sent (Y/N)`

**Tab 3 — Restock log**:
`Date | Component SKU | Qty received | Cost | Source | Notes`

---

## Weekly routine (15 minutes)

1. Physically count angel units and boxes; correct Tab 1 to match reality.
2. Recalculate the five listing quantities; update Etsy if any changed.
3. Check each component against its reorder point; reorder anything at or below it.
4. Confirm every order in Tab 2 has all its checkboxes marked Y.

Placeholders to set from file 13: starting quantities, reorder points, and lead times.
