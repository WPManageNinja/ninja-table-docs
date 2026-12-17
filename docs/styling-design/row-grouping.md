---
title: "Row Grouping"
description: "Group the rows of a table under a heading for each value of one column, with an optional row count (Pro)."
---

# Row Grouping

**Row Grouping** (Pro) puts rows that share a value under one heading. For example, a store list can be grouped by region, or a product list by category. Long tables become easier to scan, and the same word no longer repeats on every row. It works on both table engines.

## Group the rows

1. Go to **Ninja Tables** › **Tables** and open a table.
2. Click the **Table Design** tab, then the **Features** tab in the settings panel.
3. Turn on the switch in the **Row Grouping** heading and open the section.
4. Under **Group by**, pick the column whose values become the headings.
5. Click **Save** at the top of the editor.

![Row Grouping section with the Group by column and the Show Row Count switch](/images/styling-design/row-grouping/1.-Row-Grouping-Settings.webp)

**Show Row Count** is on by default. It adds the number of rows next to each heading, for example "3 items". Turn it off to show the heading only.

## What visitors see

Each value of the column becomes a heading, with its rows below. The column itself is hidden, because the headings already show its values.

![A store table grouped by region, with a heading and row count for each group](/images/styling-design/row-grouping/2.-Table-Grouped-By-Region.webp)

- **Sorting** works inside each group. The groups stay together.
- **The row count** covers every row in the group that matches the search and filters, including rows on other pages.
- **Rows with no value** in that column go under a heading that reads "(empty)".

## Which column to pick

Pick a column where many rows share a few values, such as a category, team, region or status. A column where every value is different, such as a name or an ID, gives every row its own heading.

The table needs at least two visible columns, because the grouped one is hidden. Hidden columns, and columns shown only in [Row Details](/guide/styling-design/row-details-popup), can't be used for grouping.

## Common questions

::: faq
== The column I grouped by is gone.
That is expected. Its values are now the headings. Turn **Row Grouping** off to bring the column back.
== Nothing is grouped.
Check that the switch is on, that a column is picked under **Group by**, and that you clicked **Save**. Ninja Tables Pro 5.5.4 or later must be active.
== Can I show a total for each group?
No. A [Totals Row](/guide/styling-design/totals-row) shows one total for the whole table.
:::

## Related

- Add a total under the number columns: [Totals Row](/guide/styling-design/totals-row).
- Choose the order rows open in: [Sorting](/guide/styling-design/sorting).
