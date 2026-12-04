# Stock Force Availability

Let a dedicated group force availability and reserve missing stock on stock pickings — receipts, deliveries and internal transfers — so a short transfer can be set to Ready, with a full audit trail in the chatter.

**Odoo 20.0 · Community · OPL-1 (paid)**

[Buy on the Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_availability)

![Banner](images/banner.png)

## The problem

The goods may already be on the shelf, but the transfer still shows as not available because the receipt has not been booked yet. In standard Odoo you can already type a **Quantity** higher than what is reserved and then validate; that creates negative stock. This module does not replace that. It adds a **Force Availability** button for a dedicated group, a confirmation dialog, and a chatter note of who forced which quantities.

## Please read before buying

- **Negative stock.** Validating a forced transfer makes the source location negative (example: 3 on hand, deliver 10, forced 7 → stock becomes −7) until the goods are received. If the goods never arrive, your stock figures will be wrong. Keep the group small.
- **Average cost.** If a later receipt comes in at a different cost, Odoo 20 does not re-value the shortage already delivered, so the valuation account and the product valuation differ by (new cost − old cost) × units that were missing. FIFO and standard price stay in line. This is Odoo's own behaviour; the module does not change it.

## What this module does

Tested features:

- **Force Availability button.** On a transfer that is Waiting or Ready and has at least one line short of stock, members of the group see the button next to Reserve. When nothing is short, the button is hidden.
- **Works on** delivery orders, internal transfers, and receipt operations whose source is a stock location. Receipts from a vendor are reserved automatically by Odoo, so they never have a shortage and the button does not appear on them.
- **Confirmation dialog.** For every short line it shows the demand, the quantity already reserved from real stock, and the quantity that will be forced. An optional reason can be typed. The dialog warns that validating can make stock negative. Only the shortage is forced; fully available lines are left alone.
- **Audit trail.** The chatter records the user, the date and time, each forced product and quantity (and how much was reserved from stock), and the reason.
- **Strict permissions.** The group is **Force Availability › Can force availability**. It implies the Inventory User right and nothing else. Nobody gets it by default, not even the administrator. Users outside the group do not see the button, cannot open the dialog, and get an access error if they call the method directly (for example through the external API). Users who can validate transfers can still validate a transfer somebody else has forced.
- **Unreserve and Cancel** release the forced reservation and leave no phantom reservation.
- **Multi-step routes.** Force the step that is short (for example the pick). The next steps become ready through Odoo's own chaining; tested for pick → ship and pick → pack → ship. A line that waits for a previous step cannot be forced.
- **Lots and serial numbers.** The forced quantity is reserved without a lot or serial number, and Odoo asks for them when you validate (tested for a lot and for serial numbers on deliveries). Receipts of tracked products from a stock location were only tested up to Ready.

![Button on a short transfer](images/screenshot_1_form_with_button.png)

![Same transfer, user without the group](images/screenshot_2_no_permission.png)

![Confirmation wizard](images/screenshot_3_wizard.png)

![Chatter audit](images/screenshot_4_forced_chatter.png)

![Negative stock after validation](images/screenshot_5_negative_stock.png)

## Things to know

- **Not covered by our tests:** Odoo Enterprise, multi-company set-ups, manufacturing, subcontracting, dropshipping, packages, batch and wave transfers, the Barcode app, point of sale, and purchase and sales order flows end to end.
- The interface is in English. There is no translation file in this version.

## Installation

This is a paid Odoo module. Purchase it on the [Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_availability), then install it on Odoo.sh or an on-premise database:

1. After purchasing and downloading the module from the Odoo Apps Store, place it on your addons path (or in your Odoo.sh repository).
2. Restart Odoo if you are on-premise, update the Apps list, and install **Stock Force Availability**.
3. Add trusted users to **Force Availability › Can force availability** in Settings › Users. Nobody is in the group by default.

It depends only on `stock`.

Odoo Online (SaaS) does not allow third-party modules, so it cannot be installed there.

## Compatibility

- Tested on **Odoo 20.0 Community** only.
- **Enterprise and multi-company set-ups have not been tested.**

Covered by 43 automated tests (permissions, button visibility, receipts / deliveries / internal transfers, chatter content, partial availability, multi-step routes, lots and serials, valuation with average cost, FIFO and standard price, and installed together with Stock Force Date), plus a browser run with a user inside and a user outside the group. Odoo's own `stock` and `stock_account` tests also pass with the module installed.

Works side by side with [Stock Force Date](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_date); the two modules have independent security groups, and we tested them installed together.

## License and support

Licensed under **OPL-1**. The code is paid; please buy it from the [Odoo Apps Store page](https://apps.odoo.com/apps/modules/20.0/gz_stock_force_availability) rather than copying it.

Questions or bugs: zhgairdrop@gmail.com. Purchases include bug fixes for Odoo 20.0.

Author: Jack Zheng
