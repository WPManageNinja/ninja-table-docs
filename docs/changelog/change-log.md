---
title: "Change Log"
description: "Stay updated with the latest improvements, new features, bug fixes, and performance enhancements in Ninja Tables."
---

# Change Log

Stay updated with the latest improvements, new features, bug fixes, and performance enhancements in Ninja Tables.

## Ninja Tables v5.5.4

*Released on December 17, 2026*

::: code-group

```md [🆕 New Features]
• Added: No-code query builder for Custom SQL tables (Pro).
• Added: Flip small-screen layout and a Load More button on DataTables and FooTable.
• Added: Row Details - detail pages and link column alongside the popup (Pro).
• Added: Row Grouping - group rows by a column value (Pro).
• Added: Totals Row - sum, average, min, max or count per column (Pro).
• Added: Totals Row and Row Grouping in the Elementor widget and Gutenberg block (Pro).
• Added: Copy button - copy DataTables data to clipboard (Pro).
• Added: Entries info ("Showing X of Y") on DataTables and FooTable.
• Added: Elementor widget with the table's design settings.
• Added: DataTables engine for WooCommerce Reviews tables.
• Added: Filter bar layout, search by selected columns, and global and per-table design defaults.
```

```md [🔧 Improvements]
• Improved: Default table design - cleaner search, sort arrows and pagination.
• Improved: Import screen - formats grouped by type.
• Improved: Tables list search - find tables by ID or shortcode.
• Improved: Front-end edit popups.
```

```md [🔒 Security]
• Security: Hardened table imports, public table data, permission checks, DataTables setup and Button column links.
```

```md [🐛 Bug fixes]
• Fixed: Price sorting in WooCommerce and FluentCart tables, JSON imports and Custom SQL sorting.
• Fixed: Own-data-only tables showing other users' rows.
• Fixed: DataTables header and totals text on dark themes.
```

:::

## Ninja Tables v5.5.3

*Released on November 20, 2026*

::: code-group

```md [🆕 New Features]
• Added: Ninja Forms, Gravity Forms and WPForms entries as table sources (Pro).
• Added: DataTables engine for WooCommerce product tables.
```

```md [🔧 Improvements]
• Improved: The table block shows a note instead of an empty preview for users who can't manage tables.
```

```md [🔒 Security]
• Security: Fixed a crafted block or admin link that could delete a table. Admin REST URLs are now validated and never sent as JSONP.
• Security: The Gutenberg block lists only published tables, and only to users who can write posts.
```

```md [🐛 Bug fixes]
• Fixed: CSV and Excel exports of source tables now contain plain text.
• Fixed: Special characters in DataTables text cells and locked filters.
• Fixed: FluentCart table cart bar now updates when the cart changes in the FluentCart drawer.
```

:::

## Ninja Tables v5.5.2

*Released on November 19, 2026*

::: code-group

```md [🆕 New Features]
• Added: Run shortcodes in cells option per table.
```

```md [🔧 Improvements]
• Improved: Gutenberg block design.
```

```md [🐛 Bug fixes]
• Fixed: Date and number column sorting.
• Fixed: Tables render in the Elementor editor.
• Fixed: Missing source fields when editing Google Sheet and CSV tables.
```

:::

## Ninja Tables v5.5.1

*Released on November 10, 2026*

::: code-group

```md [🔧 Improvements]
• Improved: Import of TablePress and Supsystic tables.
• Improved: Row details modal.
```

```md [🔒 Security]
• Security: Hardened table imports (Supsystic data, file paths, JSON rows and meta keys).
• Security: Editing custom JavaScript now requires the unfiltered HTML capability.
```

```md [🐛 Bug fixes]
• Fixed: #colspan# now merges cells in DataTables tables and FooTable Ajax tables.
```

:::

## Ninja Tables v5.5.0

*Released on November 5, 2026*

::: code-group

```md [🆕 New Features]
• Added: Fully redesigned admin screens, including the Drag & Drop table builder.
• Added: Dark mode for the admin.
• Added: 5 more Drag & Drop table templates.
• Added: DataTables engine for Fluent Forms, WP Posts, FluentCart and Custom SQL Query tables.
• Added: Colour picker with opacity and presets.
• Added: Admin notice when Ninja Tables Pro is older than 5.5.0, with a link to update it.
• Added: Add several columns at once to a new table: name, type and visibility per line, or paste a list.
• Added: Optional email tips and usage sharing, on the Tables and Help pages. It replaces the old opt-in pop-up.
```

```md [🔧 Improvements]
• Improved: Documentation links now point to docs.ninjatables.com.
• Improved: Accessibility across the admin.
• Improved: Leaving a table tab with unsaved changes now asks first.
• Improved: The Table Design preview shows the real desktop, tablet and mobile layouts.
• Improved: Drag & Drop templates: pick a template first, then name the table.
• Improved: Permissions list customer and member roles apart, with a warning.
• Improved: Settings open on Global Appearance, with one Save button per page.
• Improved: Table editor and Tables list layout on 1024px screens.
```

```md [🔒 Security]
• Security: WP Posts tables only list published posts by default.
```

```md [🐛 Bug fixes]
• Fixed: Row hover colour staying on striped rows in coloured FooTable tables.
• Fixed: Search button invisible on custom-colour tables with no search colour set.
• Fixed: Add to cart and quantity in the admin rows grid of WooCommerce tables no longer act.
• Fixed: The Edit Table link no longer shows inside table previews.
• Fixed: Space between DataTables pagination and cart buttons in FluentCart tables.
```

:::

## Ninja Tables v5.2.18

*Released on October 9, 2026*

::: code-group

```md [🆕 New Features]
• Added: Excel import and export support.
• Added: Frontend Excel export support.
• Added: Strikethrough font style in the Drag & Drop table builder.
• Added: Opacity support in the Drag & Drop table builder's colour pickers.
```

```md [🔧 Improvements]
• Improved: Table Design preview.
• Improved: Gutenberg block now uses Block API v3.
• Improved: DataTables toolbar alignment and colour contrast for accessibility.
```

```md [🔒 Security]
• Security: Improved security and data handling.
```

