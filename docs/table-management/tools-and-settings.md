---
title: "Settings Overview"
description: "A tour of Ninja Tables Settings: Global Appearance, General, Permissions, Performance and License, and where the old Tools page options went."
---

# Settings Overview

**Settings** holds the site-wide options for Ninja Tables. Open it with the **gear** icon in the top bar, or the **Settings** item in the WordPress menu. It opens on **Global Appearance**. Settings for a single table live inside that table's editor instead.

![Ninja Tables Settings with the side navigation listing its sections](/images/table-management/tools-settings/1.-Ninja-Tables-Settings-With-The-Side.webp)

Settings has five sections, listed on the left:

- **Global Appearance**: the starting design for new tables.
- **General**: how Ninja Tables handles JavaScript errors on your pages.
- **Permissions** (Pro): which roles can manage tables.
- **Performance**: clear the table cache.
- **License** (Pro): activate and manage your Ninja Tables Pro license. It only appears when Pro is installed.

::: tip Looking for the old Tools page?
The Tools page has been split. Importing tables is now **Import** in the top bar, and everything else lives in Settings.
:::

## Saving changes

Global Appearance, General and Permissions each have one **Save settings** at the bottom of the page. It stays greyed out until you change something. Then it switches on. Click it to store the page; it shows **Settings successfully updated**. Global Appearance is a long page, so it also has a second **Save settings** in its header, and both work the same. There is no unsaved-changes badge.

## Global Appearance

The card is titled **Global Appearance Settings**. New tables start with these settings. Existing tables aren't changed, and every table can still be adjusted in its own **Table Design** tab.

- **Styling**: the style library, row and border switches, border width, font, title and header row.
- **Features**: search, sorting, pagination, responsive options, sticky header and column (Pro), and row details.
- **Colors**: a ready-made color scheme, or your own colors (Pro).

Every option is explained in [Default Design for New Tables](/guide/styling-design/use-design-as-default).

Click **Save settings** when you're done.

![Global Appearance settings for new tables](/images/table-management/tools-settings/3.-Global-Appearance-Settings-For-New-Tables.webp)

To copy the design of a table you've already styled, see [Use a design as the default](/guide/styling-design/use-design-as-default).

## General

**Global Javascript Error Handling** sets what Ninja Tables does when another script on the page throws an error on your pages. It applies to all tables.

- **Console Log JS Errors Silently**: Ninja Tables catches the error so the table keeps working, and writes it to the browser console.
- **Handle Error But don't Log**: Ninja Tables catches the error without logging it.
- **Don't Handle Global Javascript Errors (Default)**: errors are left to the browser.

If a table doesn't load because of a conflict with another plugin or your theme, try one of the first two options.

![General settings showing the JavaScript error handling options](/images/table-management/tools-settings/2.-General-Settings-Showing-The-JavaScript-Error.webp)

## Permissions

By default only administrators can manage tables. With Pro you can tick other roles under **Who can manage tables**, and let them write SQL queries for Custom SQL tables. The role list leaves out Administrator (always allowed) and Subscriber. See [Define user role permissions](/guide/table-management/define-permission-for-table-users).

In the free version this section shows **Permissions are a Pro feature** with an upgrade link.

## Performance

The card is titled **Clear Caches**. Ninja Tables caches tables so pages stay fast. If a table on your site shows old data, clear the caches here:

- **Clear Table Cache** rebuilds every table the next time it's viewed.
- **Clear External Caches** asks the popular caching plugins on your site to flush their caches too.

See [Clear caches](/guide/table-management/clear-table-cache).

## License

This section appears once Ninja Tables Pro is installed. Paste your license key under **Enter the License Key** and click **Activate** to get Pro updates and support. See [Activate your Pro license](/guide/getting-started/upgrade-to-ninja-tables-pro-add-on-and-activate-ninja-tables-pro-license-key).

Once a key is active, the card shows the product and plan, a status badge (**Active**, **Expired**, **Disabled**, **Invalid**, **Not activated** or **Grace period**), **Expires** (or **Lifetime**) with how many days are left, the masked **License key**, **Licensed to**, and when the license was **Last checked**. The links **Refresh**, **Your account** and **Get Support** sit below, with a **Deactivate** button. To switch keys, click **Enter a different key**.

A colored alert above the card explains anything that needs attention:

- **Your license expired on** (during the grace period): everything keeps working for now, but updates and support end soon. Click **Renew license**.
- **Your license expired on** (expired): updates have stopped until you renew.
- **Your license has been disabled**: this usually means a refund or a chargeback. Click **Get Support**.
- **Could not check your license**: Ninja Tables couldn't reach the license server. The alert shows the message it received. Click **Refresh** to try again.
- **Please update Ninja Tables Pro**: your Pro version is too old to manage the license here. Update Pro first.

![License settings showing an active Ninja Tables Pro license](/images/table-management/tools-settings/4.-License-Settings-Showing-An-Active-Ninja.webp)
