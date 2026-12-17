---
title: "All Table Types at a Glance"
description: "Compare the eleven ways to create a table in Ninja Tables, from a Default table to Google Sheets and Custom SQL, and pick the right one."
---

# All Table Types at a Glance

The **Create a Table** screen lists every kind of table you can build in Ninja Tables. Open it from **Create Table** in the top bar, or the **New Table** button on the [Tables list](/guide/table-management/tables-list). This page explains what each option does and what its panel asks for, so you can pick the right one before you start.

## How the Create a table screen works

The options are grouped into two sections:

- **Start From Scratch**: you type, upload or design the content yourself. Ninja Tables stores the rows.
- **Connect Live Data**: the rows come from somewhere else, such as WordPress posts, a WooCommerce store or a Google Sheet. The table updates when the source changes, and its rows are read-only in Ninja Tables. See [How connected tables work](/guide/data-sources/connected-tables-overview).

Click a tile to open its panel on the right. Fill in the panel and click **Create Table** (or **Next** for options with two steps). The new table opens in the editor. Click **Cancel** to close a panel without creating anything.

You can also drag a CSV, Excel or JSON file anywhere onto the Create a table screen. A "Drop to import" overlay appears, and Ninja Tables opens the **Upload a File** panel with your file already picked.

![Create a table screen with Start from scratch and Connect live data tiles](/images/creating-tables/types-overview/1.-Create-A-Table-Screen-With-Start.webp)

## Start from scratch

| Option | What it's for | Engine | Learn more |
|---|---|---|---|
| **Default Table** | "Manually create a table." Type or paste your own rows into a spreadsheet-style grid. | DataTables (default) or FooTable, chosen at creation | [Create your first table](/guide/creating-tables/create-your-first-table) |
| **Upload a File** | "CSV, Excel (.xlsx) or JSON." The columns and rows come from the file. | DataTables (default) or FooTable, chosen at creation | [Import a CSV, Excel or JSON file](/guide/import-export/import-table-data-from-a-csv) |
| **Drag & Drop Table** | "Free layout or a ready-made template." Design a layout cell by cell, such as a pricing or comparison table. | Its own builder | [Create a Drag & Drop table](/guide/drag-drop-tables/how-to-create-your-first-drag-and-drop-table-with-ninja-tables) |

All three are free. Here is what each panel asks for:

- **Default Table**: a **Table Name** (required), a **Description** and the **Engine**. The table is created empty and opens on **Table Rows**.
- **Upload a File**: an optional **Table Name** (the file name is used if you leave it empty), a **Description**, the file, a **File type** (CSV, Excel, JSON or Ninja Tables JSON, picked from the file name), **Large file source** (choose a CSV from the media library), **Convert to UTF-8** and the **Engine**. See [Import a CSV, Excel or JSON file](/guide/import-export/import-table-data-from-a-csv) for both options.
- **Drag & Drop Table**: pick **Create From Scratch** (choose 1 to 30 columns and rows; the default is 3 columns and 6 rows) or **Import From CSV/JSON** (a file up to 1 MB, or a URL with Pro), then click **Next** and **Create Table**. Or select a template under **Choose a Template**, click **Next**, name the table and click **Create Table**.

::: tip
A Drag & Drop table uses its own shortcode, `[ninja_table_builder id="..."]`, and must be saved once in the builder before it shows on a page.
:::

## Connect live data

| Option | What it's for | Engine | Learn more |
|---|---|---|---|
| **WP Posts/CPTs** (Pro) | "Posts, pages and custom types." Columns for titles, authors, dates, taxonomies, custom fields and more. | DataTables (default) or FooTable | [WordPress posts table](/guide/data-sources/create-wp-posts-table) |
| **WooCommerce Products** (Pro) | "Product catalog with add to cart." Prices, stock and add-to-cart buttons. | DataTables (default) or FooTable | [WooCommerce products table](/guide/data-sources/woocommerce-integration) |
| **WooCommerce Reviews** (Pro) | "Product reviews and ratings." | DataTables (default) or FooTable | [WooCommerce reviews table](/guide/data-sources/woocommerce-product-reviews-table) |
| **Fluent Forms Entries** | "Live form entries." | DataTables (default) or FooTable | [Fluent Forms entries table](/guide/data-sources/fluent-forms-integration) |
| **Ninja Forms**, **Gravity Forms** or **WPForms Entries** (Pro) | Live submissions from one of these form plugins. | DataTables (default) or FooTable | Works like the Fluent Forms table |
| **FluentCart Products** | "Products with add to cart." | DataTables (default) or FooTable | [FluentCart products table](/guide/data-sources/fluentcart-integration) |
| **Google Sheets** (Pro) | "Synced from a Google Sheet." Rows from a Google Sheet published to the web as CSV. | DataTables (keeps a synced copy, default when offered) or FooTable (reads the sheet live) | [Google Sheets table](/guide/data-sources/google-sheets-integration) |
| **Remote CSV / JSON** (Pro) | "Rows from a CSV or JSON URL." Rows from a CSV file at a public URL. | DataTables (keeps a synced copy, default when offered) or FooTable (reads the file live) | [Remote CSV table](/guide/data-sources/construct-table-from-csv) |
| **Custom SQL Query** (Pro) | "Rows from a database query." A read-only SQL query on your WordPress database or a remote database. | DataTables (default) or FooTable | [Custom SQL table](/guide/data-sources/create-table-from-custom-sql) |

