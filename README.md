# MB Contact Form

![MB Contact Form - Customize the contact form in Magento 2 Admin](docs/images/contact-form-banner-en.png)

[![Latest release](https://img.shields.io/badge/release-1.2.4-0A66C2.svg)](https://github.com/marvikonvic/MB_ContactForm/releases/tag/v1.2.4)
[![Magento](https://img.shields.io/badge/Magento-2.4.9%20tested-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/MB_ContactForm)
[![PHP](https://img.shields.io/badge/PHP-8.1--8.6-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6F42C1.svg)](LICENSE.md)

[Srpski](README.sr.md) · **English**

MB Contact Form lets you customize the contact form through Magento Admin without changing code.

## Table of contents

- [1. Overview](#mb-contact-form)
- [2. What's new](#2-whats-new)
- [3. Key features, tech stack, prerequisites and compatibility](#3-key-features-tech-stack-prerequisites-and-compatibility)
  - [3.1 Why is the module useful for store administrators?](#31-why-is-the-module-useful-for-store-administrators)
  - [Key features](#key-features)
  - [Tech stack](#tech-stack)
  - [Prerequisites](#prerequisites)
  - [Compatibility](#compatibility)
- [4. Installation](#4-installation)
  - [Composer installation](#composer-installation)
  - [Manual installation](#manual-installation)
  - [Enable the module](#enable-the-module)
  - [Test the development branch](#test-the-development-branch)
- [5. Updating](#5-updating)
  - [Composer installation](#composer-installation-1)
  - [Manual app/code installation](#manual-appcode-installation)
- [6. Removing](#6-removing)
- [7. Usage](#7-usage)
  - [First-time setup](#first-time-setup)
  - [CMS Widget usage](#cms-widget-usage)
  - [Validation](#validation)
  - [Cache and security](#cache-and-security)
- [8. Configuration](#8-configuration)
  - [Email subject and introduction](#email-subject-and-introduction)
- [9. Demo and screenshots](#9-demo-and-screenshots)
  - [Demo](#demo)
  - [Screenshots](#screenshots)
- [10. Download](#10-download)
- [11. Documentation](#11-documentation)
- [12. License](#12-license)

## 2. What's new

[GitHub release v1.2.4](https://github.com/marvikonvic/MB_ContactForm/releases/tag/v1.2.4) adds optional native Magento Store Information beside the form. The current `main` branch declares package version **1.2.5** and includes expanded PHP constraints and isolated compatibility checks. See the [version history](docs/changelog.md) for their scope.

## 3. Key features, tech stack, prerequisites and compatibility

### 3.1 Why is the module useful for store administrators?

Store administrators can manage contact fields, email routing and spam protection in Magento Admin.

### Key features

- Optional native Magento Store Information panel beside the form; [configuration and validation notes](docs/store-information.md).
- Full Page Cache compatible CMS widget.
- Responsive, Hyvä-compatible storefront without RequireJS, jQuery, or Knockout.
- Configuration at Default, Website, and Store View scope.
- Form visibility by customer group, including `NOT LOGGED IN`.
- Additional fields, required inputs, and validation rules.
- Customizable standard field labels and support for `text`, `textarea`, and `select` fields.
- Configurable `Sender Email`, `Sender Name`, and `Recipient Email`.
- Magento `Email Template` selection for notification emails.
- Google reCAPTCHA v2 Checkbox and Cloudflare Turnstile with server-side token verification.
- Custom success message, success URL, and newsletter URL.
- English source text and Serbian Latin translations through `sr_Latn_RS.csv`.
- Admin configuration restricted to Full Access administrators.
- Newsletter subscription option after sending a message.
- Installation and updates through GitHub and Composer.

### Tech stack

Magento CMS widgets, Magento transactional email templates, PHP and storefront JavaScript.

### Prerequisites

A Magento installation, a PHP version supported by that Magento release and Composer or the module archive. See the [Composer requirements](composer.json) for the package constraints.

### Compatibility

- **PHP:** 8.1.x–8.6.x in the module manifests. Magento 2.4.9 targets PHP 8.5; PHP 8.6 is an isolated module compatibility check, not an officially supported Magento 2.4.9 combination. [Compatibility matrix and security patches](docs/magento-php-compatibility.md).
- **Magento:** isolated checks use original Magento 2.4.4–2.4.9 classes, including patched 2.4.9. The verified staging environments are documented below. [Scope and limitations](docs/magento-php-compatibility.md).
- **Themes:** Hyvä, Luma, and Breeze Evolution support. Hyvä staging verification is documented below; contact form submission and successful email delivery have also been confirmed on Breeze Evolution.

#### Magento / PHP matrix for `main`

The PHP column lists combinations from [Adobe system requirements](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements) that the current module also permits. The checks column identifies the exact tested versions; it does not establish coverage of every patch in a Magento release line.

| Magento release line | PHP versions for `main` | Verified module checks |
| --- | --- | --- |
| 2.4.4 | 8.1.x | Original 2.4.4 classes + PHP 8.1.34: 67 tests / 198 assertions |
| 2.4.5 | 8.1.x | Original 2.4.5 classes + PHP 8.1.34: 67 tests / 198 assertions |
| 2.4.6 | 8.1.x, 8.2.x | Original 2.4.6 classes + PHP 8.1.34 and 8.2.33: 67 tests / 198 assertions each |
| 2.4.7 | 8.2.x, 8.3.x | Staging: 2.4.7-p3 + PHP 8.3.33; isolated: 2.4.7-p8 + PHP 8.2.33 |
| 2.4.8, including 2.4.8-p5 | 8.3.x, 8.4.x | Original 2.4.8-p5 classes + PHP 8.4.27: 67 tests / 333 assertions |
| 2.4.9 | 8.5.x | Staging: 2.4.9 + PHP 8.5.4 |

**Magento 2.4.8-p5 + PHP 8.3.36:** this combination meets Magento and module PHP requirements. The exact combination has not been tested separately in a complete store; verify installation/DI, form submission, CAPTCHA and email delivery on staging before production. The website's PHP-FPM version must match the selected combination; CLI output alone does not establish that.

Isolated tests use original Magento classes without a full installation, database or real SMTP/CAPTCHA delivery. The production PHP code in those checks matches `main`.

#### Tested staging environment

| Component | Magento 2.4.9 staging | Magento 2.4.7-p3 staging |
| --- | --- | --- |
| Magento | 2.4.9 | 2.4.7-p3 |
| PHP | 8.5.4 | 8.3.33 |
| MB Contact Form | 1.2.4 | 1.2.4 |
| Hyvä Theme Module | 1.5.5 | 1.5.5 |
| Breeze Evolution | Exact version not confirmed; Composer constraint: `^3.1` | Exact version not confirmed; Composer constraint: `^3.1` |

#### Test reports

- [Functional and basic security test results](docs/functional-security-test-results.md#english).
- [Additional QA checks — September 10, 2026](docs/qa-checks-2026-09-10.md#english).

The reports retain the original versions, dates, and limitations of each check.

## 4. Installation

Choose one installation method. Run Composer and Magento commands from the Magento project root.

### Composer installation

The published v1.2.4 package allows PHP 8.1–8.4. For PHP 8.5 or 8.6, review the branch requirements and compatibility checks above.

```bash
composer config repositories.mb-contact-form vcs https://github.com/marvikonvic/MB_ContactForm.git
composer require mb/module-contact-form:1.2.4 --prefer-dist
```

### Manual installation

Download the [source archive](https://github.com/marvikonvic/MB_ContactForm/archive/refs/tags/v1.2.4.zip) and copy the archive's `app/code/MB/ContactForm/` directory to `app/code/MB/ContactForm/` in the Magento project. Magento must find the module's `registration.php` directly inside that directory.

### Enable the module

```bash
bin/magento module:enable MB_ContactForm
bin/magento setup:upgrade
bin/magento cache:clean
```

In production, run `bin/magento setup:di:compile` and deploy static content for the active themes and locales as part of your normal deployment.

### Test the development branch

For isolated staging verification, configure the same Composer VCS repository and require `mb/module-contact-form:dev-feature/magento249-php85-86`. Follow the Magento activation and deployment steps above.

## 5. Updating

Back up the database, code, and configuration and test the new version on staging first. Run commands from the Magento root as the Magento filesystem owner.

### Composer installation

To upgrade an earlier version (including 1.0.x) to the published 1.2.4 tag:

```bash
bin/magento maintenance:enable
composer config repositories.mb-contact-form vcs https://github.com/marvikonvic/MB_ContactForm.git
composer require mb/module-contact-form:1.2.4 --prefer-dist --with-dependencies
bin/magento setup:upgrade
bin/magento setup:di:compile
```

In Production mode, next run `bin/magento setup:static-content:deploy -f en_US sr_Latn_RS`, adjusted for active locales. After successful completion:

```bash
bin/magento cache:clean
bin/magento maintenance:disable
```

If any step fails, stop and resolve the error or restore the backup before disabling maintenance mode. For future releases, replace `1.2.4` with the desired published tag. A Composer requirement pinned to an exact version will not advance to a new release with a plain `composer update`.

### Manual app/code installation

Download the [v1.2.4 tag ZIP](https://github.com/marvikonvic/MB_ContactForm/archive/refs/tags/v1.2.4.zip). Back up the existing `app/code/MB/ContactForm` outside the Magento tree and review local changes. In maintenance mode, replace the whole directory with `app/code/MB/ContactForm` from the archive, preserving correct filesystem ownership. Run the same Magento upgrade, compile, static-content (Production), and cache commands above. Do not combine manual and Composer installations.

When upgrading from 1.0.x, review field labels/order and custom email templates: since 1.2.0, `name` replaces `firstname`/`lastname`. Check CAPTCHA keys for the correct Store View, submit a test message, and confirm email receipt. See the version history for details.

## 6. Removing

Remove the widget from any CMS pages or blocks that use it. Run `bin/magento module:disable MB_ContactForm` from the project root. Then run `composer remove mb/module-contact-form` for a Composer installation or move the manually installed module directory out of `app/code`. Run `bin/magento setup:upgrade` and `bin/magento cache:clean` afterward, along with your normal production build steps if applicable.

## 7. Usage

### First-time setup

Enable the contact form for the intended Store View, set a recipient address and send a test message after adding the widget.

### CMS Widget usage

Add the widget through Page Builder / Insert Widget or directly to a CMS page or block:

```text
{{widget type="MB\ContactForm\Block\Widget\Form"}}
```

### Validation

The rules below are defaults; optional standard fields can use different rules selected in the table.

- Message: Latin and Cyrillic letters, ASCII digits, spaces, line breaks, and punctuation.
- First and last name: Latin and Cyrillic letters and spaces.
- Email: strict browser and server-side email validation.
- Company: Latin and Cyrillic letters, ASCII digits, and spaces.
- Phone: ASCII digits only.
- Chinese, Thai, Hebrew, Arabic, Greek, and other unsupported scripts are rejected in fields restricted to supported letters.

The same rules are applied in the browser and again on the server.

### Cache and security

- The widget remains cacheable and respects Magento's customer-group HTTP context.
- The success page intentionally uses `cacheable="false"` because it reads the submitted email from the session once.
- The POST endpoint checks the form key, module status, customer group, all fields, and CAPTCHA token.
- User data is escaped in PHTML and email templates.
- CSP rules allow CAPTCHA hosts; the newsletter `form-action` origin is added dynamically only on the success page.
- The success page uses `NOINDEX,FOLLOW`.

## 8. Configuration

Configuration is available under:

```text
Stores > Configuration > MB Contact Form > Contact Form
```

Available settings include:

1. Module status and allowed customer groups.
2. Form title and field labels.
3. Sender, recipient, and Magento Email Template.
4. Additional fields and their validation.
5. Google reCAPTCHA or Cloudflare Turnstile keys.

   **Note:** select the correct **Store View** in the scope selector before entering keys. Verify the CAPTCHA provider and both keys for the storefront displaying the form, including inherited values. Save the configuration, clean the cache, and test form submission.

6. Success message, success URL, and newsletter settings.

### Email subject and introduction

Set **Email Subject** and **Email Introduction** in **General Settings** for the correct Store View. The subject supports `%store_name`; an empty subject uses the default. The introduction is plain text with line breaks; an empty value hides it. The built-in email template uses both settings automatically.

For an existing copied template under **Marketing > Communications > Email Templates**, set Template Subject to `{{var email_subject|raw}}` and replace the existing introduction paragraph with:

```html
{{depend email_intro}}
<p>{{var email_intro|escape|nl2br}}</p>
{{/depend}}
```

Available since version `1.2.3`.

## 9. Demo and screenshots

### Demo

[Open the Stagento demo Admin](https://demo.stagento.com/admin_hooi9oz/)

[Try the contact form](https://stagento.com/kontakt)

### Screenshots

#### Store Information — version 1.2.4

Stagento rendering after the CMS widget fix: contact form on the left and store details on the right.

![Contact form with Store Information panel](docs/screenshots/store-information-form.png)

The new **Enable Store Information = Yes** option in Admin settings.

![Enable Store Information in General Settings](docs/screenshots/store-information-settings.png)

Screenshots from the staging environment.

#### Contact form on Hyvä

![Contact form on Hyvä](docs/screenshots/contact-form.png)

#### Mobile view — title and form fields

<img src="docs/screenshots/contact-form-mobile-top.png" alt="Mobile contact form — title and fields" width="390">

#### Mobile view — additional fields, Turnstile, and Submit

<img src="docs/screenshots/contact-form-mobile-submit.png" alt="Mobile additional fields, Turnstile protection, and Submit button" width="390">

#### Completed form with additional fields and Turnstile protection

![Completed form with additional fields and Turnstile protection](docs/screenshots/contact-form-filled.png)

#### First and last name validation

![First and last name validation](docs/screenshots/name-validation.png)

#### Email address validation

![Email address validation](docs/screenshots/email-validation.png)

#### Submission confirmation and newsletter subscription

![Submission confirmation and newsletter subscription](docs/screenshots/success-newsletter.png)

#### Email notification with the message and additional fields

![Email notification with the message and additional fields](docs/screenshots/email-notification.png)

#### Admin settings, additional fields, and CAPTCHA

![Admin settings, additional fields, and CAPTCHA](docs/screenshots/admin-settings.png)

#### Spam protection

![Spam protection](docs/screenshots/spam-protection.png)

#### CMS widget code

![CMS widget code](docs/screenshots/widget-code.png)

#### Field Labels

![Field Labels](docs/screenshots/field-labels.png)

#### Email headers and Mailpit HTML compatibility check

The screenshot shows the `From`, `To`, and `Reply-To` headers delivered to email clients, together with the Mailpit `HTML Check` compatibility result for the built-in email template.

![Email headers and Mailpit HTML compatibility check](docs/screenshots/mobile-form.png)

## 10. Download

[Download the v1.2.4 source ZIP](https://github.com/marvikonvic/MB_ContactForm/archive/refs/tags/v1.2.4.zip) from the published release tag.

## 11. Documentation

Full technical documentation and the staging checklist are available in the [module README](app/code/MB/ContactForm/README.md).

- [Changelog](docs/changelog.md)
- [Store Information setup and validation](docs/store-information.md)
- [Magento and PHP compatibility report](docs/magento-php-compatibility.md#english)
- [Functional and basic security test report](docs/functional-security-test-results.md#english)
- [Additional QA checks](docs/qa-checks-2026-09-10.md#english)

## 12. License

The module is distributed under the [GNU General Public License, version 3 or any later version](LICENSE.md) (`GPL-3.0-or-later`). Copyright © 2026 MB.

The copyright holder also offers earlier MB Contact Form releases under GPL-3.0-or-later.
