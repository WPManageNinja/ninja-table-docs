---
title: "Row Details: Popup & Pages"
description: "Let visitors open a row to see all of its details, in a popup or on its own page with a shareable link, and choose which columns show only in the details."
---

# Row Details: Popup & Pages

**Row Details** lets visitors open a row to see everything in it. It suits wide tables and tables with long text: keep a few columns in the table and leave the rest for the details. The popup is free. With Pro you can also give every row its **own page** with a shareable link, open it from a link, and choose which columns show where.

## Turn on row details

1. Go to **Ninja Tables** › **Tables** and open a table.
2. Click the **Table Design** tab, then the **Features** tab in the settings panel.
3. Open **Row Details** and turn on the **Row Details** switch.
4. Click **Save** at the top of the editor.

![Row Details section with the Row Details switch on](/images/styling-design/row-details-popup/2.-Row-Details-Popup-On.webp)

The switch is off by default. On the free version this is the only option, and it opens a popup when a visitor clicks a row.

## What the popup shows

![Row details popup open over a table on the site](/images/styling-design/row-details-popup/6.-Row-Details-Popup-On-The-Site.webp)

- **Every column of the row**, as a label and a value. Links, images, buttons and colors look as they do in the table.
- **Empty cells are skipped**, and so are columns hidden on all devices.
- **Close it** with the **×** button, by clicking outside it, or with <kbd>Esc</kbd>.

Clicking a link, button or form field in a row does what that item normally does and doesn't open the popup.

## Give every row its own page (Pro)

A detail page is a normal WordPress page that shows the row a visitor opened. Each row gets its own link, so visitors can share it and search engines can find it.

::: tip
Detail pages, link columns and **Only Logged-in Visitors** work on tables with rows you add by hand or import. Connected tables, such as WP Posts or Google Sheets, keep the popup.
:::

1. Under **Show Details In**, pick **Page** or **Popup + Page**.
2. Under **Detail Page**, pick a page, or click the **+** button to create one. The new page is a draft that already contains the `[ninja_table_detail]` shortcode.
3. Click **Edit page** and publish it. The links don't work while the page is a draft.
4. Under **Page Title From**, pick the column that names the row, such as the product or model name.
5. Click **Save**.

![Row Details settings with Show Details In set to Page, a link column and the column layout](/images/styling-design/row-details-popup/3.-Row-Details-Page-Settings.webp)

| Show Details In | What happens |
| --- | --- |
| **Popup** | The details open over the table. |
| **Page** | The details open on the row's own page. |
| **Popup + Page** | The popup opens first, with an **Open full page** link to the row's page. |

![The detail page of one car, with every column listed](/images/styling-design/row-details-popup/5.-Row-Detail-Page.webp)

### Page options

- **Page Title From**: the column used as the page title. It is also used in the link, for example `/cars/bmw-3-series-12-5/`.
- **Open In A New Tab**: keep the table open when a visitor opens a row.
- **Hide From Search Engines**: adds `noindex` to the detail pages, so they stay out of search results.

### Design the detail page yourself

`[ninja_table_detail]` lists every field of the row. To place fields one by one, add the shortcode with a column key instead:

```
[ninja_table_detail field="price"]
```

You can use it as many times as you like, with your own headings and layout around it. Find a column's key in **Table Rows** › column header › **Column settings** › **Basic**.

## Choose how visitors open a row (Pro)

**Open With** has two choices:

- **Row Click**: click anywhere on the row.
- **Link On A Column**: one column becomes a link. Pick it under **Link Column**.

![A table where each model name links to its details](/images/styling-design/row-details-popup/4.-Table-With-A-Link-Column.webp)

## Choose which columns show where (Pro)

**Column Layout** lists every column with two checkboxes: **In table** and **In details**.

- Tick both to show the column in both places.
- Tick only **In details** for long text or extra facts that would make the table too wide.
- Tick only **In table** to leave a column out of the details.

At least one column must stay in the table. A column shown only in the details can't be used by filters, formulas, transforms or row grouping.

## Who can see the details (Pro)

- **Only Logged-in Visitors**: visitors must log in to open a row.
- **Show Details-only Columns To Everyone**: shows when at least one column is in the details only. It is off by default, so **logged-out visitors don't see those columns**. Turn it on for a public table.

::: warning
Shortcode options such as `sf_filter`, `logged_in_only`, `limit` and `columns` don't apply to row details. If some rows or columns are private, turn on **Only Logged-in Visitors** or keep that data out of the table.
:::

## Keyboard and screen readers

Visitors can reach rows with <kbd>Tab</kbd> and open them with <kbd>Enter</kbd> or <kbd>Space</kbd>. While the popup is open, focus stays inside it. When it closes, focus returns to the row.

## Common questions

::: faq
== Clicking a row does nothing.
Check that **Row Details** is on and you clicked **Save**. If **Open With** is set to **Link On A Column**, only the link opens the row.
== The detail links don't work.
Publish the detail page. A note in the settings tells you when it is still a draft.
== Some columns are missing for visitors, but I can see them.
You are logged in. Turn on **Show Details-only Columns To Everyone** to show them to logged-out visitors too.
== I only see one switch.
The other options need Ninja Tables Pro 5.5.4 or later.
== How is this different from the + button on phones?
The **+** button shows the columns you hid on small screens, inside the table. Row details show the whole row, on any screen size. See [Responsive & Stackable Table](/guide/responsive-design/stackable-table).
:::

## Related

- Fit a wide table on a phone: [Responsive & Stackable Table](/guide/responsive-design/stackable-table).
- Hide columns on small screens: [Show or Hide Columns on Mobile](/guide/responsive-design/column-responsive-breakpoints).
