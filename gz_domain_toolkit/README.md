# Domain Toolkit

Build, debug and reuse Odoo domains, custom filters and filter domains — without turning on developer mode.

**Odoo 20.0 · Community · OPL-1 (paid)**

[Buy on the Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_domain_toolkit)

![Banner](images/banner.png)

## The problem

A custom filter returns no rows, and the standard domain editor does not tell you which condition is at fault. The code view of a filter domain stays behind developer mode.

## What this module does

Domain Toolkit adds a small toolbar on top of Odoo's standard domain editor, everywhere it is used: the Custom Filter dialog, automation rules, server actions, record rules, user-defined filters, and any domain field. The visual editor itself does not change.

Tested features:

- **Code view without developer mode.** Switch between Visual and Code. The code is indented one condition per line. Syntax errors are explained as you type. Press Ctrl+Enter to apply. Dynamic values such as `uid`, `context_today()` and `relativedelta` are kept as written.
- **Undo / Redo.** Up to 50 steps, whether the change was made in the visual editor, the code view, a template, or by drag and drop.
- **Copy / Paste.** Copy a domain from one editor and paste it into another. A pasted domain is checked before it is applied.
- **Domain templates.** Save the current domain as a named template for its model, private or shared with all users, and apply it in one click. Manage templates in **Settings › Technical › User Interface › Domain Templates** (developer mode).
- **Analysis.** A plain-language summary, the total, the number of records each top-level condition matches on its own, and how many records it filters out or adds. Counts use the current user's access rights, capped at 10,000 per query, for up to 15 top-level conditions.
- **"Why 0 results?"** When an AND domain matches nothing, the conditions causing it are highlighted, with how many records you would get without each one.
- **Drag and drop, remove, preview.** Reorder or remove top-level conditions from the analysis list. The first matching records are shown inline.
- **Translations.** English and Simplified Chinese (`zh_CN`), plus a `.pot` file. In read-only domains only safe tools are shown: code view, copy and analysis.

![Analysis panel](images/screenshot_1_analysis.png)

![Code view](images/screenshot_2_code_view.png)

![Templates](images/screenshot_3_templates.png)

![Zero-result diagnosis](images/screenshot_4_zero_results.png)

![Simplified Chinese interface](images/screenshot_5_zh_cn.png)

## Installation

This is a paid Odoo module. Purchase it on the [Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_domain_toolkit), then install it on Odoo.sh or an on-premise database:

1. After purchasing and downloading the module from the Odoo Apps Store, place it on your addons path (or in your Odoo.sh repository).
2. Restart Odoo if you are on-premise, update the Apps list, and install **Domain Toolkit**.
3. There is no configuration step. Open any Custom Filter or other domain editor; the toolbar appears above the standard editor.

It depends only on `web`.

Odoo Online (SaaS) does not allow third-party modules, so it cannot be installed there.

## Compatibility

- Tested on **Odoo 20.0 Community**.
- **Enterprise has not been tested.**
- Multi-company set-ups have not been tested.

The module extends the standard `DomainSelector` component. It does not replace any Odoo widget. Domains are saved exactly as before.

Covered by Python tests, an end-to-end browser tour and 17 Hoot unit tests. Odoo's own domain editor test suites also pass with the module installed.

## License and support

Licensed under **OPL-1**. The code is paid; please buy it from the [Odoo Apps Store page](https://apps.odoo.com/apps/modules/20.0/gz_domain_toolkit) rather than copying it.

Questions or bugs: zhgairdrop@gmail.com. Purchases include bug fixes for Odoo 20.0.

Author: Jack Zheng
