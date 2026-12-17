# Zapp

**A lightweight, Laragon-style local development stack for Windows — in one window.**

PHP version switching, Apache, MySQL, phpMyAdmin and Node apps with no Windows services and no manual binary setup. Download the installer, install the versions you want with one click, and Zapp wires everything together: PHP into Apache, every project folder into `<name>.test`, and MySQL running from its own data folder.

![Zapp dashboard](docs/screenshot-dashboard.png)

---

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Install](#install)
- [First run](#first-run)
- [Using Zapp](#using-zapp)
  - [Dashboard](#dashboard)
  - [PHP](#php)
  - [Apache](#apache)
  - [Sites](#sites)
  - [Quick install](#quick-install)
  - [MySQL](#mysql)
  - [phpMyAdmin](#phpmyadmin)
  - [HTTPS](#https)
  - [Node apps](#node-apps)
  - [Network tools](#network-tools)
  - [Logs](#logs)
  - [Settings](#settings)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)
- [Not included (yet)](#not-included-yet)
- [Developer](#developer)
- [License](#license)

## Features

| Area | What you get |
| --- | --- |
| **PHP** | Several versions side by side, one-click install and switching, extension toggles that are verified with PHP itself, phpinfo in the app and in the browser |
| **Apache** | One-click install, start / stop / restart, automatic virtual hosts for every project folder, live log tail |
| **MySQL** | Portable server with its own data folder, start / stop, real root password change, create and drop databases, table and size overview, SQL console with a result grid |
| **phpMyAdmin** | Installed from the app and served at `http://localhost/phpmyadmin/`, follows your MySQL port, reinstall or remove in one click |
| **Sites** | Create projects, automatic `<name>.test` domains, Laravel/Symfony `public/` detection, enable/disable per site, one-click hosts sync, open folder / open in browser |
| **Quick install** | Laravel, WordPress, Symfony, CodeIgniter 4, blank PHP or static HTML in one click — WordPress even gets its database and `wp-config.php` |
| **HTTPS** | Built-in local certificate authority; trust it in one click and every site works over `https://`, with optional HTTP → HTTPS redirect and automatic renewal |
| **Node apps** | Add any folder, auto-detected dev command, per-app port, start / stop / restart, auto-start at launch, live logs |
| **Network** | Live DNS lookup (A, AAAA, CNAME, MX, NS, TXT) and your public IP with ISP and location |
| **Comfort** | Light and dark themes, accent color picker, tray icon, start with Windows, system checks (ports, VC++ runtime), logs viewer with search and follow mode |

## Requirements

- **Windows 10 / 11 (64-bit)**
- **Microsoft Visual C++ 2015–2026 Redistributable (x64)** — Zapp checks for it on the Dashboard and can install it for you
- **Administrator rights** for exactly two things:
  - writing the hosts file when you press **Sync hosts** (Windows shows the UAC prompt)
  - running Apache on port 80 — switch to `8080` in Settings to avoid it altogether

Trusting the local HTTPS certificate does **not** need admin.

## Install

1. Run `Zapp-0.1.0-Setup.exe` and pick a folder (for example `D:\zapp`).
2. If SmartScreen appears, choose **More info → Run anyway** (the build is not code-signed).
3. Finish the setup. It adds **Zapp** to **Settings → Apps**, plus Start Menu and desktop shortcuts.

The installer is per-user, so it never asks for admin and never touches `Program Files`.

Your stack lives in a single folder — by default `%USERPROFILE%\Zapp`, with websites in `%USERPROFILE%\Zapp\www`. You can choose another folder during setup or later in **Settings → Paths**.

## First run

1. **PHP** → install a version (8.4 is a safe default). It becomes active automatically.
2. **Apache** → **Install**. Zapp writes a configuration that points Apache at the active PHP.
3. **MySQL** → **Install** → **Initialize data dir** (once) → **Start**.
4. **Dashboard** → **Start all** → open `http://localhost/`.

Port 80 already taken? Go to **Settings → Network → HTTP port** and set `8080`. All virtual hosts are updated automatically.

## Using Zapp

### Dashboard

Shows the state of everything Zapp manages and gives you the one-click controls you need most:

- **Start all**, and **Stop all** / **Restart all** while the services are running
- Shortcuts to `http://localhost/`, phpMyAdmin and phpinfo
- A system check for the VC++ runtime and the ports Zapp needs
- Quick install, so you can create your first project without leaving the page

### PHP

- **Install** any listed version, or keep several installed and switch between them with one click.
- **Extensions** lists every extension available in the active version with an on/off toggle. If PHP rejects one, the previous setting is restored and you see PHP's real error — nothing is left broken.
- **phpinfo** opens either inside the app (`php -i`, no server needed) or in the browser at `http://localhost/phpinfo/`, so you can see exactly what your projects get.
- **php.ini** opens the active version's configuration file if you want to look at or edit it by hand.

### Apache

- **Install**, **Start**, **Stop**, **Restart** and **Test configuration**.
- Virtual hosts for every project folder, generated for you — nothing to edit by hand.
- **Logs** tail the Apache error and access logs.
- Switching PHP versions is picked up after a restart of Apache.

### Sites

A site is simply a folder in your websites folder. Zapp gives it a domain automatically:

1. Type a name such as `my-app` and press **Create** — a minimal PHP page is created and the site becomes `my-app.test`.
2. Press **Sync hosts** once (accept the UAC prompt), then open `http://my-app.test/`.
3. Any folder you add to the websites folder by hand shows up as a site too — press **Refresh** to pick it up.

Other things you can do per site:

- **Enable / disable** a site without deleting it
- **Open folder** or **Open in browser** directly from the list
- Change the **domain suffix** (`.test` by default) in Settings — every site follows
- If a project has no index file at its root but has `public/`, `public_html/`, `www/`, `web/`, `html/` or `htdocs/`, Zapp serves that subfolder instead — so Laravel and Symfony projects work out of the box

The **websites folder** can point at an existing projects folder such as `D:\laragon\www` (**Settings → Paths**).

Zapp also writes a home page for `http://localhost/`: a stack overview with version chips, phpMyAdmin and phpinfo buttons, your ports and a searchable list of every project (press `/` to search). It has its own light/dark switch, and your own `index.php` / `index.html` is never replaced.

### Quick install

Create a working project without leaving the app. Enter a name (or leave it empty to use the suggestion) and pick a recipe:

| Recipe | What you get |
| --- | --- |
| **Laravel** | A fresh Laravel project, served from `public/` |
| **WordPress** | WordPress with its own database and a generated `wp-config.php` |
| **Symfony** | A Symfony skeleton project, served from `public/` |
| **CodeIgniter 4** | A CodeIgniter 4 application |
| **Blank PHP** | One styled `index.php` linked to the Zapp home page |
| **Static HTML** | A responsive `index.html` with no server-side code |

Every recipe becomes a site with its domain immediately (restart Apache if it is running, and press **Sync hosts** once for a brand-new domain). Composer-based recipes can take a few minutes the first time; progress and errors are shown on the card.

### MySQL

- **Install**, **Initialize data dir** (only once), **Start** / **Stop**.
- **Change password** changes the root password on the running server and verifies it by logging in again — you get an error instead of a locked-out database. Leave both fields empty to remove the password.
- **Databases**: create and drop databases and see a table count and size overview.
- **SQL console**: run queries and read the results in a grid.
- **Copy .env snippet** gives you the connection values for your project's `.env`.

The data folder lives inside your Zapp root, so backing it up means copying one folder.

### phpMyAdmin

**MySQL → phpMyAdmin → Install** downloads phpMyAdmin and serves it at `http://localhost/phpmyadmin/` (or `http://localhost:8080/phpmyadmin/` if you changed the port). It follows your MySQL port and root password automatically, and you can reinstall or remove it with one click.

### HTTPS

**Settings → HTTPS → Serve sites over HTTPS** creates a private certificate authority and a certificate on your machine — no internet, no OpenSSL, nothing to download.

- **Trust certificate** adds it to your Windows user account (no UAC), so Chrome and Edge show a padlock.
- Every site gets `https://`, including new ones — the certificate is renewed and Apache restarted automatically when you add a site or change a domain suffix.
- **Redirect HTTP to HTTPS** sends port 80 visitors to the secure URL.
- **Renew** issues a fresh certificate; the expiry date is shown in Settings. Firefox keeps its own store, so import the certificate file there if you need to.

Port 443 taken? Set **Settings → Network → HTTPS port** to `8443` and use `https://localhost:8443/`.

![HTTPS settings](docs/screenshot-https.png)

### Node apps

Add any folder and Zapp detects how to run it (`npm run dev`, `npm start` or `node index.js`). Each app gets:

- its own port, passed to the app in the `PORT` environment variable
- start / stop / restart with the whole process tree
- live logs
- auto-start when Zapp launches, if you want it

### Network tools

- **DNS lookup** answers as you type: A, AAAA, CNAME, MX, NS and TXT records for any domain or URL, showing the value, TTL and which resolver replied.
- **Public IP** shows the address the internet sees, with ISP and location.

Both are free, need no API key and store nothing.

![Network tools](docs/screenshot-network.png)

### Logs

One place for Apache, MySQL, Node and per-site logs — filter by service, search, and follow new lines as they arrive.

### Settings

| What | Where |
| --- | --- |
| Stack root and websites folder | **Paths** |
| HTTP / HTTPS / MySQL ports | **Network** |
| Theme (Light / Dark / System) and accent color | **Appearance** |
| HTTPS certificate, trust and redirect | **HTTPS** |
| Start with Windows, tray behavior | **General** |
| Version and developer details | **About Zapp** |

Default ports: Apache `80` (HTTPS `443`), MySQL `3306`. Changing a port updates every site and service automatically.

## Screens

| PHP versions | Apache & virtual hosts |
| :---: | :---: |
| ![PHP tab](docs/screenshot-php.png) | ![Apache tab](docs/screenshot-apache.png) |

| Sites | MySQL & phpMyAdmin |
| :---: | :---: |
| ![Sites tab](docs/screenshot-sites.png) | ![MySQL tab](docs/screenshot-mysql.png) |

| Node apps | Settings |
| :---: | :---: |
| ![Node apps tab](docs/screenshot-node.png) | ![Settings page](docs/screenshot-settings.png) |

| The `http://localhost/` home page | Dark mode |
| :---: | :---: |
| ![localhost page](docs/screenshot-localhost.png) | ![Dashboard in dark mode](docs/screenshot-dashboard-dark.png) |

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Windows SmartScreen blocks the installer | The build is unsigned. Choose **More info → Run anyway**. |
| `Port 80 is already in use` | IIS, Skype or another Apache is using it. Stop it, or set the HTTP port to `8080` in Settings. |
| Apache exits immediately / `0xc0000135` | The VC++ runtime is missing. Dashboard → system check → **Install runtime**. |
| Apache runs but pages show 403 | The folder must exist in the websites folder. Press **Refresh** in Sites to regenerate the configuration. |
| `my-app.test` does not resolve | Press **Sites → Sync hosts**, accept the UAC prompt, then run `ipconfig /flushdns`. Some VPN or DNS tools override the hosts file — disable them temporarily. |
| `ERROR 1045 ... Access denied for user 'root'` | The saved password differs from the server. Start MySQL and set the password you want in **MySQL → Change password**. |
| MySQL fails to start | Port 3306 may be in use, or antivirus is locking the data folder. Try another port and exclude the Zapp folder from real-time scanning. |
| MySQL says it is still starting | The first start after an upgrade can take a couple of minutes. Wait and check the MySQL tab again. |
| PHP code is shown as text | Apache was not restarted after switching PHP versions. |
| `Unable to load dynamic library` in PHP | Press **php.ini** in the PHP tab (or reinstall the version) and restart Apache. |
| An extension toggle is rejected | That extension needs libraries your machine does not have. Zapp restored the previous setting; the message shows PHP's error. |
| phpMyAdmin shows 404 | Install it from **MySQL → phpMyAdmin**, then make sure Apache is running. |
| phpMyAdmin says “Cannot log in to the MySQL server” | MySQL is stopped, or its port changed. Start MySQL and check **Settings → Network → MySQL port**. |
| A project shows a file list instead of the app | The folder has no index file in its root or in `public/`. Add `index.php` / `index.html`, or use the front controller folder. |
| `npm` is not found in a Node app | Node.js must be installed and on `PATH`. Check with `node -v` in a terminal. |
| `Port 443 is already in use` when enabling HTTPS | IIS, another Apache or a VPN is holding 443. Stop it, or set the HTTPS port to `8443`. |
| Browser says “Not secure” on an HTTPS site | The certificate is not trusted yet: **Settings → HTTPS → Trust certificate**. Firefox needs the certificate imported into its own store. |
| A new site shows a certificate warning | Press **Renew** in HTTPS settings, then reload the page. |

## Uninstall

Use **Uninstall Zapp.exe** in the install folder, or **Settings → Apps → Zapp** in Windows.

Only the app itself is removed. Your downloaded PHP, Apache and MySQL versions, phpMyAdmin and your MySQL databases stay in the install folder, so a reinstall does not mean downloading everything again. Delete the folder by hand when you want that space back. Your websites and your settings are never touched.

## Not included (yet)

- MariaDB, PostgreSQL, Redis, a mail catcher
- MySQL user management UI
- A different PHP version per site (one active version, like Laragon's default mode)

## Developer

**Buddhika Chathuranga** — Senior Software Engineer, Serverclub (Pvt) Ltd.

- GitHub: [github.com/chathucreations](https://github.com/chathucreations)
- The same details appear in the app under **Settings → About Zapp** and on the installer.

## License

MIT.