```md [🐛 Bug fixes]
• Fixed: Duplicating a DataTables table copies configuration but not row data.
• Fixed: Render styling in Datatables engine.
• Fixed: Drag & Drop tables row colours and cell alignment.
• Fixed: Border colour staying after turning off "Bordered table".
• Fixed: Hover colour now highlights a row together with its responsive breakpoint row.
```

:::

## Ninja Tables v5.2.17

*Released on September 15, 2026*

::: code-group

```md [🆕 New Features]
• Added: DataTables now supports Google Sheets and CSV files.
```

```md [🔧 Improvements]
• Improved: Sync Interval field now notes that the interval can be changed later.
• Improved: Translatable text across the plugin.
• Improved: Admin UI (moved admin notifications to side toasts, Select border and others).
• Improved: Frontend UI (proper spacing for FooTable custom filter checkboxes and radio buttons).
```

```md [🔒 Security]
• Security: Added a guard against a self-referencing cell shortcode. Props to Jakub Herman.
• Security: Added proper guards to enforce permission policy coverage.
```

```md [🐛 Bug fixes]
• Fixed: DataTables custom filter when visitor search was disabled.
```

:::

## Ninja Tables v5.2.14

*Released on August 21, 2026*

::: code-group

```md [🆕 New Features]
• Added: Support for post slugs in button links.
• Added: Support for advanced shortcode attributes in DataTables.
• Added: Confirmation notice when updating Fluent Forms tables.
```

```md [🔧 Improvements]
• Improved: Admin interface translation coverage.
• Improved: Fluent Forms integration by preventing duplicate submissions.
• Improved: Fluent Forms table loading states for Save and Update actions.
• Improved: Search placeholder translation support in multi-select dropdown filters.
• Improved: Accessibility across rendered tables to meet WCAG 2.1 AA standards.
• Improved: Default filtering and search behavior in DataTables.
• Improved: Custom filters now work consistently in both Classic and DataTables views.
• Compatibility: WordPress 7.1.
```

```md [🐛 Bug fixes]
• Fixed: File upload issues with Media Library and plugin uploads.
• Fixed: AJAX tables not rendering correctly in Elementor editor preview.
• Fixed: DataTables frontend editing now grants data permission for public users.
• Fixed: HTML column labels not displaying correctly in Stackable table view.
• Fixed: Filter dropdown options not updating immediately after table data changes.
```

:::

## Ninja Tables v5.2.13

*Released on August 3, 2026*

::: code-group

```md [🆕 New Features]
• Added: safeguards for outdated Ninja Tables Pro installations.
```

:::

## Ninja Tables v5.2.12

*Released on July 22, 2026*

::: code-group

```md [🔧 Improvements]
• Improved: Large table data exports smoothly to CSV/JSON.
• Improved: Updated shortcode limit filter behavior.
• Improved: Instant search typing on mobile/touch keyboards.
• Compatibility: PHP 8.4 deprecation notices.
```

```md [🐛 Bug fixes]
• Fixed: European decimal format in custom filter.
• Fixed: Data create/update dates now save correctly.
• Fixed: Frontend date/time picker.
• Fixed: Gutenberg block colour preview.
```

:::

## Ninja Tables v5.2.11

*Released on July 16, 2026*

::: code-group

```md [🔒 Security]
• Security: Fixes table data handling issue on the frontend.
```

:::

## Ninja Tables v5.2.10

*Released on July 9, 2026*

::: code-group

```md [🆕 New Features]
• Added: dynamic-select support for custom filters in DataTables mode.
• Added: accessibility labels for custom filter controls.
• Added: Rendering engine (DataTables/FooTable) indicator in the table list and settings.
```

```md [🔧 Improvements]
• Improved: Design Studio Styles panel spacing and rendering-settings UI.
• Improved: Sticky header support and keyboard accessibility for DataTables and FooTable engines.
• Improved: admin UI alignment and border issues.
```

```md [🔒 Security]
• Security: Added direct file access protection to installer service files.
• Security: Hardened against DOM/Stored XSS and direct file access.
```

```md [🐛 Bug fixes]
• Fixed: DataTables custom filters rendering in reverse order.
• Fixed: DataTables Progressive filter not refreshing dynamic-data selects.
• Fixed: custom filter labels showing placeholder text in DataTables mode.
• Fixed: SumoSelect crash for custom filters in DataTables mode.
• Fixed: multi-select and HTML column value issues in Inline Edit and the Add Data modal.
• Fixed: button text and WooCommerce HTML-field columns rendering as escaped text.
• Fixed: range filter not working when Pro is loaded before FooTable.
```

:::

## Ninja Tables v5.2.9

*Released on May 25, 2026*

::: code-group

```md [🔧 Improvements]
• Improved: Post-type validation on settings, FluentCart, and column-delete endpoints
• Improved: Access control for table row and post-meta operations
• Improved: Server-side validation for editable column fields
• Improved: Authentication checks for license management endpoints
• Improved: License management restricted to network admin on multisite
• Improved: Directory listing protection across all plugin directories
• Improved: Input validation on license key submissions
```

```md [🔒 Security]
• Improved: HTML sanitization for frontend table submissions
```

```md [🐛 Bug fixes]
• Fixed: Row query scoping by table_id in manual sort operations
• Fixed: Gutenberg block save now validates post type and user role
• Fixed: Content filtering for frontend table submissions
```

:::

## Ninja Tables v5.2.8

*Released on April 16, 2026*

::: code-group

```md [🆕 New Features]
• Added: DataTables support for table rendering.
```

```md [🔧 Improvements]
• Improved: Accessibility for custom filters.
```

:::

## Ninja Tables v5.2.7

*Released on February 4, 2026*

::: code-group

```md [🔒 Security]
• Security: Improved permissions for FluentCart table creation
```

:::

## Ninja Tables v5.2.6

*Released on January 27, 2026*

::: code-group

```md [🆕 New Features]
• Added: Bulk delete for tables
• Added: Trash and restore tables
• Added: Single-row modal view
• Added: Click to copy cell Content
```

```md [🔒 Security]
• Security: Limited ninja_table_info & ninja_table_cell access to public posts.
```

```md [🐛 Bug fixes]
• Fixed: Print issues with conditional formatting
• Fixed: Print issues with responsive breakpoints
• Fixed: FluentForm payment form warnings
• Fixed: FluentCart permalink issues
• Fixed: Drag & drop color picker issue
```

:::

## Ninja Tables v5.2.5

