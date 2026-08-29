# ZSALES_ALV_REPORT
 
A simple, single-list **ALV report** showing a Sales Order overview. No
drill-downs — just a clean, sortable/filterable grid of sales orders.
 
## What it shows
 
| Column | Source | Notes |
|---|---|---|
| Sales Order | `VBAK-VBELN` | |
| Customer No. | `VBAK-KUNNR` | |
| Customer Name | `KNA1-NAME1` | looked up via customer number |
| Order Date | `VBAK-AUDAT` | |
| Net Value | `VBAK-NETWR` | column total shown at the bottom (`do_sum = 'X'`) |
| Currency | `VBAK-WAERK` | tied to Net Value column so amounts display with the right currency symbol |
 
## Selection screen fields
 
- `S_VBELN` – Sales Order number
- `S_KUNNR` – Customer number
- `S_AUDAT` – Order date (defaults to last 30 days)
- `S_VKORG` – Sales Organization
## How it works
 
1. **`fetch_sales_data`** — selects `VBAK` by the given filters, then selects `KNA1` (`FOR ALL ENTRIES`) to get customer names, and combines them into `gt_sales`.
2. **`build_fieldcat`** — manually builds the ALV field catalog (column labels, currency linkage, sum flag).
3. **`display_alv`** — calls `REUSE_ALV_GRID_DISPLAY` with zebra striping and auto column-width enabled.
No interactive drill-down logic (`AT LINE-SELECTION` / hotspot user-commands) is included — this is intentionally a flat, one-screen report.
 
## Installation
 
1. Go to `SE38` (or `SE80`).
2. Create a new **Executable Program** named `ZSALES_ALV_REPORT`.
3. Paste in the code.
4. Go to **Text Elements** (`Goto → Text Elements`) and add:
   - Text symbol `001` = `Selection Criteria`
5. Activate (`Ctrl+F3`).
6. Run (`F8`).
## Known limitations / possible extensions
 
- **No authority check** — add `AUTHORITY-CHECK` on `V_VBAK_VKO` (sales org) before displaying data if this goes to production.
- **No drill-down** — if you later want to click a sales order to see its line items (`VBAP`), that needs `AT LINE-SELECTION` or a hotspot field + `i_callback_user_command`, similar to the PO report built earlier in this project.
- **`FOR ALL ENTRIES` guard** — `lt_vbak IS INITIAL` is checked before the `KNA1` select, which is correct and necessary (an empty driver table would otherwise select the entire `KNA1` table).
- **No export/print options configured** — `REUSE_ALV_GRID_DISPLAY` already supports Excel export and print out of the box via its standard toolbar, so no extra code needed for that.
## File
- `ZSALES_ALV_REPORT.abap` — full report source code
