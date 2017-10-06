Nosto for Magento natively supports variations. 

![2.3.8](https://img.shields.io/badge/nosto-2.3.8-red.svg)

Nosto supports multiple currencies by dynamically converting the catalog prices using your store's exchange rates.

If your store view allows retailers to purchase in multiple currencies, the extension will automatically begin using the exchange rates.

Nosto extension will automatically detect if your Magento 2 setup uses multiple currencies. Exchange rates will be automatically synchronized to Nosto over API and the variation tagging will automatically use the visitor's active currency. There's no need to change any settings in Magento 2 or in Nosto extension to enable multi-currency in Nosto recommendations.

## Enabling / Disabling Multi-Currency

There are no toggles for multi-currency. If your store has multi-currency, the exchanges rates are automatically used for dynamic currency conversion.

## Updating Exchange Rates

While the extension has fallback mechanisms to update the exchange rates, you must have cron configured. The extension has a built-in cron handler that updates the exchange rates every hour. This interval is fixed and cannot be altered.