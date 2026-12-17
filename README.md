# Commercial Invoice & Cross-Border Customs Checklist (DHL / FedEx / Shopify)

Practical, field-tested customs documentation checklist, bad-vs-good item description examples, Incoterms® 2020 cheat sheet, and carrier submission playbooks for international shippers, Shopify merchants, and small exporters.

> **Free Browser-Only Tool**: If you want an interactive workbench that checks all 12 hold triggers in real time and exports a single-page vector **Commercial Invoice**, **Proforma Invoice**, or **Packing List** PDF (100% client-side, no signup, no server uploads), try **[commercialinvoicepdf.com](https://commercialinvoicepdf.com/)**.

---

## Why Parcels Get Held in Customs

Most DHL Express, FedEx International Priority, and UPS international holds happen for predictable paperwork mismatches—not because the product itself is prohibited:

1. **Vague line-item text** (`"Gift"`, `"Sample"`, `"Parts"`, `"Accessories"`, `"Goods"`).
2. **Missing 6-digit HS tariff code or Country of Origin** per line item.
3. **Splitting the signature block onto a trailing orphan page** (common in thermal/built-in ecommerce PDF prints).
4. **Declaring `$0` on warranty replacements or free samples** without a fair-market-value customs statement.
5. **Impossible parcel math** (missing currency, `Gross Weight < Net Weight`, or invoice totals conflicting with payment receipts).

---

## 1. Quick Templates Included in This Repo

- **[12-Point Pre-Flight Checklist](templates/dhl-fedex-preflight-checklist.md)** — Printable `- [ ]` checklist covering descriptions, HS codes, tax IDs, weights, Incoterms, and Page-1 declaration.
- **[Sample Line-Items CSV](templates/commercial-invoice-line-items-sample.csv)** — 5 clean reference SKUs formatted with material, use, HS codes, origin, and net/gross weights.

---

## 2. Bad vs. Compliant Item Descriptions (10 Real Examples)

Use the customs formula: **What it is + Material + Intended Use**.

| Rejection Risk (Avoid) | Customs-Ready Description (Use) | Typical HS Prefix |
|---|---|---|
| `Gift` / `Present` | `100% combed cotton knit men's crew-neck t-shirt (unbranded)` | `6109.10` |
| `Sample` | `Pre-production molded silicone watch strap sample (no commercial sale)` | `9113.90` |
| `Parts` / `Spare parts` | `Machined 6061 aluminum mounting bracket for industrial studio rack` | `7616.99` |
| `Electronics` | `Assembled 5V USB-C lithium-ion power module PCB for handheld scanner` | `8504.40` |
| `Accessories` | `Braided nylon USB-C to USB-C shielded data cable for POS terminal` | `8544.42` |
| `Clothing` / `Apparel` | `Women's woven polyester lined rain jacket for outdoor wear` | `6202.40` |
| `Tools` / `Hardware` | `Drop-forged chrome-vanadium steel hex wrench set for bicycle maintenance` | `8204.11` |
| `Cosmetics` | `Botanical glycerin hand cream in 50ml aluminum tube for personal skincare` | `3304.99` |
| `Supplies` | `Die-cut thermal direct adhesive shipping labels (4x6 inch, 500/roll)` | `4821.10` |
| `Test item` / `Repair` | `Returned aluminum industrial pressure sensor for warranty calibration` | `9026.20` |

---

## 3. Incoterms® 2020 Quick Reference for Courier Parcels

| Code | Name | Who Pays Freight | Who Pays Destination Duties & Import VAT | Best For |
|---|---|---|---|---|
| **DAP** | Delivered at Place | Shipper (billed to consignee or included) | **Buyer / Consignee** upon delivery | Standard D2C / B2B courier shipments where buyer handles local taxes |
| **DDP** | Delivered Duty Paid | Shipper | **Shipper** (collected at checkout or absorbed) | High-conversion ecommerce where you never want buyers hit with COD duty bills |
| **EXW** | Ex Works | Buyer | Buyer | Factory pickup (buyer arranges pickup and export clearance) |
| **FCA** | Free Carrier | Buyer (after handover) | Buyer | B2B freight handed to buyer's forwarder at origin |
| **FOB** | Free on Board | Buyer (main ocean freight) | Buyer | Sea freight once goods load onto the vessel at origin port |
| **CIF** | Cost, Insurance & Freight | Shipper (to destination port) | Buyer | Ocean shipments where seller insures freight to arrival port |

Always append a **named place** (e.g., `DAP Austin, TX, USA` or `DDP Manchester, UK`).

---

## 4. Carrier & Platform Playbooks

### DHL Express (Paperless Trade / PLT)
- When DHL flags vague text or missing proof of value, contact **Customs Brokerage** with your AWB number and request the exact line-item rejection note—do not re-upload the identical PDF repeatedly.
- Include `Gross >= Net` weight on every row and declare exporter Tax ID / EORI when shipping B2B.

### FedEx International Priority (ETD)
- Enable **FedEx Electronic Trade Documents (ETD)** so customs receives the PDF digitally before arrival while attaching **3 signed backup copies** in an outer clear pouch.
- When clearing a missing-invoice hold manually, attach a clean single-file PDF Commercial Invoice with your **AWB / Tracking Number in the email subject line** to **`paperwork@fedex.com`** (or upload directly inside your FedEx clearance portal).

### Shopify International Labels Splitting Signature onto Page 2
- Built-in storefront order slips frequently overflow onto a trailing page and cut off the declaration signature box.
- Trim line-item text down to customs essentials (*what + material + use*, 1–2 lines) and export a **single-page US Letter or A4 Commercial Invoice PDF** directly.

### EU IOSS, UK VAT & Zero-Dollar Replacements
- For **EU shipments <= EUR 150**, include your **IOSS number** on the invoice header if VAT was collected at checkout so carriers do not double-charge the buyer.
- For **UK shipments**, carry your **GB EORI** (and UK VAT registration number where applicable).
- Never enter **`$0.00`** on warranties or free samples: declare fair manufacturing/market value and note `"Value for customs purposes only — No financial transaction / Not for resale"`.

---

## Related Open Web Workbench

Full disclosure: this checklist repository is maintained alongside **[commercialinvoicepdf.com](https://commercialinvoicepdf.com/)**—a free, zero-login browser workbench covering:
- **Commercial Invoice Generator** (`https://commercialinvoicepdf.com/`)
- **Proforma Invoice Generator** (`https://commercialinvoicepdf.com/proforma-invoice/`)
- **Packing List Generator** (`https://commercialinvoicepdf.com/packing-list/`)

Contributions, destination-country tax formatting PRs, and edge-case customs checklist improvements are welcome via Issues or Pull Requests.

Licensed under [MIT](LICENSE).
