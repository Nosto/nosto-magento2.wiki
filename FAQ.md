## How do I enable multi-currency?
Nosto extension will automatically detect if your Magento 2 setup uses multiple currencies. Exchange rates will be automatically synchronized to Nosto over API and the variation tagging will automatically use the visitor's active currency. There's no need to change any settings in Magento 2 or in Nosto extension to enable multi-currency in Nosto recommendations.
## How to improve order confirmation performance?
Please follow the following steps:
1. Update to latest nosto version: https://github.com/Nosto/nosto-magento2/releases
2. Setup cron job for magento.  http://devdocs.magento.com/guides/v2.1/config-guide/cli/config-cli-subcommands-cron.html
3. Change nosto indexer mode to Update by schedule. All indexers and their mode (including Nosto indexer) can be found from store admin “System” > “Index management”.  https://user-images.githubusercontent.com/15191701/29363535-0f27b212-8299-11e7-9f31-ff9b5dd9a922.png

That improves the order confirmation performance and backend operation performance.  But please make sure the magento cron job is running properly, otherwise nosto product information will not be updated to nosto in time.


## How do I remove the `___store` parameter from the URLs?

In order to remove the `___store` parameter, you will need to enable clean-urls in the advanced configuration. Please see the [URL Options](https://github.com/Nosto/nosto-magento2/wiki/Configuring#url-options) section in our configuration guide.

## Why is incomplete / cancelled order attributed to Nosto

Nosto's Magento extension send information about an order to Nosto via tagging and via API. Order is sent over the API to Nosto whenever an order (`Magento\Sales\Model\Order`) is saved in Magento 2. The definition of the observer can be [from here](https://github.com/Nosto/nosto-magento2/blob/master/etc/events.xml#L40-L42). This means that order data gets sent to Nosto when the order is created or updated regardless of the status of the order. Nosto has pre-defined set of order statuses that are automatically ignored (cancelled, rejected, etc.). If the initial order status or order updates sent within 30 minutes of the purchase don't have status that is considered ignored the orders will be treated as valid in Nosto.

If a merchant provides a possibility for offline payments (cash on delivery, invoice, cheque, etc.) or 3rd party payment gateways that do not redirect back to the store Nosto has no way of knowing if the payment has been fulfilled or not. These orders are also considered as valid unless they are cancelled within that 30 minutes window.

More info about the attribution can be found from [here (Nosto's payment terms)](http://www.nosto.com/payment-terms/)