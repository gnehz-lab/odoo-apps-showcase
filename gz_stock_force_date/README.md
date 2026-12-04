# Stock Force Date

Force a backdated effective date on stock pickings (receipts, deliveries, internal transfers) and on inventory adjustments. Stock moves, valuation and journal entries follow that date.

**Odoo 20.0 · Community · OPL-1 (paid)**

[Buy on the Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_date)

![Banner](images/banner.png)

## The problem

Goods arrive on Friday, the paperwork is entered on Monday. In standard Odoo, validating a transfer stamps it with the moment someone clicks Validate. Stock reports, valuation and accounting entries then sit on the wrong day.

On Odoo 19 and 20, Inventory Administrators can already unlock a *done* transfer and edit **Effective Date**; the stock move date is updated, and valuation is replayed. This module is for a different workflow: a dedicated group sets the date *before* validation, so the moves, valuation and journal entries are created with that date from the start. It also covers inventory adjustments, refuses future dates, checks fiscal lock dates, and writes a reason into the chatter.

## What this module does

A user in the dedicated group enters a **Forced Date** (and optionally a reason) on a draft transfer or on an inventory adjustment. Everything that validation creates uses that date. Leave the field empty and the transfer behaves exactly as in standard Odoo.

Tested features:

- **Receipts, deliveries and internal transfers.** The stock moves, detailed operations (move lines) and the transfer's Effective Date are set to the forced date. The quant's incoming date (`in_date`, used by FIFO/FEFO) uses it too.
- **Stock valuation.** The valuation of the move is dated on the forced date from the start, not corrected afterwards. When a backdated receipt changes the cost of later deliveries (average cost), Odoo's own valuation replay applies; this was tested.
- **Journal entries.** For products with automated (real-time) valuation, the stock valuation journal entry is created with the forced accounting date.
- **Inventory adjustments.** In **Inventory › Operations › Adjustments › Physical Inventory** there is an optional Forced Date column. You can also enter one date in the Apply dialog to cover all selected lines. If both are given, the date in the dialog wins.
- **Own security group.** Only users in **Force Date › Can set a forced date** can see or change the fields. The group implies the Inventory User role and nothing else. Other users can still validate a transfer that already carries a forced date.
- **No dates in the future.** A forced date later than the current time is refused when you enter it and again when you validate.
- **Locked periods.** If the date falls on or before the company's fiscal year lock date or hard lock date, validation is blocked with a clear message. Sale, purchase and tax lock dates do not apply to the stock valuation journal and are not checked.
- **Audit trail.** The date, the reason and the accounting date used are written to the chatter. The forced date is also tracked.

You can set different forced dates on several transfers and validate them together; each one is processed with its own date. A backorder does not inherit the date of the original transfer.

![Forced Date on a receipt](images/screenshot_1_receipt_form.png)

![Effective Date after validation](images/screenshot_2_done_receipt.png)

![Journal entry dated on the forced date](images/screenshot_3_journal_entry.png)

![Physical Inventory Forced Date column](images/screenshot_4_inventory_list.png)

![Apply dialog](images/screenshot_5_adjustment_wizard.png)

![Future date refused](images/screenshot_6_future_date_error.png)

## Things to know

- The accounting date is the calendar day of the forced date in the time zone of the user who validates. Keep user time zones set correctly.
- If a backdated receipt changes the average cost of deliveries that were validated later, Odoo's own valuation replay may post a correction entry. That correction is dated by Odoo, not by this module.
- Manual value changes on a product's cost history are dated by Odoo at the time you make them. This module does not change that.
- **Not covered by our tests:** lot/serial-number valuation, multi-company set-ups, purchase and sales order flows end-to-end, manufacturing and subcontracting. Receipts, deliveries, internal transfers and adjustments on products with FIFO, average cost and standard price are covered.

## Installation

This is a paid Odoo module. Purchase it on the [Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_date), then install it on Odoo.sh or an on-premise database:

1. After purchasing and downloading the module from the Odoo Apps Store, place it on your addons path (or in your Odoo.sh repository).
2. Restart Odoo if you are on-premise, update the Apps list, and install **Stock Force Date**.
3. Add trusted users to the **Force Date › Can set a forced date** group in Settings › Users.

It depends on `stock` and `stock_account` (Inventory and Invoicing).

Odoo Online (SaaS) does not allow third-party modules, so it cannot be installed there.

## Compatibility

- Tested on **Odoo 20.0 Community** only.
- **Enterprise has not been tested.**
- Includes a Simplified Chinese (`zh_CN`) translation of the module's own texts.

Covered by 22 automated tests (receipts, deliveries, transfers, adjustments, valuation, journal entries, lock dates, access rights) and a browser run of the main screens.

Works side by side with [Stock Force Availability](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_availability); the two modules have independent security groups, and we tested them installed together.

## License and support

Licensed under **OPL-1**. The code is paid; please buy it from the [Odoo Apps Store page](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_date) rather than copying it.

Questions or bugs: zhgairdrop@gmail.com. Purchases include bug fixes for Odoo 20.0.

Author: Jack Zheng
