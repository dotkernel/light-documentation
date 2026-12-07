# Upgrading from 1.5 to 1.6

## Summary

The changes made to the Dotkernel Light skeleton between releases 1.5.0 and 1.6.0, split into updates that affect a project created from the skeleton and updates you can safely skip.

## Details

Release 1.6.0 is published from the `1.0` branch of [dotkernel/light](https://github.com/dotkernel/light).
Apply the changes to your own project by comparing it with the skeleton at tag `1.6.0`.

The table lists each change that can affect a project, what you notice, and what to do.

| Change | Symptom | Fix |
| --- | --- | --- |
| PHP 8.6 support added | None | None |
| Node.js 20 support removed, and `package.json` requires Node.js `>=22.12.0` | `npm install` on Node.js 20 shows an `EBADENGINE` warning, and the asset build can fail | Use Node.js 22.12 or later, and copy the `engines` entry into your `package.json` |
| `dotkernel/dot-log`, `laminas/laminas-diactoros` and `laminas/laminas-servicemanager` are direct requirements | None, Composer installed them before | Copy the three lines into your `composer.json` |
| The `dotkernel/dot-errorhandler` range is `^5.1.0 \|\| ^6.0.0`, and `composer update` selects 6 | `InvalidArgumentException` from `LogErrorHandlerFactory`, only with your own error handler code or config | Follow the `dot-errorhandler` v6 upgrade guide, or require `^5.1` |
| Composer clears the configuration cache after install and update | None | Copy the two scripts into your `composer.json` |
| `ServerProvider` masks session and authorization values in the error log | Masked values in new log lines | Add your own cookie names to `sensitiveParameters` |
| `GetPageViewHandler` throws a `RuntimeException` when no route matched | None in the default pipeline | None |

### Important updates

#### Composer requirements

Change the `require` section of your `composer.json`:

```json
"php": "~8.3.0 || ~8.4.0 || ~8.5.0 || ~8.6.0",
"dotkernel/dot-log": "^5.4.0 || ^6.0.0",
"dotkernel/dot-errorhandler": "^5.1.0 || ^6.0.0",
"laminas/laminas-diactoros": "^3.10.0",
"laminas/laminas-servicemanager": "^4.6.0",
```

`dot-errorhandler` 6 no longer installs `dot-log` and `laminas-diactoros`.
Without the two lines, Composer stops with an error about `psr/http-message-implementation`, or the application stops with `Class "Dot\Log\..." not found`.

If you changed the error handler, read the `dot-errorhandler` v6 upgrade guide before you run `composer update`.
To stay on version 5, require `"dotkernel/dot-errorhandler": "^5.1.0"`.

#### Composer scripts

Add the configuration cache to the Composer hooks:

```json
"post-update-cmd": [
    "php bin/composer-post-install-script.php",
    "@clear-config-cache"
],
"post-install-cmd": [
    "@clear-config-cache"
],
```

A configuration cache from before an update can point to classes that no longer exist.
Then the application stops with errors about missing classes or services.

#### Node.js version

Change the `engines` entry of your `package.json`:

```json
"engines": {
    "node": ">=22.12.0"
},
```

Release 1.5.0 accepted Node.js `^20.19.0 || >=22.12.0`.
The asset build workflow now runs on Node.js 22, 24 and 26.
If you build the assets on Node.js 20, change to Node.js 22.12 or later first.

#### Error log masking

`config/autoload/error-handling.global.php` now configures a processor for each extra provider.
The enabled `ServerProvider` masks `PHPSESSID`, `PHP_AUTH_PW`, `HTTP_AUTHORIZATION` and `HTTP_PROXY_AUTHORIZATION`.
Before, the error log contained the full cookie header.

Copy the file from the skeleton.
Then add the lower-case names of your own session or authentication cookies to `sensitiveParameters`.

### Optional updates

#### Tests and tooling

- The tests use real `Route` and `RouteResult` objects, because these classes are `final` in `mezzio/mezzio-router` 4.
- New tests cover the App module and the factories.
- `phpunit.xml` fails on deprecations, notices, warnings and risky tests, and no longer stops at the first error.
- The Qodana workflow runs on PHP 8.6, and the PHPStan job has the id `phpstan`.

## FAQ

### Which PHP versions does 1.6 support?

PHP 8.3, 8.4, 8.5 and 8.6.

### Which Node.js versions does 1.6 support?

Node.js 22.12 or later.
The asset build workflow tests Node.js 22, 24 and 26.

### Must I upgrade to dot-errorhandler 6?

No.
Light 1.6 works with `dot-errorhandler` 5.1 and 6.

### Why do my own tests fail with `ClassIsFinalException`?

`mezzio/mezzio-router` 4 declares `Route` and `RouteResult` as `final`, so PHPUnit cannot make doubles of them.
Create real objects, for example `RouteResult::fromRoute(new Route(...))`.

### Do I need to apply the optional updates?

No.
Skipping them does not change how the application runs.
