---
title: "Create a FooTable"
description: "Step-by-step: make a table that uses the FooTable engine, with the guided setup, the Create Table screen or a file import. Includes how to check the engine and what is different."
---

# Create a FooTable

**FooTable** is the lighter, classic table engine in Ninja Tables. It is a good fit for small tables, and it is the engine that lets you pick the **Semantic UI**, **Bootstrap 4** or **Bootstrap 3** style library. **DataTables** is the recommended choice for new tables, so to get a FooTable you pick it yourself. This page shows every way to do that.

Not sure which engine you need? Read [FooTable or DataTables: Choose an Engine](/guide/creating-tables/choose-table-engine) first. If you keep the default, DataTables, you don't need this page.

## Pick the way that matches your table

| You want to make | Do this |
|---|---|
| A new table you type or paste into | [Create a Default table with FooTable](#create-a-default-table-with-footable) |
| A table from a CSV, Excel or JSON file | [Choose FooTable after you pick the file](#create-a-footable-from-a-file) |
| Your very first table, on a site with no tables | [Use the guided setup](#use-the-guided-setup), which always makes a FooTable |
| A table from WP Posts, WooCommerce, Google Sheets or another source | [Connected tables](#connected-tables) |

## Create a Default table with FooTable

1. Go to **Ninja Tables** and click **Create Table** in the top bar.
2. Under **Start From Scratch**, click **Default Table**. A panel opens on the right.
3. Type a **Table Name**. It's required.
4. Next to **Engine**, near the bottom of the panel, click **FooTable**. The note below reads "Light, and responsive out of the box. Good for small tables."
5. Click **Create Table**.

![Engine choice on the Default table panel](/images/creating-tables/choose-engine/1.-Rendering-Engine-Cards-On-The-Default.webp)

The table opens on the **Table Rows** tab. Add your columns and rows next; the steps are in [Create your first table](/guide/creating-tables/create-your-first-table).

::: warning
You can't change the engine after you create the table. If you pick the wrong one, you have to rebuild the table from an export. See [Move a table to the other engine](/guide/creating-tables/choose-table-engine#move-a-table-to-the-other-engine).
:::

## Create a FooTable from a file

1. Click **Import** in the top bar, or choose **Upload a File** on the **Create Table** screen.
2. Choose your CSV, Excel or JSON file.
3. Next to **Engine**, pick **FooTable**.
4. Finish the import.

A **Drag & Drop Table** file has no engine choice, because Drag & Drop tables use their own builder. Full steps are in [Import a CSV, Excel or JSON file](/guide/import-export/import-table-data-from-a-csv).

## Use the guided setup

On a site with no tables, the guided setup creates your first table for you, and a table made with the **Start blank** card is always a **FooTable**, even though the **Create Table** screen defaults to DataTables. That card has no engine choice. See [Guided Setup and Quick Start](/guide/getting-started/onboarding-setup-guide).

If you want a DataTables table instead, click **Skip setup** and use the **Create Table** screen.

## Connected tables

Tables that read their rows from another place, such as WP Posts, WooCommerce, Fluent Forms or a SQL query, have the same **Engine** choice in their panel. Pick **FooTable** before you click **Create Table**.

**Google Sheets** (Pro) and **Remote CSV / JSON** (Pro) only show the choice when your Pro version supports synced copies. If it doesn't, the table reads the source live and uses FooTable.

## Check which engine a table uses

- Open the table, go to **Table Configuration** and look at **Table engine**. It says "Drawn by the FooTable engine."
- On the [Tables list](/guide/table-management/tables-list), the **Engine** column shows the engine of every table, and the engine filter lists only FooTable or only DataTables tables.

## What is different on a FooTable

You build, fill and publish a FooTable exactly like any other table. These options differ:

- **Style library.** In **Table Design** › **Styling** › **Style**, a FooTable starts with the **Style Library** choice: **Semantic UI**, **Bootstrap 4** or **Bootstrap 3**. DataTables tables have no library choice. See [Rows & Borders](/guide/styling-design/table-rows-borders).
- **Borders.** FooTable has **Hide Horizontal Borders** and **Hide Vertical Borders** switches in **Style**.
- **Mobile view.** In the small-screen layout settings, a ticked screen size on FooTable means that size only, not that size and everything narrower. See [Stackable table](/guide/responsive-design/stackable-table).
- **Custom CSS.** The selector for your CSS is `#footable_parent_<ID>`, where `<ID>` is the table's ID. See [Custom CSS & JS](/guide/table-management/table-styling-css-selector).
- **Large tables.** The whole table loads in the browser, so FooTable suits small tables best. For thousands of rows, choose DataTables.

## Common questions

::: faq
== I can't find where to choose FooTable.
On the **Create Table** screen, open a panel and look for **Engine** near the bottom. Drag & Drop tables have no engine choice.
== My first table came out as FooTable and I wanted DataTables.
The guided setup always creates a FooTable. A table can't change engine afterwards. Create the table again from the **Create Table** screen, or rebuild it from an export. See [Choose an Engine](/guide/creating-tables/choose-table-engine).
== Does the Style Library choice show for every table?
No. It only shows for FooTable tables. If you don't see it, the table uses DataTables. Check **Table Configuration** › **Table engine**.
== Can I turn a FooTable into a DataTables table?
Not directly, because every table keeps its engine. Create the table again with DataTables, or move its rows with an export. See [Move a table to the other engine](/guide/creating-tables/choose-table-engine#move-a-table-to-the-other-engine).
:::

## Related

- [FooTable or DataTables: Choose an Engine](/guide/creating-tables/choose-table-engine)
- [Create your first table](/guide/creating-tables/create-your-first-table)
- [All table types at a glance](/guide/creating-tables/table-types-overview)
- [Engine, Rendering & Caching](/guide/table-settings/table-rendering-settings)
