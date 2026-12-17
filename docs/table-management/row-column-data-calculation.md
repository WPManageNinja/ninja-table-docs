---
title: "Row and Column Calculation"
description: "Add up values across a row with a Transform value formula, or show a total under a column with the Totals Row."
---

# Row and Column Calculation

You can calculate numbers in a Ninja Tables table in two ways. A **row calculation** adds up values across each row and shows the result in its own column. A **column calculation** adds up a whole column and shows the total under it. Both are Pro.

In this example, a sales table has three **Numeric value** columns, **Q1**, **Q2** and **Q3**, with the column keys `q1`, `q2` and `q3`.

## Row calculation (Pro)

A fourth column, **Total**, shows the sum of the three quarters in each row. This uses [Transform value](/guide/column-settings/transform-value) with an Excel formula.

1. Go to **Ninja Tables** › **Tables** › your table › **Table Rows**. Click the gear icon on the **Total** column and choose **Column settings**.
2. Open the **Transform** tab and turn on **Excel formula support** (marked experimental). This switch applies to every column in the table and saves immediately.
3. In the Transform value box, write a formula that starts with `=` and has the reference shortcode of each column. Click a column in the **Reference values** list to insert its shortcode. The final formula looks like this:

```
=SUM({{row.q1}}, {{row.q2}}, {{row.q3}})
```

4. Click **Save column**.

![Transform tab with a SUM formula](/images/table-management/row-column-data-calculation/1.-Transform-Tab-With-A-SUM-Formula.webp)

The **Total** column now shows the sum of each row, in the grid and on your site.

![Total column showing the sum of each row](/images/table-management/row-column-data-calculation/2.-Total-Column-Showing-The-Sum.webp)

Other functions work the same way, such as `AVERAGE`, `ROUND` and `IF`. Use `NUMVAL` to turn text such as `$1,200.50` into a number first. See [Transform value](/guide/column-settings/transform-value) for the formula rules and the list of functions.

## Column calculation (Pro)

The **Totals Row** shows the sum, average, lowest, highest or count of a number column at the bottom of the table. It needs no code.

1. Open the table and go to **Table Design** › **Features**.
2. Turn on **Totals Row** and open the section.
3. Pick **Sum**, or another total, for each column.
4. Click **Save**.

![A sales table on the site with a totals row at the bottom](/images/styling-design/totals-row/2.-Table-With-A-Totals-Row.webp)

See [Totals Row](/guide/styling-design/totals-row) for every option.

::: tip Already using the JavaScript snippet?
Before version 5.5.4, column totals needed a script in **Custom CSS/JS**. If your table still has it, remove the script before you turn on **Totals Row**, or the table shows two total rows.
:::
