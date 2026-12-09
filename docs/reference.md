# CloudPanel integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: server module
- Slug: `cloudpanel`
- Class: `Modules\Servers\CloudPanel\CloudPanelModule`
- Installed path: `modules/servers/cloudpanel/CloudPanelModule.php`

## Capabilities reported to MyBill

- `create` — create accounts
- `suspend` — suspend accounts
- `unsuspend` — unsuspend accounts
- `terminate` — terminate accounts
- `change_password` — change passwords
- `usage` — report disk and bandwidth usage

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
