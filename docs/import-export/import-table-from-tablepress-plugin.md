---
title: "Import Table from TablePress Plugin"
description: "Move tables from TablePress or Data Tables Generator by Supsystic into Ninja Tables, one at a time or all at once, from the Import screen."
---

# Import Table from TablePress Plugin

If you've built tables with **TablePress** or **Data Tables Generator by Supsystic**, you can bring them into Ninja Tables without exporting files. The **Import from Another Plugin** card on the Import screen finds them, and you can import one table or many at once. Your original tables stay untouched.

## Before you start

The other plugin must be installed and active on the same site, with at least one table in it. Ninja Tables only looks for those plugins' tables when it detects them.

<!-- TODO(screenshot): import-table-from-tablepress-plugin-1
  screen: TablePress › All Tables
  table: -
  state: TablePress table list with at least one table
  highlight: -
  view: admin
  alt: TablePress table list with a table ready to import
  blocked: TablePress is not installed on the demo site
-->

## Import your tables

1. In Ninja Tables, click **Import** in the top bar.
2. Find the **Import from Another Plugin** card on the right. It lists each plugin it found, with the number of tables and how many you already imported.
3. Click **Import tables** next to the plugin. A panel opens with its tables. Use the search box or the filters to find the ones you need.
4. Pick the **Engine** for the new tables: **DataTables** or **FooTable**. You can't change it later, see [choose an engine](/guide/creating-tables/choose-table-engine).
5. Click **Import** next to one table, or tick several and use the import button at the bottom of the panel.
6. When a table is done, it shows an **Imported** badge. Click **View** to open it in Ninja Tables.

<!-- TODO(screenshot): import-table-from-tablepress-plugin-2
  screen: Ninja Tables › Import › Import from another plugin
  table: -
  state: Card showing the Detected badge, a TablePress table and its Import button
  highlight: Import button
  view: admin
  alt: Import from another plugin card listing a TablePress table
  blocked: TablePress is not installed on the demo site
-->

Tables you imported before keep the **Imported** badge. To import one again as a new table, open its **⋮** menu and click **Import as new table**. If a table shows **Failed**, click **Retry**.

If no supported plugin is active, the card says **No other table plugin was found on this site**.

## After importing

The imported table is a normal Ninja Tables table with its own columns and rows. Its name is the original name followed by "(Imported From Table Press)", or "(Imported From Supsystic Table)" for Supsystic tables. You can rename it in its [table details](/guide/table-management/table-title-description-settings).

- The table's first row becomes the column names. If a TablePress table has its header row turned off, the columns are named **Ninja Column 1**, **Ninja Column 2** and so on.
- Rows that have a different number of cells than the header row are skipped.
- The table description is set to "Temporary table description" until you change it.
- It doesn't stay linked to the original, so changes in TablePress won't carry over.

Style the table in [Table Design](/guide/styling-design/table-style-settings), then replace the old plugin's shortcode on your pages with the Ninja Tables shortcode from the [Tables list](/guide/table-management/tables-list).
