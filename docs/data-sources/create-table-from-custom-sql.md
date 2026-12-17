---
title: "Create Table from Custom SQL"
description: "Build a table from your WordPress database or a remote MySQL database, with the no-code visual builder or your own read-only SQL query."
---

# Create Table from Custom SQL

A **Custom SQL Query** table (Pro) shows data straight from a database. Pick the tables and columns in the **Visual Builder**, with no code, or write the SQL query yourself. The data is read from the database each time the table loads, so changes show up on the front end. For example, a table built on the WordPress users table lists every user, and a new user appears without any extra step.

Only read-only `SELECT` queries are allowed, and only administrators can write them (see [Who can write SQL queries](#who-can-write-sql-queries)).

## Create a Custom SQL table

1. Go to **Create Table** and, under **Connect Live Data**, click **Custom SQL Query**.
2. Enter a **Table Name**.
3. Leave **SQL Connection Type** on **Default WP SQL Table** to query this site's database. To query another database, choose **Remote/External SQL**. See [Connect a remote database](/guide/data-sources/custom-sql-remote-database).
4. Under **Build the query with**, choose how to make the query:
   - **SQL Editor** (default): write the query in **Custom SQL Query**, for example `SELECT * FROM wp_buyers_table`.
   - **Visual Builder**: choose everything from lists. See [Build a query without code](#build-a-query-without-code).
5. Pick the **Engine**: **DataTables** (recommended) or **FooTable**. You can't change it later. See [Choose a table engine](/guide/creating-tables/choose-table-engine).
6. Click **Create Table**.

![Custom SQL query drawer with the SQL Editor and a SELECT query](/images/data-sources/create-table-custom-sql/1.-Custom-SQL-Query-Drawer.webp)

Ninja Tables runs the query and turns the fields of the first result row into text columns, named after the fields. The query must return at least one row, otherwise Ninja Tables can't detect the columns and says "SQL is valid but returned no rows, so columns cannot be detected." If the query has an error, an **SQL error** message shows what went wrong.

<!-- TODO(screenshot): create-table-from-custom-sql-2
  screen: Tables › a Custom SQL table › Table Rows
  table: -
  state: Table Rows tab with the query result as rows
  highlight: -
  view: admin
  alt: Table Rows tab showing the result of a SQL query
  blocked: needs a saved Custom SQL table; creating tables not allowed this wave
-->

The rows are read-only. You can still rename columns, change their types and design the table in the **Styling** tab of **Table Design**.

## Build a query without code

The **Visual Builder** writes the SQL for you. Choose **Visual Builder** under **Build the query with**, then work from top to bottom. For a remote database, enter the connection details first and click **Connect and load tables**.

![Visual Builder with a table and columns picked, a condition and a sort order](/images/data-sources/create-table-custom-sql/4.-Visual-Builder.webp)

### 1. Pick tables and columns

Tick at least one table under **Tables**, then the **Columns** to show. You can use up to 5 tables and 60 columns.

### 2. Joins

Joins connect the tables when you pick more than one. Ninja Tables fills in a link when it finds one and marks it **Suggested**, so check that it is right. For each extra table, choose:

- **Keep all rows (left join)**: rows with no match in the extra table still show.
- **Only matching rows (inner join)**: rows with no match are left out.

**Join a table again** adds the same table a second time, for example to read two values from `wp_postmeta`.

### 3. Conditions

Conditions decide which rows show. Click **Add condition** and pick a column, a comparison such as **is**, **contains** or **between**, and a value. Use **Add group** to mix "all" and "any" rules. You can add up to 20 conditions.

The lightning icon next to a value swaps it for a live one: **Logged-in user ID**, **Today (± days)**, **Logged-in user field** or **Logged-in user meta**.

To show each visitor only their own data, turn on **Only the logged-in user's rows** and pick the **User ID column**, such as `post_author`. Logged-out visitors then see no rows. This works with your site's own database only.

### 4. Group & Totals (optional)

**Add total** sums up rows instead of listing them: **Count**, **Sum**, **Average**, **Minimum** or **Maximum**. The other columns you picked become the groups, for example a count of orders per customer.

### 5. Sort & Limit

Sort by up to 3 columns, and set the **Limit**, the most rows the table loads. The maximum is 3,000.

### 6. Preview

Click **Run preview** to see the first 5 rows and the SQL that was written for you. Then click **Create Table**.

::: tip
Need something the builder can't do? Open the table's **Source settings** and click **Switch to SQL** to keep going from the generated query. You can't switch back to the builder after that.
:::

## Change the query later

On the **Table Rows** tab, the banner reads **Rows come from SQL query**. Click **Source settings**, change the **Visual Builder** or edit the **Query**, and click **Save and Run**. For a remote database, the **Connection details** are in the same drawer. Ninja Tables runs the query again each time you open the **Table Rows** tab and when you save. Fields that are new in the result are added as columns, fields that no longer appear are dropped, and the columns you already set up keep their settings.

<!-- TODO(screenshot): create-table-from-custom-sql-3
  screen: Tables › a Custom SQL table › Table Rows › Source settings
  table: -
  state: Source settings drawer open with the Query and the Placeholders row
  highlight: Save and run button
  view: admin
  alt: Source settings drawer of a Custom SQL table with the Query field
  blocked: needs a saved Custom SQL table; creating tables not allowed this wave
-->

## What queries are allowed

These rules apply to queries you write in the **SQL Editor**.

- The query must start with `SELECT`. Comments before it are ignored, and it can start with an opening bracket.
- A query that does not start with `SELECT` is rejected with "Only SELECT queries are allowed."
- A query that contains any of these words is rejected with "The SQL contains disallowed keywords. Only SELECT queries are permitted.": `delete`, `update`, `insert`, `drop`, `truncate`, `alter`, `create`, `grant`, `revoke`, `rename`, `call`, `handler`, `lock`, `unlock`, `set`, `replace into`, `load_file`, `into outfile`, `into dumpfile` and `load data`.
- The check looks at whole words, and ignores text inside quotes. Column names such as `last_update` or `created_at` are fine, and so is the `REPLACE()` string function.

## Conditional queries

Use a standard `WHERE` clause to fetch only some rows.

### Single condition

```sql
SELECT * FROM `wp_buyers_table` WHERE products = 'book'
```

### Several conditions

```sql
SELECT * FROM `wp_buyers_table` WHERE products = 'book' OR products = 'computer'
```

## More examples

These examples use the `wp_buyers_table` table below. Adapt them to your own tables.

The first five rows:

```sql
SELECT * FROM `wp_buyers_table` WHERE id <= 5
```

Everything except the first five rows:

```sql
SELECT * FROM `wp_buyers_table` WHERE id > 5
```

Book buyers among the first five rows:

```sql
SELECT * FROM `wp_buyers_table` WHERE id <= 5 AND products = 'book'
```

The first five rows, except book buyers:

```sql
SELECT * FROM `wp_buyers_table` WHERE id <= 5 AND products != 'book'
```

Pen and computer buyers among the first five rows:

```sql
SELECT * FROM `wp_buyers_table` WHERE id <= 5 AND (products = 'pen' OR products = 'computer')
```

## Dynamic placeholders

Placeholders are replaced with live values when the table loads:

| Placeholder | Replaced with |
|---|---|
| `{prefix}` | The database table prefix, for example `wp_` |
| `{current_user_id}` | The ID of the logged-in visitor (0 for logged-out visitors) |
| `{current_date}` | Today's date, as `YYYY-MM-DD` |
| `{current_date_time}` | The current date and time, as `YYYY-MM-DD HH:MM:SS` |
| `{current_post_id}` | The ID of the page or post the table is on |
| `{current_post_title}` | The title of the page or post the table is on |
| `{user:FIELD}` | A field of the logged-in user, for example `{user:user_email}` |
| `{usermeta:KEY}` | A user meta value of the logged-in user, for example `{usermeta:billing_city}` |
| `{current_user_role}` | The logged-in user's roles, separated by commas, for example `administrator` |
| `{date:FORMAT}` | Today's date in the format you choose, for example `{date:YYYY-MM-DD}` |
| `{date+N:FORMAT}` and `{date-N:FORMAT}` | The date N days from now or N days ago, for example `{date-7:YYYY-MM-DD}` |
| `{gt}` and `{lt}` | The signs `>` and `<` |

Values are escaped for safety, but not quoted. Put text and date placeholders inside quotes, as in the examples below.

The `FORMAT` uses tokens such as `YYYY`, `MM` and `DD`. Use date-only formats, because the colon in a time would be read as the end of the format.

::: warning Logged-out visitors
`{current_user_role}`, `{user:FIELD}` and `{usermeta:KEY}` have no value for visitors who are not logged in. For `{user:FIELD}` and `{usermeta:KEY}` the placeholder becomes empty. For `{current_user_role}`, the **whole query** is emptied, so a logged-out visitor sees an empty table. Plan the query for both cases when the table is public.
:::

### Examples with placeholders

Posts written by the logged-in visitor, using the site's own prefix:

```sql
SELECT * FROM {prefix}posts WHERE post_author = {current_user_id}
```

Posts published before today:

```sql
SELECT * FROM `wp_posts` WHERE post_date < '{current_date}'
```

The post whose title matches the page the table is on:

```sql
SELECT * FROM `wp_posts` WHERE post_title = '{current_post_title}'
```

Orders for the logged-in visitor's email address:

```sql
SELECT * FROM `wp_buyers_table` WHERE email = '{user:user_email}'
```

Posts from the last 7 days:

```sql
SELECT * FROM `wp_posts` WHERE post_date >= '{date-7:YYYY-MM-DD}'
```

## Big results and speed

Ninja Tables runs your query on every load of the table, loads the whole result and then cuts it into pages. There is no paging inside the database. A query that returns hundreds of thousands of rows will be slow, so add a `WHERE` or a `LIMIT` to return only what the table needs. If the database can't be reached, the table shows no rows.

## Who can write SQL queries

SQL tables can read any data in your database, so Custom SQL is limited to **Administrators** by default. Other users see: "For security reason, Custom SQL module is enabled only for Administrator user role." They can view the data and change other settings, but can't change the query.

To let other roles write queries, go to the gear icon › **Settings** › **Permissions**. Tick the roles under **Who can manage tables**, then turn on **Let these roles write SQL queries** under **Custom SQL module**. Only do this for roles you fully trust. See [Define permission for table users](/guide/table-management/define-permission-for-table-users).
