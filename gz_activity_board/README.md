# Activity Board

All scheduled activities in one menu: My Activities, Team Activities, overdue / today / future counters, tags, bulk done and bulk reschedule.

**Odoo 20.0 · Community · OPL-1 (paid)**

[Buy on the Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_activity_board)

![Banner](images/banner.png)

## The problem

Calls, emails, meetings and to-dos are scheduled on leads, contacts, quotations, tasks, and end up scattered over many documents.

Standard Odoo 20 already has **Settings › Technical › Activities › Activity Overview** (developer mode). That list can show activities from every model, and it includes Done / Today / Tomorrow / Next Week buttons. This module puts a similar board in a normal app menu, with a My Activities / Team Activities split, clickable counters, tags, and roles that do not require developer mode.

## What this module does

Activity Board is built on Odoo's own activities (`mail.activity`). Nothing has to be migrated or re-entered.

Tested features:

- **My Activities and Team Activities.** My Activities shows what is assigned to you. Team Activities shows every activity you are allowed to see, grouped by the person it is assigned to. Both open in list, kanban or calendar view.
- **Clickable counters.** A bar above the list and the kanban shows how many open activities are overdue, due today and due in the future. "Today" is the current day in the time zone of the user looking at the board.
- **Bulk done and reschedule.** From the list view, mark selected open activities as done (optional feedback is posted in each document's chatter), or give them one new due date, or move each one by a number of days (a negative number moves it earlier).
- **Open the source document** in one click. Marking an activity done from the board logs it in the document's chatter, like Odoo's own Mark Done.
- **Completed activities are kept.** In Odoo 20 a completed activity is archived, not deleted. Use the Done filter; the optional Done Date column shows when it was completed.
- **Tags.** Board administrators create tags in **Activity Board › Configuration › Tags**. Users can put existing tags on activities and filter by tag.
- **Roles.** *Activity Board › User* can complete and reschedule only their own activities on the board; colleagues' activities are read-only. *Activity Board › Administrator* can complete, reschedule and edit every activity they can see on the board, and manage tags. Which activities a person sees still follows Odoo's own rules (their own activities, and activities on documents they may read). The board's rules apply to what is done from the board; in the chatter and other Odoo screens, standard rules stay as they are.

![My Activities list](images/screenshot_1_my_list.png)

![Team Activities kanban](images/screenshot_2_team_kanban.png)

![Bulk mark as done](images/screenshot_3_bulk_done_wizard.png)

![Bulk reschedule](images/screenshot_4_reschedule_wizard.png)

![Calendar](images/screenshot_5_calendar.png)

![Done history](images/screenshot_6_done_history.png)

![User looking at team activities](images/screenshot_7_user_team_view.png)

![Permission error](images/screenshot_8_permission_error.png)

## Things to know

- The counters show the totals for the menu you are in. They do not change with other search filters.
- Bulk actions are available from the list view.
- **Not covered by our tests:** multi-company set-ups, and activities assigned to a role instead of a person. Tested with activities on CRM leads and contacts.
- The interface is in English. There is no translation file in this version.

## Installation

This is a paid Odoo module. Purchase it on the [Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/gz_activity_board), then install it on Odoo.sh or an on-premise database:

1. After purchasing and downloading the module from the Odoo Apps Store, place it on your addons path (or in your Odoo.sh repository).
2. Restart Odoo if you are on-premise, update the Apps list, and install **Activity Board**.
3. The admin user gets the Administrator role on installation. Add other users to **Activity Board › User** or **Activity Board › Administrator** as needed.

It depends only on `mail` (Discuss), so it works with any app that uses activities.

Odoo Online (SaaS) does not allow third-party modules, so it cannot be installed there.

## Compatibility

- Tested on **Odoo 20.0 Community** only.
- **Enterprise and multi-company set-ups have not been tested.**

Covered by 31 automated tests (counters, filter domains, grouping, tags, bulk done, bulk reschedule, access rules, open document, views) and a browser run of the main screens with two different users.

## License and support

Licensed under **OPL-1**. The code is paid; please buy it from the [Odoo Apps Store page](https://apps.odoo.com/apps/modules/20.0/gz_activity_board) rather than copying it.

Questions or bugs: zhgairdrop@gmail.com. Purchases include bug fixes for Odoo 20.0.

Author: Jack Zheng
