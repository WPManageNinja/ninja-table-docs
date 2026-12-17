---
title: "Totals Row"
description: "Add a row at the bottom of a table that shows the sum, average, lowest, highest or count of each number column (Pro)."
---

# Totals Row

**Totals Row** (Pro) adds a row at the bottom of a table with a total for each number column you choose. Use it for price lists, sales reports, budgets or any table where visitors want the result without adding up the numbers themselves. It works on both table engines, and you don't need any code.

## Turn on the totals row

1. Go to **Ninja Tables** › **Tables** and open a table.
2. Click the **Table Design** tab, then the **Features** tab in the settings panel.
3. Turn on the switch in the **Totals Row** heading and open the section.
4. Each number column is listed by name. Pick what it shows in the row.
5. Click **Save** at the top of the editor.

![Totals Row section with a Sum picked for two number columns](/images/styling-design/totals-row/1.-Totals-Row-Settings.webp)

## What each column can show

| Option | What it shows |
| --- | --- |
| **None** (default) | Nothing. The cell stays empty. |
| **Sum** | All the values added together |
| **Average** | The average value |
| **Lowest** | The smallest value |
| **Highest** | The largest value |
| **Count** | How many cells hold a number |

Every column starts on **None**, so nothing shows until you pick a total for at least one column.

## What visitors see

The row sits under the last row of the table. Totals are worked out from **all the rows that match the search and filters, on every page**, not only the rows on screen. When a visitor searches or filters, the totals change with the results.

![A sales table on the site with a totals row at the bottom](/images/styling-design/totals-row/2.-Table-With-A-Totals-Row.webp)

Cells with no number in them, such as an empty cell or "n/a", are left out of the total.

## Which columns are listed

Only columns with the **Numeric value** type that show in the table are listed. Columns hidden on all devices, and columns shown only in [Row Details](/guide/styling-design/row-details-popup), are left out.

If the section says "This table has no Numeric columns", change the column's type first. See [Numeric Value](/guide/field-types/numeric-value).

## Common questions

::: faq
== The totals row doesn't show.
Check that the switch is on, that at least one column is set to something other than **None**, and that you clicked **Save**. Ninja Tables Pro 5.5.4 or later must be active.
== My number column isn't in the list.
Its type must be **Numeric value**. A column of numbers saved as text is not listed.
== Can I total each row instead of each column?
Yes, with a formula. See [Row and Column Calculation](/guide/table-management/row-column-data-calculation).
== Can I set it from Elementor or the block editor?
Yes. The Elementor widget and the Ninja Tables block both have the same options. See [Add a Table to Your Site](/guide/wordpress-integration/embed-tables).
:::

## Related

- Put rows under headings: [Row Grouping](/guide/styling-design/row-grouping).
- Add up the values in one row: [Row and Column Calculation](/guide/table-management/row-column-data-calculation).