*Released on December 17, 2025*

::: code-group

```md [🔒 Security]
• Security: Improved OrderBy sanitization to prevent SQL injection.
```

:::

## Ninja Tables v5.2.4

*Released on November 27, 2025*

::: code-group

```md [🔧 Improvements]
• Improve: Stock visibility in FluentCart table
```

```md [🔒 Security]
• Security: Improved REST API sanitization to prevent SQL injection.
```

:::

## Ninja Tables v5.2.3

*Released on November 11, 2025*

::: code-group

```md [🆕 New Features]
• Added: Fluent Cart Product Table integration
• Added: WooCommerce Reviews table integration
• Added: WooCommerce average rating in products table
• Added: Separate progress bar & progress bar text color options
• Added: Vietnamese translation support
```

```md [🔧 Improvements]
• Improve: Excel formula support
• Improve: Single cart button action from table
• Improve: Pagination style in WooCommerce table
• Improve: Text-domains & data escaping
• Improve: WooCommerce bulk operations
• Tested: Full plugin via Plugin Check(PCP)
```

```md [🐛 Bug fixes]
• Fixes: WooCommerce multiple attributes variations duplicate issue
• Fixes: WooCommerce products comparison in stackable table
• Fixes: WooCommerce table theme conflict
• Fixes: WooCommerce dynamic column post meta display issue
• Fixes: Post table conditions date filter issue
• Fixes: Image clickable issue when no link is provided in drag & drop
• Fixes: Button hover issue on drag & drop
• Fixes: Fluent forms table Optional conditions issue
• Fixes: Progress bar style issue
```

:::

## Ninja Tables v5.2.2

*Released on August 1, 2025*

::: code-group

```md [🆕 New Features]
• Added: WooCommerce products comparison
• Added: WooCommerce bulk add to cart feature
```

```md [🔧 Improvements]
• Improve: Drag & drop table UI
```

```md [🐛 Bug fixes]
• Fixes: Google Sheets data fetching issue
• Fixes: All Table list showing issue after clear search value
• Fixes: Sorting control switch visibility issue in features tab
• Fixes: Remote CSV data not updating when CSV data changes
• Fixes: Selected Cell Column Background in Drag & Drop
• Fixes: Row hover border color issue
• Fixes: Total Tables count issue from All Tables Lists
• Fixes: List icon changing issue on list type change in drag & drop table
• Fixes: Font size change issue in drag & drop
• Fixes: Anchor tag link issue on notices
• Fixes: Multiple success notices for single action
• Fixes: Checkbox issues in Ninja Tables block
• Fixes: Cursor jumping issue in WP Editor
```

:::

## Ninja Tables v5.2.1

*Released on July 9, 2025*

::: code-group

```md [🔧 Improvements]
• Update: Framework Library
• Improve: Better performance for REST API
• Improve: Better Handling Database Queries
```

```md [🔒 Security]
• Security: fixed file handler issue (thanks to xbow.com)
```

:::

## Ninja Tables v5.1.1

*Released on June 17, 2025*

::: code-group

```md [🆕 New Features]
• Added: Tooltip on table title column
```

```md [🔧 Improvements]
• Improve: Column width in Table List
• Remove: Default 'table title' on Drag & Drop
```

```md [🐛 Bug fixes]
• Fixes: Last column delete Issue
• Fixes: Drag and drop Button/link issue
• Fixes: Drag and drop CSV/JSON import issue
• Fixes: Drag and Drop Selected cell color issue
• Fixes: Merged cell elements edit issue in Drag and Drop
• Fixes: Table design alternate row color issue
• Fixes: Drag and drop list element edit issue
• Fixes: Drag & drop text color box disappearing issue
• Fixes: Drag and drop rating filed issue
• Fixes: Drag & Drop responsive issue for imported JSON
• Fixes: Drag & Drop font size issue for imported JSON
• Fixes: Rating Notice Disappear Issue
```

:::

## Ninja Tables v5.1.0

*Released on June 2, 2025*

::: code-group

```md [🔧 Improvements]
• Update: Redesigned ui for modern look and better experience
```

:::

## Ninja Tables v5.0.23

*Released on April 20, 2025*

::: code-group

```md [🆕 New Features]
• Added: Gutenberg block for table style
```

```md [🐛 Bug fixes]
• Fixes: Rest api issue for some servere
• Fixes: file_get_contents issue in Google Sheet integration
• Fixes: #colspan# and Responsive Breakpoint issue
• Fixes: Formatted sql issues
• Fixes: ACF issue for WP post table issue
• Fixes: Fixes scrolling issues on drag and drop table
• Fixes: Drag & drop responsive issue for small devices
```

:::

## Ninja Tables v5.0.21

*Released on April 10, 2025*

::: code-group

```md [🐛 Bug fixes]
• Fixes: Csv/Json export issue
```

:::

## Ninja Tables v5.0.20

*Released on April 9, 2025*

::: code-group

```md [🐛 Bug fixes]
• Fixes: File upload issue
```

:::

## Ninja Tables v5.0.19

*Released on April 9, 2025*

::: code-group

```md [🆕 New Features]
• Added: First column sticky option
```

```md [🔧 Improvements]
• Update: Ninja Tables Framework v2.10.41
• Update: License API endpoint
```

```md [🔒 Security]
• Security: Updated Framework Library
```

```md [🐛 Bug fixes]
• Fixes: Hide empty items on responsive breakpoint issue
• Fixes: Order by date column issue
• Fixes: Colspan issue in frontend editing
• Fixes: Multi-select dropdown filter last item disappear issue on mobile
• Fixes: Clear all multi-select filter issue on mobile
• Fixes: Show time issue in frontend editing
• Fixes: Formatted text issue in drag & drop table
• Fixes: Duplicate td id issue in drag & drop table
```

:::

## Ninja Tables v5.0.18

*Released on January 20, 2025*

::: code-group

```md [🔧 Improvements]
• Improves: Csv import for existing & new table
```

:::

## Ninja Tables v5.0.17

*Released on January 1, 2025*

::: code-group

```md [🔒 Security]
• Fixes csv/google-sheets import XSS issue
```

:::

## Ninja Tables v5.0.16

*Released on December 5, 2024*

::: code-group

```md [🐛 Bug fixes]
• Fixes: Datetime casting issue
• Fixes: Breaking links issues
```

