# Commercial Invoice & Cross-Border Customs Checklist (DHL / FedEx / Shopify / FBA / BOL / COO)

Practical, field-tested customs documentation checklist, bad-vs-good item description examples, Incoterms® 2020 cheat sheet, freight Bill of Lading & Certificate of Origin checks, and carrier submission playbooks for international shippers, Shopify merchants, Amazon FBA sellers, and small exporters.

> **Free Browser-Only Workbench (7 Tools, $0, Zero Uploads)**: Run 12-point hold checks in real time and export clean single-page vector PDFs strictly inside your browser (no signup, no watermarks, shared `localStorage` draft across all 7 tools) at **[commercialinvoicepdf.com](https://commercialinvoicepdf.com/)**.

---

## Why Parcels & Freight Get Held in Customs

Most DHL Express, FedEx International Priority, UPS, and ocean/LTL holds happen for predictable paperwork mismatches—not because the product itself is prohibited:

1. **Vague line-item text** (`"Gift"`, `"Sample"`, `"Parts"`, `"Accessories"`, `"Goods"`, `"Cargo"`).
2. **Missing 6–10 digit HS tariff code or Country of Origin** per line item.
3. **Splitting the signature block onto a trailing orphan page** (common in thermal/built-in ecommerce PDF prints).
4. **Declaring `$0` on warranty replacements, free samples, or FBA restocks** without a truthful fair-market or manufacturing cost value.
5. **Impossible parcel math or party mistakes** (missing currency, `Gross Weight < Net Weight`, listing Amazon as Importer of Record, or mismatched totals across Invoice / Packing List / BOL / COO).

---

## 0. Complete 7-Tool Export Workbench Matrix

All seven generators below share one local browser draft so you enter shipper, consignee, HS codes, and carton weights once:

| Export Document | Use Case | Free Browser Tool |
|---|---|---|
| **Commercial Invoice** | Official B2B/D2C export sale valuation & customs declaration (DHL/FedEx/UPS) | [commercialinvoicepdf.com/](https://commercialinvoicepdf.com/) |
| **Proforma Invoice** | Pre-shipment quote, T/T deposit terms, SWIFT/IBAN bank instructions | [/proforma-invoice/](https://commercialinvoicepdf.com/proforma-invoice/) |
| **Packing List / Packing Slip** | Price-free box counts, carton marks, `L×W×H` → `CBM`, net/gross weight | [/packing-list/](https://commercialinvoicepdf.com/packing-list/) |
| **Amazon FBA Commercial Invoice** | DDP warehouse restocks with FBA Shipment ID, Reference ID & IOR validation | [/amazon-fba-commercial-invoice/](https://commercialinvoicepdf.com/amazon-fba-commercial-invoice/) |
| **Customs Invoice** | Border declaration for courier/postal parcels, samples & warranty repairs | [/customs-invoice-generator/](https://commercialinvoicepdf.com/customs-invoice-generator/) |
| **Bill of Lading (BOL)** | Straight non-negotiable ocean/LTL/FTL transport receipt (SCAC, Seal, CBM) | [/bill-of-lading-generator/](https://commercialinvoicepdf.com/bill-of-lading-generator/) |
| **Certificate of Origin (COO)** | Origin criterion (`WO`/`WP`/`PSR`/`PE`), sworn declaration & chamber stamp block | [/certificate-of-origin-generator/](https://commercialinvoicepdf.com/certificate-of-origin-generator/) |

Printable reference template guides: [Commercial Invoice Template](https://commercialinvoicepdf.com/commercial-invoice-template/) · [Packing List Template](https://commercialinvoicepdf.com/packing-list-template/).

---

## 1. Quick Templates Included in This Repo

- **[12-Point Commercial Invoice Pre-Flight Checklist](templates/dhl-fedex-preflight-checklist.md)** — Printable `- [ ]` checklist covering descriptions, HS codes, tax IDs, weights, Incoterms, and Page-1 declaration.
- **[Amazon FBA, BOL & COO Pre-Flight Checklist](templates/fba-bol-coo-preflight-checklist.md)** — 18-item `- [ ]` checklist covering DDP/IOR rules, ocean/LTL freight custody fields, and Certificate of Origin consistency.
- **[Sample Line-Items CSV](templates/commercial-invoice-line-items-sample.csv)** — 5 clean reference SKUs formatted with material, use, HS codes, origin, and net/gross weights.
- **[Sample FBA / BOL / COO Multi-Document CSV](templates/fba-bol-coo-shipment-sample.csv)** — 5 reconciled SKUs linking FBA Shipment/Reference IDs, origin criterion (`WO`/`WP`/`PSR`), carton dimensions, `CBM`, and net/gross kg.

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
| **DDP** | Delivered Duty Paid | Shipper | **Shipper** (collected at checkout or absorbed) | High-conversion ecommerce & **mandatory for Amazon FBA** |
| **EXW** | Ex Works | Buyer | Buyer | Factory pickup (buyer arranges pickup and export clearance) |
| **FCA** | Free Carrier | Buyer (after handover) | Buyer | B2B freight handed to buyer's forwarder at origin |
| **FOB** | Free on Board | Buyer (main ocean freight) | Buyer | Sea freight once goods load onto the vessel at origin port |
| **CIF** | Cost, Insurance & Freight | Shipper (to destination port) | Buyer | Ocean shipments where seller insures freight to arrival port |

Always append a **named place** (e.g., `DAP Austin, TX, USA` or `DDP Ontario, CA, USA`).

---

## 4. Carrier & Platform Playbooks

### DHL Express (Paperless Trade / PLT)
- When DHL flags vague text or missing proof of value, contact **Customs Brokerage** with your AWB number and request the exact line-item rejection note—do not re-upload the identical PDF repeatedly.
- Include `Gross >= Net` weight on every row and declare exporter Tax ID / EORI when shipping B2B.

### FedEx International Priority (ETD)
- Enable **FedEx Electronic Trade Documents (ETD)** so customs receives the PDF digitally before arrival while attaching **3 signed backup copies** in an outer clear pouch.
- When clearing a missing-invoice hold manually, put your AWB/tracking number in the email subject when sending the corrected PDF to clearance support.

### Shopify International Printouts
- Built-in packing slips omit HS codes, origin, Incoterms, and signed customs declarations—and long product titles often push the signature line onto an orphan Page 2. Trim line descriptions to *what + material + use* or export a dedicated single-page US Letter / A4 PDF before attaching to your pouch.

### Warranty Replacements, Samples & Gifts
- Never leave customs value at `$0`. State truthful manufacturing/fair-market value and note `"Value for customs purposes only — No financial transaction / Not for resale"`.

---

## 5. Amazon FBA (DDP / IOR), Bill of Lading (BOL) & Certificate of Origin (COO) Checks

Full printable checkboxes are in [templates/fba-bol-coo-preflight-checklist.md](templates/fba-bol-coo-preflight-checklist.md).

### Amazon FBA Commercial Invoice (DDP / IOR)
- **Never list Amazon as Importer of Record (IOR)** or use Amazon's tax ID; list your own US/EU/UK entity (EIN/EORI) or appointed customs broker, and put the fulfillment center (e.g., `ONT8`) strictly under `Ship To`.
- **Always ship `DDP`** (fulfillment docks reject freight-collect or unpaid-duty parcels).
- **Include both `FBA Shipment ID` and `Amazon Reference ID`** in the metadata header so receiving docks match cartons immediately.
- **Declare truthful manufacturing / landed cost** (never retail MSRP and never fake `$0.00`).

### Bill of Lading (BOL)
- Verify **`BOL #`**, **Carrier Name + 2–4 letter `SCAC`**, **Transport Mode** (Ocean/LTL/FTL/Air), and **Freight Terms** (`Prepaid`, `Collect`, or `3rd Party`).
- Fill **`POL` / `POD`**, **Vessel/Voyage or Trailer ID**, and for FCL ocean moves include **Container # + Seal #**.
- Reconcile total cartons, **`Gross Weight >= Net Weight > 0`**, and **`CBM`** (`(L×W×H cm / 1,000,000) × Cartons`) against your Packing List.
- **Straight vs. Negotiable Original**: Free templates output a **Straight Non-Negotiable BOL** for direct consignments and dispatch copies; if a Letter of Credit requires a negotiable *To-Order Original Ocean BOL*, obtain the carrier's security-printed original.

### Certificate of Origin (COO)
- Cross-reference the exact **Commercial Invoice #**, legal shipper/consignee names, Tax IDs/EORI, 6–10 digit **HS codes**, and total gross weight.
- Mark the correct **Origin Criterion** per line: **`WO`** (Wholly Obtained), **`WP`** (Wholly Produced), **`PSR`** (Product-Specific Rule / Substantial Transformation), or **`PE`** (Preferential FTA Originating).
- Enter the **actual producer / factory** if different from the exporter. Confirm destination rules whenever official **Chamber of Commerce stamping, eCO, notary legalization, or consular endorsement** is required.

---

## Related Open Web Workbench

Full disclosure: this checklist repository is maintained alongside **[commercialinvoicepdf.com](https://commercialinvoicepdf.com/)**—a free, zero-login browser workbench covering all 7 export documents:
- **Commercial Invoice Generator** (`https://commercialinvoicepdf.com/`)
- **Proforma Invoice Generator** (`https://commercialinvoicepdf.com/proforma-invoice/`)
- **Packing List / Packing Slip Generator** (`https://commercialinvoicepdf.com/packing-list/`)
- **Amazon FBA Commercial Invoice Generator** (`https://commercialinvoicepdf.com/amazon-fba-commercial-invoice/`)
- **Customs Invoice Generator** (`https://commercialinvoicepdf.com/customs-invoice-generator/`)
- **Bill of Lading Generator (BOL)** (`https://commercialinvoicepdf.com/bill-of-lading-generator/`)
- **Certificate of Origin Generator (COO)** (`https://commercialinvoicepdf.com/certificate-of-origin-generator/`)

Contributions, destination-country tax formatting PRs, and edge-case customs checklist improvements are welcome via Issues or Pull Requests.

Licensed under [MIT](LICENSE).
