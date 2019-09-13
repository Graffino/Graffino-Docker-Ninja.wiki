Ninja also includes a WordPress theme development workflow.
This feature was designed to be separate from the frontend stuff.

* [Prerequisites](#prerequisites)
* First Steps
* Installing WordPress
* Theme Development
* Plugin Installation
* Database Dump
* Database Migration

***

### Prerequisites

First of all you'll need [Composer](https://getcomposer.org/) installed globally on your system.
You'll also need [MariaDB](https://mariadb.org/) and an [Apache](https://httpd.apache.org/) server running on your computer.

***

### First Steps

Copy the `.env.example` found in the project root as `.env` and enter your variables.

Example:

```bash
THEME_NAME = ninja-theme
THEME_URL = https://ninja.graffino.dev


DB_HOST = localhost
DB_NAME = ninja
DB_USER = root
DB_PASSWORD =

DB_MIGRATION = latest

DEBUG = true
```

For `THEME_URL`, you need to provide an existing virtual host and Browsersync will wrap it with a proxy URL to view your website.

After configuring the environment variables just run
`yarn run wp-setup`

This will install WordPress in the `dist-wp` directory.

***