:::

## Ninja Tables v5.0.15

*Released on December 2, 2024*

::: code-group

```md [🔧 Improvements]
• Update Ninja Tables Framework
```

```md [🔒 Security]
• Fixes: Main menu display without capability checks issue
```

```md [🐛 Bug fixes]
• Fixes: Table builder text input null value issue
• Fixes: Manual sorting checkbox value saving issue
• Fixes: Frontend editing datetime format issue
• Fixes: Timezone issue for php 8.2
• Fixes: External CSV text/plain type issue
• Fixes: CSS appearing after table
• Fixes: Back slash appearing issue in table cell
```

:::

## Ninja Tables v5.0.14

*Released on September 20, 2024*

::: code-group

```md [🆕 New Features]
• Added: Filter hook to manage public AJAX table data access via URL
```

```md [🔧 Improvements]
• Improves: Multisite creation
```

```md [🐛 Bug fixes]
• Fixes: Responsive issue on tablet in drag & drop
```

:::

## Ninja Tables v5.0.13

*Released on August 13, 2024*

::: code-group

```md [🆕 New Features]
• Added: Chunk loading for wp post tables
• Added: Noreferrer attribute for button type column
• Added: Pickday date picker supported i18n string
```

```md [🔒 Security]
• Fixes: Security vulnerability issue with svg upload
```

```md [🐛 Bug fixes]
• Fixes: First of week for date picker
• Fixes: Woocommerce unpublished post appearing issue
• Fixes: lt, gt custom date filter issue
```

:::

## Ninja Tables v5.0.12

*Released on July 12, 2024*

::: code-group

```md [🐛 Bug fixes]
• Fixed: Csv import for php 8.3 & inside the table
• Fixed: Ajax table data loading issue
```

:::

## Ninja Tables v5.0.11

*Released on June 13, 2024*

::: code-group

```md [🆕 New Features]
• Added: Inline text editor for drag & drop table
```

```md [🔧 Improvements]
• Improved: Order by column sorting
• Improved: Import table functionality
• Improved: Secure ajax request data accessing through URL
```

```md [🐛 Bug fixes]
• Fixed: Total row count issue on table data
```

:::

## Ninja Tables v5.0.10

*Released on May 31, 2024*

::: code-group

```md [🔒 Security]
• Fixed: Security vulnerability issue on import
```

:::

## Ninja Tables v5.0.9

*Released on May 22, 2024*

::: code-group

```md [🔧 Improvements]
• Improved: All table list pagination count
```

```md [🐛 Bug fixes]
• Fixed: Style loading issue
```

:::

## Ninja Tables v5.0.8

*Released on May 16, 2024*

::: code-group

```md [🆕 New Features]
• Added: Netherlands language support
• Added: Table list sorting by post-title & ID
• Added: Netherlands language support
• Added: Improved: Template choose option for Drag & Drop table
• Added: Improved: Help & documentation page
• Added: Fixed: Target attribute spelling issue for drag & drop
```

```md [🔒 Security]
• Fixes: Added: Nonce validation for public ajax request
```

```md [🐛 Bug fixes]
• Fixes: Removed: Empty tfoot tag
• Fixes: Updated: column responsive breakpoints docs link
• Fixed: Excel formula rendering for multiple table in same page
• Fixed: Color loading issue on print
• Fixed: Duplicate style loading issue
```

:::

## Ninja Tables v5.0.7

*Released on January 25, 2024*

::: code-group

```md [🆕 New Features]
• Added permission check on preview
```

:::

## Ninja Tables v5.0.6

*Released on January 23, 2024*

::: code-group

```md [🔧 Improvements]
• Removed href if image doesn't have URL for drag & drop table
```

```md [🐛 Bug fixes]
• Fixes: Fixes CSV/JSON export permission issue
• Fixes post author name display issue in WooCommerce table
• Fixes cart & checkout button text save issue
• Fixes Custom filter number_range minus sing(-) issue
```

:::

## Ninja Tables v5.0.5

*Released on December 19, 2023*

::: code-group

```md [🔒 Security]
• Fixes: Fixes CSV/JSON export unauthorized access issue
```

```md [🐛 Bug fixes]
• Fixes: European number range filter issue with the use of transform value
• Fixes: Fixes external source pdf file download issue
• Fixes: Fixes text input strict mode filter for latin characters
• Fixes: Fixes transform value & specific row colors issue in print
```

:::

## Ninja Tables v5.0.4

*Released on October 4, 2023*

::: code-group

```md [🐛 Bug fixes]
• Fixes table colors issue
```

:::

## Ninja Tables v5.0.3

*Released on September 26, 2023*

::: code-group

```md [🆕 New Features]
• Adds Searchable Gutenberg block for add tables shortcode
• Adds Php 8x support
```

```md [🔧 Improvements]
• Improves drag & drop table progress bar percentage
• Improves drag & drop table column width increase 500 to 1000
```

```md [🐛 Bug fixes]
• Fixes Vue version conflict with other plugins
• Fixes Excel formula checkbox check & uncheck issue
• Fixes Fullwidth searcher issue on mobile device
• Fixes: Table caption update issue
• Fixes CSS appearance issue in accordion
• Fixes Force downloaded third party file from any url
• Fixes Multi-select dropdown filter last item disappear issue on mobile
• Fixes Drag and drop tables preview and margin issue
```

:::

## Ninja Tables v5.0.2

*Released on June 15, 2023*

::: code-group

```md [🆕 New Features]
• Added a dismissible option in the admin area for all notices
```

```md [🐛 Bug fixes]
• Fixes double slash issue form url
• Fixes collapse expand issue for frontend editing in responsive breakpoint mode
```

:::

## Ninja Tables v5.0.1

*Released on June 12, 2023*

::: code-group

```md [🆕 New Features]
• Added cross sign for delete notice
```

```md [🐛 Bug fixes]
• Fixes sorting icon color issue
```

:::

## Ninja Tables v5.0.0

*Released on June 8, 2023*

::: code-group

```md [🆕 New Features]
• Added current user post option for wp post table
• Added custom css & js for drag & drop table
```

```md [🔧 Improvements]
• Improves frontend editing input field validation
• Improves drag and drop table content editing
• Update plugin framework
• Update latest moment js library
```

