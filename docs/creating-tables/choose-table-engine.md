---
title: "FooTable or DataTables: Choose an Engine"
description: "What the FooTable and DataTables engines do differently, which one to pick for a new table, and how to move a table to the other engine."
---

# FooTable or DataTables: Choose an Engine

Every Ninja Tables table is drawn on your site by an **engine**: **FooTable** or **DataTables**. You choose it when you create the table. DataTables is the recommended default and holds up well even for thousands of rows; FooTable is a lighter choice for small tables. This page helps you decide, because **the engine can't be changed after the table is created**.

## The short answer

- **Pick DataTables** (the default) for most tables, especially anything that may grow, or when you'll import a very large CSV or Excel file. It loads one page of rows at a time from the server, so big tables stay fast.
- **Pick FooTable** for small tables, or when you want the Semantic UI or Bootstrap style library. It's light and responsive out of the box, and the engine most older tables use.

If you're not sure, keep DataTables. To make a FooTable, follow [Create a FooTable](/guide/creating-tables/create-a-footable-table).

## How the two engines differ

| | FooTable | DataTables |
|---|---|---|
| Best for | Small tables | Most tables, and large ones (thousands of rows) |
| How rows load | The whole table loads in the browser | Rows are paged on the server |
| Style library (Semantic UI, Bootstrap 4, Bootstrap 3) | ✅ Choose one in **Table Design** › **Styling** › **Style** | Uses its own built-in styles |
| Import very large CSV or Excel files from the Media Library | | ✅ |
| Google Sheets and Remote CSV | Reads the source live, and keeps links and images | Keeps a synced copy that updates on a schedule |
| Custom CSS selector | `#footable_parent_<ID>` | `#ninja_dt_parent_<ID>` |

Both engines support search, sorting, pagination, custom filters and the filtering shortcode attributes.

## Which engine each table type can use

| Table type | Engine choice at creation |
|---|---|
| Default table, Upload a file, Import screen | DataTables or FooTable |
| Fluent Forms entries, FluentCart products | DataTables or FooTable |
| WP Posts/CPTs, Ninja Forms, Gravity Forms, WPForms, Custom SQL query (Pro) | DataTables or FooTable |
| WooCommerce products and reviews (Pro) | DataTables or FooTable |
| Google Sheets (Pro), Remote CSV / JSON (Pro) | DataTables or FooTable when your Pro version supports synced copies, otherwise FooTable |
| Drag & Drop table | Not applicable, it uses its own builder |

## Choose the engine when you create a table

On the [Create a table](/guide/creating-tables/table-types-overview) screen, the panel of each table type has an **Engine** choice near the bottom:

1. Click **DataTables** or **FooTable**.
2. Finish the panel and click **Create Table**.

Ninja Tables remembers your last pick in this browser, so check it each time you create a table.

![Engine choice on the Default table panel](/images/creating-tables/choose-engine/1.-Rendering-Engine-Cards-On-The-Default.webp)

The **Import** screen has the same choice, except for **Drag & Drop Table** files.

## Can I switch later?

No. Every table keeps the engine it was created with. **Table Configuration** › **Table engine** shows which one that is, for example "Drawn by the FooTable engine."

To use the other engine, make the table again. For a connected table, such as WP Posts or WooCommerce, create a new one from the same source and pick the other engine. For a table with its own rows, follow the steps below.

### Move a table to the other engine

To move a Default or uploaded table to the other engine, rebuild it from an export:

1. Open the table and go to **Table Rows** › **Import / Export** › **Export**. Export it as **CSV**. See [Export a table](/guide/import-export/export-ninja-tables-csv-json).
2. Go to **Import** in the top bar, choose **CSV**, pick the other engine and import the file. See [Import a CSV, Excel or JSON file](/guide/import-export/import-table-data-from-a-csv).
3. Set up the columns and **Table Design** of the new table, then replace the old shortcode on your pages with the new one.

## See which engine a table uses

The [Tables list](/guide/table-management/tables-list) has an **Engine** column, and a filter to show only FooTable or only DataTables tables. Inside a table, **Table Configuration** › **Table engine** shows the current engine.

![Tables list with the Engine filter and Engine badges](/images/creating-tables/choose-engine/3.-Tables-List-With-The-Engine-Filter.webp)

## Related

- [Engine, rendering and caching](/guide/table-settings/table-rendering-settings)
- [Google Sheets & CSV auto sync](/guide/data-sources/google-sheets-csv-auto-sync)
- [Custom CSS & JS and CSS selectors](/guide/table-management/table-styling-css-selector)
