## Variations (Configurable Products)

Nosto for Magento supports natively variations.

For example, you might sell a t-shirt with two options, such as size and color. The size option might have three option values: small, medium, or large. The color option might have two option values: blue or green. A variant from these options could be a small, blue t-shirt.



#### Enabling / Disabling Variations

Variations (since `2.3.6`) are enabled by default. You can toggle the variations by navigating to the advanced settings and toggling **Enable Variations** under the **Feature Flags** section.



#### Performance

Enabling variations will impact performance as more queries are executed against the database to load all variation data.

It is recommended that you use a production grade full-page caching mechanism (FPC.) and use the customer indexer.

→ Learn more about the [Indexer](https://github.com/Nosto/nosto-magento/wiki/Bulk-Product-Updates)



Once variations are enabled, you will be able to preview by navigating any product page and previewing it by appending `nostodebug=true` to the URLs query string.