```md [🐛 Bug fixes]
• Fixes Multi select number range filter issue
• Fixes property box design isue for wp post table
• Fixes accessibility issue for pagination
• Fixes media button issue for many themes & plugins
• Fixes sticky header issue
• Fixes strict mode custom filter issue for checkbox, radio
• Fixes font loading issue
```

:::

## Ninja Tables v4.3.5

*Released on April 20, 2023*

::: code-group

```md [🔒 Security]
• Fixes CSRF issuee
• Fixes XSS issue
```

:::

## Ninja Tables v4.3.4

*Released on February 8, 2023*

::: code-group

```md [🆕 New Features]
• Added a sorting option in the admin dashboard
• Added a few strings in the translation file
```

```md [🐛 Bug fixes]
• Fixes strict mode custom filter issue
• Fixes table sorting by date & time issue
• Fixes transform value escape date decimal(.) format issue
• Fixes external SQL query update issue
• Fixes image uploading issue for some themes
• Fixes filter selects issue
• Fixes drag and drop table shortcode issue for classic editor
• Fixes pointer issue
```

:::

## Ninja Tables v4.3.3

*Released on December 22, 2022*

::: code-group

```md [🆕 New Features]
• Added custom filter for escape 0 from google-sheets
• Added woocommerce default value selection
• Added clear all for dropdown multi select filter
• Added chinese simplified(zh_CN) language
• Added edit button in frontend for drag & drop table
• Added un-save data detector for drag & drop table
```

```md [🔧 Improvements]
• Updated docs link from wpmanageninja to ninjatables
• Increase table container max height for drag & drop table
```

```md [🐛 Bug fixes]
• Fixes chunk filter loading issue
• Fixes gt and lt issue for fraction
• Fixes hide_default_filter issue
• Fixes tag, taxonomy filters for wp-post provider
• Fixes empty row responsive breakpoints issue
• Fixes parse comma-separated number strict mode issue
• Fixes dropdown filter options case-sensitive Issue
• Fixes multiple number range filters issue
• Fixes print dialog closing issue
```

:::

## Ninja Tables v4.3.2

*Released on October 19, 2022*

::: code-group

```md [🆕 New Features]
• Added phpcs
```

```md [🔒 Security]
• Improves data sanitization
```

```md [🐛 Bug fixes]
• Fixes frontend loader notice issue
```

:::

## Ninja Tables v4.3.1

*Released on October 13, 2022*

::: code-group

```md [🆕 New Features]
• Added global importer for drag & drop table
```

```md [🐛 Bug fixes]
• Fixes responsive issue for drag & drop table
```

:::

## Ninja Tables v4.3.0

*Released on October 12, 2022*

::: code-group

```md [🆕 New Features]
• Added table column highlighter
• Added responsive view by column
```

```md [🔧 Improvements]
• Update table id integer to big integer
• Improved UI/UX
```

```md [🐛 Bug fixes]
• Fixes sticky header issue
• Fixes woocommerce custom product variations issue
```

:::

## Ninja Tables v4.2.3

*Released on August 10, 2022*

::: code-group

```md [🔧 Improvements]
• Improves NinjaTableClass.php
```

:::

## Ninja Tables v4.2.2

*Released on August 10, 2022*

::: code-group

```md [🔧 Improvements]
• Update readme file
```

```md [🐛 Bug fixes]
• Fixes an error for gravity forms
```

:::

## Ninja Tables v4.2.1

*Released on August 8, 2022*

::: code-group

```md [🆕 New Features]
• Added download attribute in button
• Added filter_selects multiple values for the same filter
• Added google-CSV, CSV & fluent-form chunk loader
• Added the class in responsive breakpoint
• Added fluent form payment details
```

```md [🔧 Improvements]
• Updated plugin docs help documentation
```

```md [🐛 Bug fixes]
• Fixes array_combine issue for google sheets
• Fixes php 8 required parameter deprecated notice
• Fixes woocommerce product stock status issue
• Fixes custom filter select gt & lt number
• Fixes frontend editing apply & add new popup issue
• Fixes file loading issue
```

:::

## Ninja Tables v4.2.0

*Released on June 22, 2022*

::: code-group

```md [🆕 New Features]
• Added frontend data loader rendering setting
• Adds drag and drop table builder
```

```md [🔧 Improvements]
• Updated plugin docs help documentation
```

```md [🐛 Bug fixes]
• Fixes google translator pagination issue
• Fixes a print issue
```

:::

## Ninja Tables v4.1.14

*Released on March 21, 2021*

::: code-group

```md [🐛 Bug fixes]
• Fix CSS Output issues
```

:::

## Ninja Tables v4.1.13

*Released on March 18, 2021*

::: code-group

```md [🔧 Improvements]
• Support for Raw HTMLs in table cells
```

```md [🔒 Security]
• Fix Data sanitization and esc_* functions
```

:::

## Ninja Tables v4.1.12

*Released on March 11, 2022*

::: code-group

```md [🔧 Improvements]
• UI improvements
```

```md [🐛 Bug fixes]
• Fix Data _esc issues
```

:::

## Ninja Tables v4.1.11

*Released on February 1, 2022*

::: code-group

```md [🆕 New Features]
• Adds global font style
```

```md [🔒 Security]
• Improves frontend editing sanitization
```

```md [🐛 Bug fixes]
• Fixes number range filter reset issue
```

:::

## Ninja Tables v4.1.9

*Released on January 27, 2022*

::: code-group

```md [🔒 Security]
• Improves data sanitization
```

:::

## Ninja Tables v4.1.8

*Released on January 27, 2022*

::: code-group

```md [🆕 New Features]
• Adds no follow option
• Adds font customization
• Adds time format option in the date field
```

```md [🔧 Improvements]
• Improves Admin UI
```

```md [🔒 Security]
• Improves data sanitization
```

```md [🐛 Bug fixes]
• Fixes Ace library issue
• Fixes CSV library issue
```

:::

## Ninja Tables v4.1.7

*Released on September 17, 2021*

::: code-group

```md [🆕 New Features]
• Added woocommerce product variations
```

```md [🐛 Bug fixes]
• Fixes date & date range filter manual input date search issue
• Fixes progressive filter filter_selects
• Fixes category post filter issue
• Fixes filter shortcode for AND logical operator and phrase filter
```

