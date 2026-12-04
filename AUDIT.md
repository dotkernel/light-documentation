# Content Audit: docs/book/v1 and dotkernel.com/light.md vs. dotkernel/light

This audit compares the content of `docs/book/v1` in this repository, and of
`/var/www/html/dotkernel/dotkernel.com/public/light.md`, against the source of truth:
the default branch (`1.0`) of [dotkernel/light](https://github.com/dotkernel/light),
cloned at commit `aad9c16aa4151593a57039e837827da07c567b33` (2026-09-18), which sits one
merge commit ahead of tag `1.5.0`.

No files were changed as part of this audit. Each item below lists the current
(`Before`) content and the proposed (`After`) content.

## 1. `docs/book/v1/introduction.md` — page title capitalization

The official product name is capitalized "Dotkernel Light" everywhere in the source
of truth (README title, `light.md` title, `composer.json` description), but this
page's H1 lowercases "light".

**Before:**

```markdown
# Dotkernel light
```

**After:**

```markdown
# Dotkernel Light
```

## 2. `docs/book/v1/introduction.md` — mismatched PHP version badge

The PR that unpinned this badge from release `1.2.0` (`d878817`) kept it on the
`packagist/php-v` endpoint. `README.md` in the source of truth has since moved to a
different endpoint, `packagist/dependency-v/.../php`, so the two badges no longer
point at the same shields.io image.

**Before:**

```markdown
![PHP from Packagist](https://img.shields.io/packagist/php-v/dotkernel/light)
```

**After:**

```markdown
![Packagist Dependency Version](https://img.shields.io/packagist/dependency-v/dotkernel/light/php)
```

## 3. `docs/book/v1/introduction.md` — missing badges present in README

`README.md` carries two badges this page does not: the "Build Assets" workflow
badge, and the static "PHPStan level 8" badge.

**Before:**

```markdown
[![Continuous Integration](https://github.com/dotkernel/light/actions/workflows/continuous-integration.yml/badge.svg?branch=1.0)](https://github.com/dotkernel/light/actions/workflows/continuous-integration.yml)
[![codecov](https://codecov.io/gh/dotkernel/light/graph/badge.svg?token=UpVJ5ELvfZ)](https://codecov.io/gh/dotkernel/light)
[![Qodana](https://github.com/dotkernel/light/actions/workflows/qodana_code_quality.yml/badge.svg)](https://github.com/dotkernel/light/actions/workflows/qodana_code_quality.yml)
[![PHPStan](https://github.com/dotkernel/light/actions/workflows/static-analysis.yml/badge.svg?branch=1.0)](https://github.com/dotkernel/light/actions/workflows/static-analysis.yml)
```

**After:**

```markdown
[![Continuous Integration](https://github.com/dotkernel/light/actions/workflows/continuous-integration.yml/badge.svg?branch=1.0)](https://github.com/dotkernel/light/actions/workflows/continuous-integration.yml)
[![codecov](https://codecov.io/gh/dotkernel/light/graph/badge.svg?token=UpVJ5ELvfZ)](https://codecov.io/gh/dotkernel/light)
[![Qodana](https://github.com/dotkernel/light/actions/workflows/qodana_code_quality.yml/badge.svg)](https://github.com/dotkernel/light/actions/workflows/qodana_code_quality.yml)
[![Build Assets](https://github.com/dotkernel/light/actions/workflows/build-assets.yml/badge.svg?branch=1.0)](https://github.com/dotkernel/light/actions/workflows/build-assets.yml)

[![PHPStan](https://github.com/dotkernel/light/actions/workflows/static-analysis.yml/badge.svg?branch=1.0)](https://github.com/dotkernel/light/actions/workflows/static-analysis.yml)
![PHPstan Level](https://img.shields.io/badge/PHPStan-level%208-brightgreen)
```

## 4. `docs/book/v1/how-tos/routing.md` — brand name capitalization

The product is spelled "Dotkernel" (one capital letter) everywhere else in both
this documentation set and the source of truth. This page camel-cases it.

**Before:**

```markdown
In our current implementation we are using request handlers instead of controllers in order for DotKernel to comply with the PSR-15 standard.
```

**After:**

```markdown
In our current implementation we are using request handlers instead of controllers in order for Dotkernel to comply with the PSR-15 standard.
```

## 5. `docs/book/v1/how-tos/edit-top-menu.md` — wrong wrapper element for the top menu

The example wraps the `navbarHeader` menu in a `<div class="menu" id="navbarHeader">`.
In the shipped `src/App/templates/layout/default.html.twig`, the element with that
id carries Bootstrap's collapse classes instead:

```twig
<div class="collapse navbar-collapse" id="navbarHeader">
```

**Before:**

```markdown
<div class="menu" id="navbarHeader">
    <ul class="navbar-nav mr-auto">
      ...
    </ul>
</div>
```

**After:**

```markdown
<div class="collapse navbar-collapse" id="navbarHeader">
    <ul class="navbar-nav mr-auto">
      ...
    </ul>
</div>
```

## 6. `docs/book/v1/how-tos/bundle-static-modules.md` and `manage-assets.md` — undocumented `images/app/` subfolder

Both pages describe the `images` folder as being copied straight from
`src/App/assets/images` into the `public` folder, the same way `fonts` is. In the
actual `vite.config.js`, the `viteStaticCopy` targets differ:

```js
{ src: 'App/assets/fonts/**/*',  dest: 'fonts',       rename: { stripBase: 3 } },
{ src: 'App/assets/images/**/*', dest: 'images/app/', rename: { stripBase: 3 } },
```

Fonts land flat under `public/fonts/`, but images always land under `public/images/app/`
(confirmed by the built `public/images/app/` directory, and by the `asset('images/app/...')`
calls already used correctly in `default.html.twig`, `edit-footer.md` and
`twitter-opengraph-cards.md`). Neither `bundle-static-modules.md` nor `manage-assets.md`
mentions the `app/` segment, so a reader who registers a new module's assets folder
following these two pages alone would reference the wrong path.

**Before** (`bundle-static-modules.md`):

```markdown
Initially, Vite is configured to delete and rebuild the contents of these folders from the `public` folder:

- css
- fonts
- images
- js

The folders are populated from their counterparts in `src/App/assets`.
```

**After:**

```markdown
Initially, Vite is configured to delete and rebuild the contents of these folders from the `public` folder:

- css
- fonts
- images
- js

The folders are populated from their counterparts in `src/App/assets`, with one exception:
images are copied into `public/images/app/`, not `public/images/` directly, so template
references look like `{{ asset('images/app/logo.svg') }}`. `fonts` has no such prefix and
is copied flat into `public/fonts/`. See `vite.config.js` for the exact mapping.
```

## 7. `docs/book/v1/installation/getting-started.md` — outdated AlmaLinux WSL guide

This page links to a `dotkernel.com` blog post for AlmaLinux **9**. The rest of the
current documentation set — `installation/running-the-application.md` — and the
source-of-truth `README.md` both point to the AlmaLinux **10** setup guide instead.

**Before:**

```markdown
> If you are using Windows as OS on your machine, you can use WSL2 as development environment.
>
> Read more on [dotkernel.com](https://www.dotkernel.com/php-development/almalinux-9-in-wsl2-install-php-apache-mariadb-composer-phpmyadmin/).
```

**After:**

```markdown
> If you are using Windows as OS on your machine, you can use WSL2 as development environment.
>
> Currently we provide a distro implementation for [AlmaLinux 10](https://docs.dotkernel.org/development/v2/setup/installation/).
```

## 8. `docs/book/v1/how-tos/bundle-static-modules.md` — imprecise Node.js version requirement

`package.json` declares `"node": "^20.19.0 || >=22.12.0"`. Saying "Node.js v20" as
the minimum implies any 20.x build qualifies, but 20.0–20.18 do not, and this phrasing
also omits that 21.x is unsupported while 22.12+ is.

**Before:**

```markdown
> Prerequisite software: Node.js v20 (minimum supported version)
```

**After:**

```markdown
> Prerequisite software: Node.js `^20.19.0 || >=22.12.0` (per `package.json`)
```

## 9. `docs/book/v1/installation/getting-started.md`, `composer.md`, `development-mode.md` — installation flow no longer matches README's primary path

These three pages walk through `git clone` → `composer install` → `composer development-enable`
as three separate manual steps. The source-of-truth `README.md` now documents a single
command as the primary installation path:

```shell
composer create-project dotkernel/light dk
cd dk
```

`README.md` states this "installs the application with its dependencies, and enables
development mode — all in one step", and explicitly notes: "`composer create-project`
already runs this for you, so you only need it [`development-enable`] after a
`composer development-disable`." None of the three docs pages mention this path exists.

**Before** (`getting-started.md`, opening steps):

````markdown
Once there, run the following command:

```shell
git clone https://github.com/dotkernel/light.git .
```
````

**After:**

````markdown
The recommended way to install Dotkernel Light is a single Composer command, which
creates the directory, installs dependencies, and enables development mode in one step:

```shell
composer create-project dotkernel/light dk
cd dk
```

If you are instead cloning the repository directly — for example to contribute to
Dotkernel Light itself — run:

```shell
git clone https://github.com/dotkernel/light.git .
```

and continue with [Composer Installation](composer.md), which requires the extra
manual `composer development-enable` step that `composer create-project` performs
for you automatically.
````

## 10. `light.md` — outdated PHP version range in the server requirements table

`composer.json` in the source of truth requires `~8.3.0 || ~8.4.0 || ~8.5.0`. PHP 8.2
was dropped in release `1.5.0` and PHP 8.5 was added in `1.4.0` — both already noted
correctly in this repo's own `introduction/server-requirements.md`, but not reflected
in `light.md`.

**Before:**

```markdown
| PHP | 8.2, 8.3 or 8.4, with mod_php or FCGI (FPM). `memory_limit` at least 128M. |
```

**After:**

```markdown
| PHP | 8.3, 8.4 or 8.5, with mod_php or FCGI (FPM). `memory_limit` at least 128M. |
```

## 11. `light.md` — imprecise Node.js version claim

Same issue as item 8: `package.json` requires `^20.19.0 || >=22.12.0`, not any v20 build.

**Before:**

```markdown
`npm run watch` recompiles on change; `npm run build` compiles once.
Node.js v20 is the minimum supported version.
```

**After:**

```markdown
`npm run watch` recompiles on change; `npm run build` compiles once.
Node.js `^20.19.0` or `>=22.12.0` is required.
```

## 12. `light.md` — `chmod -R 777` contradicts the project's own hardened guidance

This repository already hardened the equivalent guidance in
`installation/faq.md` and `installation/running-the-application.md` (see commit
`947439d`, "Scope filesystem permissions and drop sudo from the cache clear"), which
now recommend group-scoped `775` ownership instead of world-writable `777`. `light.md`
still tells readers to run the wide-open command.

**Before:**

````markdown
### 5 . Fix the writable folders

The two directories the application writes to.
Most first-run errors are this and nothing else.

```shell
chmod -R 777 ./data ./log
```
````

**After:**

````markdown
### 5 . Fix the writable folders

The two directories the application writes to.
Most first-run errors are this and nothing else. Give the web server group write
access instead of opening the folders to everyone:

```shell
sudo chown -R "$USER":www-data data log
sudo chmod -R 775 data log
```
````

## 13. `light.md` — config-cache command bypasses the documented Composer alias and drops the sudo warning

Every other page (`README.md`, `installation/running-the-application.md`) clears the
config cache with `composer clear-config-cache` and explicitly warns against running
it with `sudo`, because that leaves `data/cache/config-cache.php` owned by root.
`light.md` invokes the underlying script directly and has no such warning.

**Before:**

````markdown
### 6 . Open it in a browser

The Dotkernel Light welcome page is waiting.
Errors about missing services usually mean a stale config cache.

```shell
php ./bin/clear-config-cache.php
```
````

**After:**

````markdown
### 6 . Open it in a browser

The Dotkernel Light welcome page is waiting.
Errors about missing services usually mean a stale config cache.

```shell
composer clear-config-cache
```

Do not run this with `sudo` — that leaves the regenerated `data/cache/config-cache.php`
owned by root, which the application can no longer rewrite.
````

## 14. `light.md` — installation walkthrough uses the manual clone flow, not README's primary one-step path

Same underlying inconsistency as item 9. `light.md`'s "Running in minutes, honestly"
section leads with `git clone` + `composer install` + `composer development-enable`,
while the source-of-truth `README.md` leads with `composer create-project`.

**Before:**

````markdown
### 1 . Clone into an empty folder

Git refuses a directory that is not empty, and you need write permissions on it.

```shell
git clone https://github.com/dotkernel/light.git .
```

### 2 . Install dependencies

Run it from the CLI so the prompts stay interactive.
Decline the config provider injection - Light already includes its own.

```shell
composer install
```

### 3 . Enable development mode

Local work only.
`composer development-status` reports where you stand.

```shell
composer development-enable
```
````

**After:**

````markdown
### 1 . Create the project

One command creates the directory, installs dependencies, and enables development
mode for you.

```shell
composer create-project dotkernel/light dk
cd dk
```
````

(Steps 4–6 renumber accordingly; the dropped step's content — declining the config
provider injection — can move into a note under the new step 1, since
`composer create-project` still surfaces that same interactive prompt.)

## Task 2: Add Summary and FAQ sections to every `docs/book/v1` page

This is a structural authoring task, separate from the content-inconsistency items
above — it is not a comparison against `dotkernel/light`, and no files have been
changed for it either.

### Requirements

- **Summary**: insert a `## Summary` section immediately after the page's `#` title,
  containing a short overview of the page's content.
- **Details**: the page's existing content, which used to sit directly under the `#`
  title, moves under a `## Details` heading placed right after `## Summary` —
  unless that existing content already opens with its own heading, in which case
  leave that heading as-is and do not add a `## Details` wrapper around it.
- **FAQ**: append a `## FAQ` section at the end of the page, with 2–4 questions
  relevant to that page's content. Formatting for each entry:
    - The question is a bold heading: `**Q: <question>**`
    - The answer follows on its own line: `A: <answer>`

### Worked example — `introduction/server-requirements.md`

This page's existing body opens with a line of prose before its first heading
(`## Webserver`), so that leading prose moves under `## Details`.

**Before (excerpt):**

```markdown
# Server Requirements

For production, we highly recommend a *nix based system.

## Webserver
```

**After (excerpt):**

```markdown
# Server Requirements

## Summary

The web server, PHP version, and PHP modules and extensions Dotkernel Light needs
in production.

## Details

For production, we highly recommend a *nix based system.

## Webserver
```

```markdown
## FAQ

**Q: Which PHP versions does Dotkernel Light support?**
A: PHP 8.3, 8.4 or 8.5, as declared by `composer.json`.

**Q: Is Nginx supported out of the box?**
A: No — the repository ships an Apache `.htaccess` file, which must be converted
into Nginx configuration instructions manually.
```

### Pages in scope

All 17 pages under `docs/book/v1`:

- `docs/book/v1/introduction.md`
- `docs/book/v1/introduction/file-structure.md`
- `docs/book/v1/introduction/packages.md`
- `docs/book/v1/introduction/request-lifecycle.md`
- `docs/book/v1/introduction/server-requirements.md`
- `docs/book/v1/installation/getting-started.md`
- `docs/book/v1/installation/composer.md`
- `docs/book/v1/installation/development-mode.md`
- `docs/book/v1/installation/running-the-application.md`
- `docs/book/v1/installation/faq.md`
- `docs/book/v1/how-tos/create-pages.md`
- `docs/book/v1/how-tos/routing.md`
- `docs/book/v1/how-tos/edit-top-menu.md`
- `docs/book/v1/how-tos/edit-footer.md`
- `docs/book/v1/how-tos/manage-assets.md`
- `docs/book/v1/how-tos/bundle-static-modules.md`
- `docs/book/v1/how-tos/twitter-opengraph-cards.md`

> **Note:** `installation/faq.md` is already an FAQ-style page (its H1 is "Frequently
> Asked Questions" and its existing subheadings are themselves questions). Adding a
> further `## FAQ` section at its end would duplicate that structure, so whoever
> implements this task should treat that page's existing question headings as
> already satisfying the FAQ requirement, and only add `## Summary` / `## Details`
> to it.
