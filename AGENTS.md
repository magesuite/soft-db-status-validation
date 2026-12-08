# MageSuite_SoftDbStatusValidation

## Overview

- Module: `MageSuite_SoftDbStatusValidation`
- Namespace: `MageSuite\SoftDbStatusValidation`
- Package: `creativestyle/magesuite-soft-db-status-validation`
- GitLab repo: `magesuite/soft-db-status-validation`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Store`: declares the core `install` plugin on `Magento\Framework\App\FrontController` that this module replaces
- Admin config: none; `soft_db_status_validation/enabled` is set only via `config.xml`, `config:set` or `env.php`
- Config reader: `Helper/Configuration.php`

## Summary

Keeps the storefront and admin running in production mode when module schema/data versions in `setup_module` do not match the code (e.g. right after a deployment before `setup:upgrade`): the "Please upgrade your database" / "Please update your modules" exception of Magento's DB status check is logged as critical instead of breaking every request. It also makes `bin/magento setup:db:status` list exactly which declarative-schema elements (columns, indexes, constraints, tables) differ between `db_schema.xml` and the database.

## Features

### 1. Soft DB version check on dispatch

- Entry: `Plugin/Magento/Framework/App/FrontController/SoftDbStatusValidator.php`, `before` `dispatch` on `Magento\Framework\App\FrontController`, global `etc/di.xml`, plugin name `install`, sortOrder 40
- Config: `soft_db_status_validation/enabled` (default `1`, default scope only)
- Logic:
  - extends `Magento\Framework\Module\Plugin\DbStatusValidator` and calls its `beforeDispatch()`; a `LocalizedException` is logged via `Psr\Log\LoggerInterface::critical()` only when enabled and in production mode, otherwise rethrown
- Gotchas:
  - the plugin name `install` is intentional: it overrides the core plugin of the same name from `Magento_Store` instead of adding a second check; renaming it brings the hard core check back
  - the `cache` argument must stay `Magento\Framework\App\Cache\Type\Config` (as in core), because the parent stores `db_is_up_to_date` there
  - while versions differ, nothing is cached, so the check runs and logs a critical entry on every request until `setup:upgrade` runs
  - developer and default mode keep the hard failure

### 2. Detailed `setup:db:status` message (RK-2299)

- Why: the core message only says "Declarative Schema is not up to date", so finding the difference needed manual debugging
- Entry: `Plugin/Magento/Framework/Setup/Declaration/Schema/UpToDateDeclarativeSchema/AddDetailedNotUpToDateMessage.php`, `after` `getNotUpToDateMessage()`, global `etc/di.xml`, sortOrder 10
- Logic:
  - rebuilds the diff between `db_schema.xml` and the DB (`SchemaConfigInterface` + `SchemaDiff`) and replaces the core message with one line per difference from `Service/DiffExplainer.php`
  - non-`drop_*` operations are reported as missing in the DB, `drop_*` operations as present in the DB but not declared
- Gotchas:
  - in `DiffExplainer::explainElement()` the variable `$isDrop` is true for operations that are not `drop_*`; the messages are right, the name is inverted
  - the core message is discarded, including its "Run 'setup:upgrade'" hint
  - `DiffExplainer` uses `array_first()` (PHP 8.5); on PHP < 8.5 it works only because the project installs `symfony/polyfill-php85`, which `composer.json` does not require
  - the feature was merged, reverted and re-applied the same day (RK-2299); the code on the branch is the re-applied version

## Known inaccuracies

- `composer.json` declares neither a PHP constraint nor `symfony/polyfill-php85`, although `array_first()` is used

## Tests

- `Test/Unit/Module/Plugin/SoftDbStatusValidatorTest.php`: version error is logged instead of thrown in production mode
- `Test/Unit/Service/DiffExplainerTest.php`: messages for column, index and constraint differences
- Run through phing unit tests (see `mgs-cli`)
- Not covered: non-production mode rethrow, the `setup:db:status` plugin itself