:::

## Ninja Tables v4.1.6

*Released on June 28, 2021*

::: code-group

```md [🐛 Bug fixes]
• Fixes CSV export & Print issues in frontend
• Fixes transform value reference shortcode
• Fixes filter table data print issue in frontend
• Fixes advance shortcode filters for filter_selects in the frontend
• Fixes searcher flick issue in frontend
• Fixes large data loading table hide issue in frontend
• Fixes custom filter checkbox & selects strict mode issue in frontend
• Fixes custom filter issue for a special characters in frontend
• Fixes custom filter number range input value issue in the frontend
• Fixes custom filter manual data multi select table hide issue in mobile device
• Fixes special character sorting issue
```

:::

## Ninja Tables v4.1.5

*Released on February 18, 2021*

::: code-group

```md [🐛 Bug fixes]
• Fixes value transformation on the admin page.
```

:::

## Ninja Tables v4.1.4

*Released on February 16, 2021*

::: code-group

```md [🔒 Security]
• Fixes AJAX data loading for the public nonce issue.
```

:::

## Ninja Tables v4.1.3

*Released on February 13, 2021*

::: code-group

```md [🆕 New Features]
• Adds transformed value sorting & filtering.
```

```md [🔧 Improvements]
• Improves formula support for European numbers.
```

```md [🐛 Bug fixes]
• Fixes exact match filtering for multi-select.
```

:::

## Ninja Tables v4.1.2

*Released on February 8, 2021*

::: code-group

```md [🐛 Bug fixes]
• Fixes calculation for European formatted numbers.
• Fixes frontend CSV export issue for accented characters.
• Fixes TablePress import order.
• Fixes elementor popup.
• Fixes WP latest jQuery update issues.
```

:::

## Ninja Tables v4.1.1

*Released on November 21, 2020*

::: code-group

```md [🐛 Bug fixes]
• Fixes Google Sheets data fetching issue.
• Fixes frontend pagination issue.
• Fixes frontend data transformation issue.
```

:::

## Ninja Tables v4.1.0

*Released on November 18, 2020*

::: code-group

```md [🆕 New Features]
• Adds default diacritics filter support.
```

```md [🐛 Bug fixes]
• Fixes for diacritics sorting.
• Fixes transform value on frontend.
• Fixes Google Sheets integration.
```

:::

## Ninja Tables v4.0.2

*Released on September 14, 2020*

::: code-group

```md [🐛 Bug fixes]
• Fixes client-side value transformation module
```

:::

## Ninja Tables v4.0.1

*Released on September 14, 2020*

::: code-group

```md [🔧 Improvements]
• Improves value transformation module.
```

```md [🐛 Bug fixes]
• Fixes transform value bug for Excel formula.
• Fixes regular search bugs for the string value.
• Fixes Semantic UI table's footer radius style.
```

:::

## Ninja Tables v4.0.0

*Released on September 12, 2020*

::: code-group

```md [🆕 New Features]
• Adds special characters (diacritics) search.
• Adds Ninja Charts for data visualization.
```

```md [🐛 Bug fixes]
• Fixes sticky header issue.
• Fixes table design issues.
• Fixes sorting issues on export.
• Fixes preload key requests for custom fonts.
• Fixes table filter for multiple instances on a page.
• Fixes SQL table bugs.
• Fixes pagination issues.
• Fixes remote CSV title issue.
• Fixes custom filters on Firefox.
• Fixes custom filter design issues.
• Fixes multi-select issues on Firefox.
• Fixes minor bugs and improves overall performance.
```

:::

## Ninja Tables v3.5.12

*Released on April 7, 2020*

::: code-group

```md [🐛 Bug fixes]
• Fixes shortcode defaults bug
```

:::

## Ninja Tables v3.5.11

*Released on March 23, 2020*

::: code-group

```md [🆕 New Features]
• Adds all tables sorting.
• Adds Jetpack lazy image compatibility.
• Adds Fluent Form meta fields to display.
• Adds cart and checkout button customization.
• Adds batch insert for CSV to avoid PHP memory issue.
• Adds filters and search to be included in the Print page.
• Adds removing image options in both the backend and frontend.
• Adds all chunk data loaded hooks for frontend ('ninja_table_all_chunk_loaded").
```

```md [🐛 Bug fixes]
• Fixes Safari ellipsis bug.
• Fixes custom CSS duplication.
• Fixes iPhone table width bug.
• Fixes inline edit caching bug.
• Fixes frontend editing focuses bug.
• Fixes Fluent Forms entry fetcher bug.
• Fixes global appearance settings bug.
• Fixes stackables for the latest jQuery.
• Fixes Fluent Form provider variable bug.
• Fixes conditional matching issues for sorting.
• Fixes Google CSV no results error, filter "ninja_tables_remote_csv_timeout".
```

:::

## Ninja Tables v3.5.10

*Released on December 27, 2019*

::: code-group

```md [🐛 Bug fixes]
• Fixes stackable tables on different devices.
• Fixes stackable tables tbody color issues.
• Fixes CSV import table bug.
```

:::

## Ninja Tables v3.5.9

*Released on December 26, 2019*

::: code-group

```md [🆕 New Features]
• Adds meta query filters.
```

```md [🔧 Improvements]
• Renders styles ahead of table load.
• Improves page speed issues.
• Improves print to allow customized styles.
• Improves front end editing.
```

```md [🐛 Bug fixes]
• Fixes import & export issues.
• Fixes Non-ASCII characters from Google Sheet issues.
• Fixes possible browser rendering issues.
• Fixes table duplicate issues.
• Fixes stackable tables to expand all issues.
• Fixes iOS rendering issues.
• Fixes custom filter loading issues.
• Fixes colored table with stackables issues.
• Fixes sticky header background issue.
```

:::

## Ninja Tables v3.5.8

*Released on November 9, 2019*

::: code-group

```md [🆕 New Features]
• Adds plain text export support for CSV.
• Adds Non-ASCII characters support for label filtering.
• Adds dynamic table ID placeholder for custom CSS.
```

```md [🐛 Bug fixes]
• Fixed Stackable table frontend editing bug.
• Fixed WooCommerce custom Buy Now button text.
• Fixed missing transform value rendering bug.
• Fixed sticky header bug.
• Fixed stackable table print issue.
• Fixed rowspan bug for paginated data.
```

