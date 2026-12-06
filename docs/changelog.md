# MB Contact Form – Changelog

[English README](../README.md)

## Version 1.2.5 — development branch

- Extend PHP requirements to 8.1–8.6 while retaining older PHP support.
- Check original Magento 2.4.9 classes after the July–October 2026 CE patches and VULN-39341 hotfix.
- Add repeatable isolated test tooling and a PHP 8.1–8.6 GitHub Actions matrix.
- [Results, PHP 8.6 status and remaining integration checks](magento-php-compatibility.md).

No 1.2.5 tag has been published yet. Stable-release installation examples refer to v1.2.4.

## Changes on main after the v1.2.4 tag

- Reject malformed non-string CAPTCHA tokens before processing or HTTP requests.
- Add CAPTCHA regression cases, PHPUnit 12 configuration and attributes, with a separate PHPUnit 9.6 configuration.
- Apply consistent PHP formatting and improve PHP/PHTML readability.
- [Local validation details and limitations](php-compatibility-fixes.md).

These changes are on `main` and are not included in the previously published `v1.2.4` tag. Those earlier changes did not alter PHP requirements.

## Version 1.2.4 — Store Information

- **Enable Store Information**, disabled by default, reads the existing Magento Store Information settings.
- Desktop layout allocates 65% of available width to the form and 35% to store details; mobile places details below the form.
- Empty values are omitted; disabling the option preserves the original form layout.
- Fixed CMS widget store resolution through Magento Store Manager.
- Local validation: **59 PHPUnit tests / 116 assertions**, 33 contract checks and PHP lint passed. Supplied screenshots confirm the form with store details and the new Admin option on Stagento; email delivery after the final fix remains unconfirmed.
- [Configuration and validation details](store-information.md).

## New in version 1.2.3

- Store View-scoped Email Subject and Email Introduction in General Settings.
- The built-in email template uses the new subject and introduction; see the instructions above for copied templates.
- GPL-3.0-or-later licensing, updated badges, and installation/update instructions.
- PHP/XML checks passed; the user confirmed successful staging tests of email delivery and all settings, including Email Subject and Email Introduction.

## New in version 1.2.2

Restored the `action primary` class on Submit and Subscribe buttons, reverting the temporary `pagebuilder-button-primary` change. The obsolete 1.0.0 ZIP is no longer included in the package. The Composer version matches tag `v1.2.2`.

Staging confirmation and screenshots refer to version 1.2.1; version 1.2.2 has not been separately tested in a Magento runtime environment. CAPTCHA settings remain scoped by Store View.

## New in version 1.2.1

The Remove checkbox is replaced by a **Remove / Restore** button. Clicking toggles the field state; **Save Config** saves the change. Email and Message remain protected.

## New in version 1.2.0

- First Name and Last Name are replaced by **Name** (`name`), required by default, allowing Latin/Cyrillic letters and spaces. It can be removed or made optional.
- Legacy name rows are replaced when configuration is read, retaining the earlier sort position. The new Name is enabled and required even if a legacy field was removed. Other settings are preserved. Saving the table persists the new format only in the selected scope.
- Email order: **Name → Email Address → Company Name → Phone Number → Message → Additional information**. Reply-To uses Name.
- For copied email templates, replace firstname/lastname variables with `name`, `label_name`, and the `show_name` condition, or select the built-in template.
- Version 1.2.0 has local verification; email delivery and Admin rendering still require staging verification.

## Historical notes for version 1.1.0

- **Field Labels → Fields** is a table with Code, Label, Type, Required, Validation, Options (comma-separated), Sort Order, and Action.
- Standard codes are fixed: `message`, `firstname`, `lastname`, `email`, `company`, `telephone`.
- **Email and Message** remain enabled and required. Required is locked to Yes; type and validation are protected. Their labels and Sort Order can be changed.
- **Action → Remove** excludes an optional field from the form and email. Clearing the checkbox restores it without losing its settings.
- Sort Order changes the standard field order on the form. Additional Fields remain a separate table and follow in their own Sort Order.
- Email always uses this order: First Name, Last Name, Email Address, Company Name, Phone Number, Message, Additional information. Removed fields are omitted.
- **Submit Button Label** remains separately configurable per Store View; CTA styling is retained.
- Admin translations follow the administrator's interface locale: English source text and Serbian Latin (`sr_Latn_RS`). Manually entered standard field labels are stored per Store View.
- Until the new table is saved, existing 1.0.4 labels are used automatically with the original default order and required flags. Existing scope values are not overwritten.

**Verification:** version 1.1.0 has local contract tests and PHP/PHTML/XML checks. The staging table and screenshots above confirm Magento runtime verification of version 1.2.1.

**Email templates:** the built-in template respects removed fields. If an older copied template is selected under Marketing → Email Templates, update it with the new `show_firstname`, `show_lastname`, `show_company`, and `show_telephone` conditions, or select the built-in template.

Magento 2 contact form compatible with Luma and Hyvä themes. The module provides a cache-friendly CMS widget, Store View configuration, customizable fields, Magento Email Templates, and a choice between Google reCAPTCHA v2 and Cloudflare Turnstile protection.

- **1.1.0:** Standard field table, protected Email/Message, dynamic validation, fixed email order, and expanded Admin translations.

- **1.0.4:** Adds 24 px of spacing above and below the form and confirmation content, plus CTA styling for the Subscribe button.
- **1.0.3:** Sets the form title to 20 px and bold (700).
- **1.0.2:** Widens the Additional Fields table and adds CTA styling to the Submit button.
- **1.0.1:** Fixes the Admin tab identifier for Magento XML validation.
