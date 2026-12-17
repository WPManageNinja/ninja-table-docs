---
title: "Responsive & Stackable Table"
description: "Choose how a table looks on small screens: fold columns into a + drawer, stack each row as a card, or flip the table so rows become columns."
---

# Responsive & Stackable Table

Wide tables don't fit on a phone. The **Responsive** section of the Features tab decides what happens on small screens. It has two groups of settings, and they work independently:

- **Hidden Columns**: columns you hide on small screens fold into a **+ drawer** that visitors open to read the rest of the row.
- **Small-Screen Layout**: the whole table changes shape. **Stack** turns each row into a card. **Flip** turns rows into columns.

1. Go to **Ninja Tables** › **Tables** and open a table.
2. Click the **Table Design** tab.
3. In the settings panel, click the **Features** tab, then open **Responsive**.

![Responsive section with the Hidden Columns settings and the Small-Screen Layout switch](/images/responsive-design/stackable-table/1.-Responsive-Breakpoint-Section-With-The-Drawer.webp)

Use the **Mobile** button above the preview to check the result. Click **Save** at the top of the editor to keep your changes.

## Hidden Columns

Columns you hide on small screens move into a drawer that opens with a **+** button. Choose which columns hide on which devices in each column's **Responsive visibility**. See [Show or Hide Columns on Mobile](/guide/responsive-design/column-responsive-breakpoints). These settings only matter for a table with at least one hidden column. A note under the heading tells you how many columns that is.

- **Responsive Drawer**: whether the drawers start open.
  - **Closed** (default): every drawer starts shut. Visitors tap **+** to open one.
  - **First Row** (Pro): the drawer of the first row starts open.
  - **All Rows** (Pro): every drawer starts open.
- **Toggle Position**: put the **+** button in the **First Column** (default) or the **Last Column**.
- **Hide Empty Values** (Pro): leave empty cells out of the drawer, so a row doesn't show a label with nothing next to it.
- **Hide Labels** (Pro): show the values in the drawer without their column names.

## Small-Screen Layout

Turn on **Enable Small-Screen Layout** to change how the table is drawn on the devices you pick. It is off by default, free, and works on both table engines.

![Small-Screen Layout settings with the Stack layout, the Apply On devices and Card Look](/images/responsive-design/stackable-table/2.-Stackable-Table-Section-With-The-Stack.webp)

### Stack or Flip?

| Layout | What visitors see | Best for |
| --- | --- | --- |
| **Stack** (default) | Each row is a card, with every column on its own line | Lists: products, people, events |
| **Flip** | The column names run down the left side and each row becomes a column. The table scrolls sideways. | Comparing a few items with many details, such as plans or laptops |

**Stack** example:

![A stacked product table with each row shown as a card](/images/responsive-design/stackable-table/1.-Stacked-Product-Table-With-Each-Row.webp)

**Flip** example:

![A laptop comparison flipped on a phone, with column names down the left side](/images/responsive-design/stackable-table/5.-Flipped-Table-On-A-Phone.webp)

Before you choose **Flip**:

- It works best with few rows. Cells with images may not line up.
- Frontend edit and delete buttons are hidden while the table is flipped.
- Columns that normally fold into the **+** drawer show in the flipped table, because there is room for them.

### Apply On

Tick the devices that get the layout. On any other screen the table keeps its normal look.

| Option | Applies to screens up to about |
| --- | --- |
| **Mobile Device** | 480 px wide |
| **Tablet Device** | 768 px wide |
| **Laptop** | 992 px wide |
| **Large Devices (iMac)** | any width, so wider screens too |

With no device ticked, the layout isn't used anywhere.

How a tick behaves depends on the [table engine](/guide/table-settings/table-rendering-settings):

- **DataTables**: a tick means that width and everything narrower. Tick **Laptop** and phones and tablets get the layout too.
- **FooTable**: a tick means that screen size only. Tick **Mobile Device** as well to cover phones.

Not sure which engine your table uses? Tick every device you want, then check each size above the preview.

### Card Look

These two options show for the **Stack** layout only:

- **Hide Column Headings**: hide the column names inside the cards, so each line shows only the value. The names stay available to screen readers.
- **Hide Internal Borders**: remove the lines between the rows of a card.

::: tip
You can turn on cards for one embed with the `stackable` and `stack_devices` shortcode attributes (Pro). See [Advanced Shortcode](/guide/advanced-features/advanced-shortcode).
:::

## Common questions

::: faq
== I turned on the layout but my table looks the same.
Tick at least one device under **Apply On**. Also click **Save**, and check the table at the right width.
== Where is Enable Stackable Table?
It is now **Enable Small-Screen Layout**, and **Stack On** is now **Apply On**. Tables that were stacked before keep the **Stack** layout.
== Cards and the + drawer are both set up. Which one shows?
On a screen where the table is stacked, rows show as cards. On other screens, the **+** drawer still applies to the columns you hid.
== I can't pick First Row or All Rows.
They are Pro options. On the free version the drawers stay **Closed**.
== The cards show no column names.
Check **Hide Column Headings** under **Card Look**. **Hide Labels** (Pro) does the same for the **+** drawer.
:::

## Related

- Choose which columns hide on which devices: [Show or Hide Columns on Mobile](/guide/responsive-design/column-responsive-breakpoints).
- Open a whole row in a popup or on its own page: [Row Details](/guide/styling-design/row-details-popup).
- Keep the header or first column in view while scrolling: [Sticky Header & First Column](/guide/styling-design/other-design-settings).
