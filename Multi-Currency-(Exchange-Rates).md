Nosto for Magento natively supports variations. 

![2.3.8](https://img.shields.io/badge/nosto-2.3.8-red.svg)

Nosto supports multiple currencies by dynamically converting the catalog prices using your store's exchange rates.

If your store view allows retailers to purchase in multiple currencies, the extension will automatically begin using the exchange rates.

![Multiple Currencies](https://user-images.githubusercontent.com/327432/31316109-2ab18b2e-ac2f-11e7-9230-576dbec556c5.png)

If your store has multiple store views and each store view has a different currency, the multi-currency is not required and you simply need a separate account for each store view.

Exchange rates are be automatically synchronized with Nosto and the recommendations use these rates to dynamically convert the catalog prices from the store's base currency to the customer's active currency.

The customer's active currency is denoted by some embedded semantic markup on all pages. The semantic markup resembles the following snippet:

```
<div class="nosto_variation" style="display: none;">EUR</div>
```

## Enabling / Disabling Multi-Currency

There are no toggles for multi-currency. If your store has multi-currency, the exchanges rates are automatically used for dynamic currency conversion.

## Updating Exchange Rates

While the extension has fallback mechanisms to update the exchange rates, you must have cron configured. The extension has a built-in cron handler that updates the exchange rates every hour. This interval is fixed and cannot be altered.