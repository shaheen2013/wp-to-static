# WordPress To Static HTML

A WordPress plugin by Mediusware that exports posts and pages as static HTML.

## Features

- Export a single post or page from its row actions
- Bulk export, filtered by post type, author, category and date
- Saves the page's styles and other assets with the HTML and packs the result for download

## Requirements

- WordPress 6.2 or later
- PHP 8.0 or later (the code uses constructor property promotion)
- A license key. Export runs through the hosted service at `makewpstatic.com`.

## Installation

1. Copy this repository to `wp-content/plugins/wp-to-static`.
2. Activate **WordPress To HTML** in the admin.
3. Enter your email and license key on the plugin's dashboard.

Exported files are saved in `wp-content/uploads/mw-static`.