Every connected panel starts with a required **Table Name**. The rest of each panel:

- **WP Posts/CPTs**: **Post Types**, the **Columns** to show, **Conditions** (**Only the logged-in user's posts** and **Rules**).
- **WooCommerce Products**: product categories, tags and types, **Hide out of stock items**, and the initial order.
- **WooCommerce Reviews**: **Reviews Status** (All, Approved or Unapproved) and the products whose reviews you want to show.
- **Fluent Forms Entries**: the form, the fields to show, **Entry Status** and **Max records**. The box is filled with 1000, so clear it to show every entry.
- **FluentCart Products**: categories and brands (leave a list empty for all), **Hide out of stock items**, and the initial order.
- **Google Sheets** and **Remote CSV / JSON**: a two-step panel. Step 1 takes the URL (and, on DataTables, a **Sync Interval**); step 2, **Select entry fields**, lists the columns read from the URL. Use **Previous** to go back to step 1.
- **Custom SQL Query**: the query, written in SQL or made in the no-code **Visual Builder**, and a **SQL Connection Type** of your own database or a remote one.

Some tiles depend on other plugins:

Tiles for WooCommerce, Ninja Forms, Gravity Forms and WPForms only show when that plugin is active. The **Fluent Forms** and **FluentCart** tiles always show. If the plugin is missing, the panel offers to install or activate it.

On the free version, the Pro tiles carry a **PRO** badge. They still open, but the panel shows a "Pro feature" note with **Upgrade to Pro**, and you can't create the table. See [Free vs Pro](/guide/getting-started/free-vs-pro).

![WP Posts/CPTs panel on the Create a table screen](/images/creating-tables/types-overview/2.-WP-Posts-CPTs-Panel.webp)

::: warning
Despite its name, the **Remote CSV / JSON** tile currently reads CSV files only. A JSON URL is rejected. To show JSON data, [upload the JSON file](/guide/import-export/import-table-data-from-a-csv) instead.
:::

## Which one should I pick?

- **You have the data in a spreadsheet** and it won't change often: **Upload a File**.
- **You have a spreadsheet that keeps changing**: **Google Sheets** (Pro), so the table follows the sheet.
- **You want a pricing, comparison or feature table** with buttons, icons and ratings in the cells: **Drag & Drop Table**.
- **You want to list products** with add-to-cart buttons: **WooCommerce Products** (Pro) or **FluentCart Products**.
- **You want to list blog posts, events or any custom post type**: **WP Posts/CPTs** (Pro).
- **You want to show form submissions**: **Fluent Forms Entries**, or **Ninja Forms**, **Gravity Forms** or **WPForms Entries** (Pro).
- **You'll type the data in yourself**: **Default Table**.

## Choosing an engine

Panels end with an **Engine** choice. **DataTables** is recommended and holds up well even when a table runs to thousands of rows. **FooTable** is light, good for small tables, and the only engine with the Semantic UI / Bootstrap style library.

The engine can't be changed after the table is created, so pick it with care. Google Sheets and Remote CSV only offer the choice when your Pro version supports synced copies. See [FooTable or DataTables: choose an engine](/guide/creating-tables/choose-table-engine).

## Open a panel from a link

A link to `#/create?source=` plus a tile's key opens that tile's panel directly, for example `#/create?source=upload`. The keys are `default`, `upload`, `drag_and_drop`, `wp_posts`, `woo_table`, `woo_reviews`, `fluent_form`, `ninja_form`, `gravity_form`, `wp_forms`, `fluent_cart`, `google_spread_sheet`, `csv` and `raw_sql`. A link to a tile whose plugin is missing opens the panel with the install prompt.
