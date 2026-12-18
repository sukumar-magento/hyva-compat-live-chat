# Mage2Expert Live Chat – Hyvä Compatibility

Makes [Mage2Expert Live Chat](https://magentoexpert.co.in/extensions/livechat.html) work on stores that use
the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, channels and admin settings. This module only
replaces its Luma (RequireJS / LESS) storefront code with a Hyvä version built on Alpine.js and plain CSS
compiled into your Hyvä theme, so no RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Live Chat](https://magentoexpert.co.in/extensions/livechat.html) (`mage2expert/module-livechat`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-live-chat
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Live Chat**:

- Title, welcome message, position (bottom/middle, left/right), colour and custom launcher icon
- All channels with their sort order: phone, email, SMS, WhatsApp (with default message), Facebook,
  Instagram, Twitter/X, Microsoft Teams and Google Maps
- Keyboard support: focus moves into the panel when it opens; Escape or the close button closes it and
  returns focus to the launcher
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the widget template is replaced by an Alpine.js version with the same markup and settings.
Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
