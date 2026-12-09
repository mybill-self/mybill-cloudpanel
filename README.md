# CloudPanel for MyBill

CloudPanel server module for MyBill: create, suspend, unsuspend and terminate accounts, change passwords and report usage, automatically.

This is the official CloudPanel server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change passwords
- Report disk and bandwidth usage

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **CloudPanel** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the CloudPanel credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| PHP version (e.g. 8.3) | text | Yes |
| Vhost template (blank = Generic) | text | No |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-cloudpanel/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