:::

## Ninja Tables v3.5.7

*Released on August 28, 2019*

::: code-group

```md [🆕 New Features]
• Added filter and improvements
```

```md [🔧 Improvements]
• All Accessibility Issues fixed so far
• Filtering issue fixed for number range
• Date format bug fixed
• Spinner effect improved
• PHP warning fixed
• Number data type UX improved
```

:::

## Ninja Tables v3.5.5

*Released on June 20, 2019*

::: code-group

```md [🆕 New Features]
• Added inline editing for select fields
• Added table edit link from frontend
```

```md [🔧 Improvements]
• Overall Improvement for editing screen
• Data type issues fix
• Improved filter
```

:::

## Ninja Tables v3.5.2

*Released on July 13, 2019*

::: code-group

```md [🆕 New Features]
• Added Inline editing
```

```md [🔧 Improvements]
• Improve Table Rendering
```

```md [🔒 Security]
• Security Fixes
```

:::

## Ninja Tables v3.5.0

*Released on July 10, 2019*

::: code-group

```md [🔧 Improvements]
• Shortcode issue fixed on Ajax Data Table Rendering
• WCAG AA Compatibility issue fixed
• Improvements in Backend and data rendering
```

```md [🐛 Bug fixes]
• Fix issues for non-english languages
• Fix scroll to top issue
• Fix filtering issue
```

:::

## Ninja Tables v3.4.5

*Released on June 1, 2019*

::: code-group

```md [🔧 Improvements]
• Integrity issue resolved
• Expand issue resolved for stacks table
• Remove all cache option added
• Shortcode rendering issue resolved
```

```md [🐛 Bug fixes]
• Fix issue for csv export for backend
```

:::

## Ninja Tables v3.4.5

*Released on May 27, 2019*

::: code-group

```md [🆕 New Features]
• Added a few UI changes
```

```md [🐛 Bug fixes]
• Fix the Shortcode rendering issue
```

:::

## Ninja Tables v3.4.0

*Released on May 24, 2019*

::: code-group

```md [🆕 New Features]
• Added more filters for searching the data
```

```md [🔧 Improvements]
• Improved some design issues.
• Improve Multi-site support (100% support now)
• Internal code improvement
```

:::

## Ninja Tables v3.3.3

*Released on April 8, 2019*

::: code-group

```md [🔧 Improvements]
• Improve performance
```

```md [🐛 Bug fixes]
• Fix the default filter issue.
• Fix issue for search and transform value
• Fix the date rendering issue.
```

:::

## Ninja Tables v3.3.0

*Released on March 21, 2019*

::: code-group

```md [🆕 New Features]
• Added entry result counter
```

```md [🔧 Improvements]
• Improved table config and make it hookable
• improve asset loading
• Now the table complies with WCAG 2.1 AA
• Overall performance improvement
```

```md [🐛 Bug fixes]
• Fix the caption for the table
```

:::

## Ninja Tables v3.2.4

*Released on January 25, 2019*

::: code-group

```md [🔧 Improvements]
• Improve overall performance
```

```md [🐛 Bug fixes]
• Fix bug for Data sorting issues
```

:::

## Ninja Tables v3.2.3

*Released on January 19, 2019*

::: code-group

```md [🔧 Improvements]
• Improve Frontend Rendering
• Improve Data Sorting Issues
```

```md [🐛 Bug fixes]
• Fix bug for data export-import json
```

:::

## Ninja Tables v3.2.0

*Released on January 16, 2019*

::: code-group

```md [🆕 New Features]
• Added Global JS error handling. Now Ninja Tables will be initialized if other plugins throw JS errors on the front end.
• Added Advanced Css Classes for Table rows to styling.
• Added Performance improvement to load lots of data on frontend
```

```md [🔧 Improvements]
• Improved Table Import Export Feature
• Improve overall Admin UI
```

```md [🐛 Bug fixes]
• Fix Using Icon Markup in HTML Field
```

:::

## Ninja Tables v3.1.0

*Released on December 24, 2018*

::: code-group

```md [🆕 New Features]
• Added Stackable Table UI
• Added Default Table Configuration Option
```

```md [🔧 Improvements]
• Improve Table UI
• Improve overall Admin UI
• Editor Link bug fix for latest version of WordPress
```

```md [🐛 Bug fixes]
• Fix Intro Screen
```

:::

## Ninja Tables v3.0.6

*Released on November 28, 2018*

::: code-group

```md [🔧 Improvements]
• Improve Other Improvements
```

```md [🐛 Bug fixes]
• Fix WP FluentForm Integration
```

:::

## Ninja Tables v3.0.5

*Released on November 26, 2018*

::: code-group

```md [🆕 New Features]
• Add Gutenberg Support (Dedicated Gutenberg Table Block Added)
```

```md [🔧 Improvements]
• Improve WP Fluent Form integration
• Date Sorting bug fix
• Internal Improvements
```

```md [🐛 Bug fixes]
• Fix CSV upload bug
• Fix Alignment Issue for table headers
```

:::

## Ninja Tables v3.0.0

*Released on November 19, 2018*

::: code-group

```md [🆕 New Features]
• Added WP Fluent Form integration (this is a big feature).
• Add table UI bug fixes.
• Added more styling and table design options.
```

```md [🔧 Improvements]
• This is a major version release but it works with previous versions. Feel free to upgrade this version from any previous version
• We have worked over 1 month (200+ hours | 2 developers) to bring this version, we hope you will enjoy the features.
```

```md [🐛 Bug fixes]
• Fix issue for pagination and sorting settings save issue
```

:::

## Ninja Tables v2.4.1

*Released on October 8, 2018*

::: code-group

```md [🔧 Improvements]
• Make color picker more useful
• Few UI and UX bug fix
• Update Nag bug fix
```

```md [🐛 Bug fixes]
• Fix Table Search Dropdown UI issue for some theme
```

:::

## Ninja Tables v2.4.0

*Released on October 5, 2018*

::: code-group

```md [🆕 New Features]
• Added Multisite Compatibility
• Added Feature custom Filters
```

```md [🔧 Improvements]
• Optimize for large amount of Data Tables
• Now You can add column from Table Rows Screen
• Sorting Bug fixed for undefined values
• Typo Fixed
• Estimated Work hour for this release: 120 Human hours
• Estimated Coffee consumed: 103 (Thanks to Chanchal)
```

:::

## Ninja Tables v2.3.4

*Released on August 11, 2018*

::: code-group

```md [🆕 New Features]
• Added Design Suggestion on Table Design Tab
```

```md [🐛 Bug fixes]
• Fix Sorting Issue
• Fix Table Demo Preview for Non-Admin Users
```

:::

## Ninja Tables v2.3.3

*Released on August 9, 2018*

::: code-group

```md [🐛 Bug fixes]
• Fix bug for date-type columns
```

:::

## Ninja Tables v2.3.0

*Released on August 2, 2018*

::: code-group

```md [🐛 Bug fixes]
• Fixed bug for rendering multiple table in a single page
• Fix bug for column width and header text alignment
• Fix bug for table not rendering issue
```

:::

## Ninja Tables v2.2.6

*Released on August 1, 2018*

::: code-group

```md [🆕 New Features]
• Added Design studio for table to colorize tables visually. Now you can change settings and see instance preview
• Added Duplicate Row Features
• Added feature to import table from "Ultimate Tables"
• Added feature to import a table from "Data Tables Generator by Supsystic"
• Added Permission for User Role based. You can assign a custom role now.
```

```md [🔧 Improvements]
• It's a big update with lots of improvement
• Re-Arrange Table Config Components to make things easier.
• You can change column configuration from table rows tab now
```

```md [🐛 Bug fixes]
• Fix a few CSS bugs for table cell text wrap issues
```

:::

## Ninja Tables v2.1.1

*Released on April 28, 2018*

::: code-group

```md [🆕 New Features]
• Added more customization Options on Advanced Settings
• Added Select-Options for data
```

```md [🐛 Bug fixes]
• Fix Table sorting for HTML Elements
```

:::

## Ninja Tables v2.1.0

*Released on April 24, 2018*

::: code-group

```md [🔧 Improvements]
• Better Table Rendering
```

```md [🐛 Bug fixes]
• Fix Table sorting issues
```

:::

## Ninja Tables v2.0.9

*Released on April 16, 2018*

::: code-group

```md [🆕 New Features]
• Added Shortcode support to table cells
• Add Support for colspan feature to table header
• Added Custom Color Alpha
• Add a feature to make table cells as vertical center
```

:::

## Ninja Tables v2.0.8

*Released on April 13, 2018*

::: code-group

```md [🆕 New Features]
• Added Table Styling for header element
• Added Cell-Merging Feature for Pro Version
• Added Legacy Table Support
```

```md [🔧 Improvements]
• Date and Html sorting bug fix
```

:::

## Ninja Tables v2.0.4

*Released on April 12, 2018*

::: code-group

```md [🔧 Improvements]
• Date Field Support
• Iframe support on a table cell
• HTML sorting support
• Improved CSV upload
• Import From Table Press Bug Fix
```

:::

## Ninja Tables v2.0.3

*Released on April 9, 2018*

::: code-group

```md [🔧 Improvements]
• Enhanced Support Non-Unicode Language for CSV import
• Overall improvement for admin panel UI
```

:::

## Ninja Tables v1.9.9

*Released on April 1, 2018*

::: code-group

```md [🔧 Improvements]
• Non-Unicode Language Support for import
• Table Description update fix
```

```md [🐛 Bug fixes]
• Fix for TablePress Plugin
```

:::

## Ninja Tables v1.9.8

*Released on March 31, 2018*

::: code-group

```md [🔧 Improvements]
• Edit Support for restricted column ID
```

:::

## Ninja Tables v1.9.7

*Released on March 31, 2018*

::: code-group

```md [🆕 New Features]
• Added RTL Support
```

```md [🔧 Improvements]
• CSS Fix for Safari
• Table sorting bug fix
• Improved table data caching
```

:::

## Ninja Tables v1.9.5

*Released on March 21, 2018*

::: code-group

```md [🆕 New Features]
• Added Caching Mechanism to load the table data faster
• Added Table Data Filter by shortcode
```

```md [🔧 Improvements]
• Make the custom table mariadb compitable
• Remove Conflicts with elementor
```

```md [🐛 Bug fixes]
• Fix csv and json data import bug
```

:::

## Ninja Tables v1.9.0

::: code-group

```md [🆕 New Features]
• Added unlimited color schema generator with add on.
• Added media upload with add on in table cells.
```

```md [🔧 Improvements]
• Upgraded the admin panel slick.
• More add-on compatible.
```

:::

## Ninja Tables v1.8.4

::: code-group

```md [🐛 Bug fixes]
• Fix conflicts with jetpack notification components
```

:::

## Ninja Tables v1.8.3

::: code-group

```md [🐛 Bug fixes]
• Fix table sorting by column values
```

:::

## Ninja Tables v1.8.2

::: code-group

```md [🔧 Improvements]
• Improve html element vuejs component
```

```md [🐛 Bug fixes]
• Fix html elements loading
```

:::

## Ninja Tables v1.8.0

::: code-group

```md [🆕 New Features]
• Added WordPress Native HTML editor to the table.
• Added Number Type Table Column.
• Added Live Preview, Now users can preview Demo
```

```md [🔧 Improvements]
• Sorting table data by column.
• Number type Sorting added.
```

:::

## Ninja Tables v1.5.0

::: code-group

```md [🆕 New Features]
• Added tinymce button to insert the shortcode
```

:::

## Ninja Tables v1.3.0

::: code-group

```md [🆕 New Features]
• Added shortcodes support in table cells
```

:::

## Ninja Tables v1.2.0

::: code-group

```md [🔧 Improvements]
• Improve speed
• Support for WP latest version
```

:::

## Ninja Tables v1.1.3

::: code-group

```md [🆕 New Features]
• Add Support for older WP versions
```

```md [🔧 Improvements]
• Improve TablePress Import
```

:::

## Ninja Tables v1.1.0

::: code-group

```md [🆕 New Features]
• Added contextual Tutorial link.
```

```md [🔧 Improvements]
• Improve TablePress Import UX.
• Refactor how foot tables render in frontend js.
• Overall UX improvement.
```

:::

## Ninja Tables v1.0.0

::: code-group

```md [🔧 Improvements]
• Initial First version
```

:::
