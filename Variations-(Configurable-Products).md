Nosto for Magento supports natively variations. 

![2.3.6](https://img.shields.io/badge/nosto-2.3.6-green.svg)


#### What are variations?

For example, you might sell a t-shirt with two options, such as size and color. The size option might have three option values: small, medium, or large. The color option might have two option values: blue or green. A variant from these options could be a small, blue t-shirt.


Once variations are enabled, you will be able to preview by navigating any product page and previewing it by appending `nostodebug=true` to the URLs query string.

![Preview Variations](https://user-images.githubusercontent.com/327432/31045753-0d4f01e8-a5f3-11e7-9b42-300631932c5a.png)



## Enabling / Disabling Variations

Variations (since `2.3.6`) are enabled by default. You can toggle the variations by navigating to the advanced settings and toggling **Enable Variations** under the **Feature Flags** section.

![Variation Settings](https://user-images.githubusercontent.com/327432/31045696-eb2ca8be-a5f1-11e7-94d2-628e75537bdf.png)



## Performance

Enabling variations will impact performance as more queries are executed against the database to load all variation data.

It is recommended that you use a production grade full-page caching mechanism (FPC.) and use the customer indexer.

→ Learn more about the [Indexer](https://github.com/Nosto/nosto-magento/wiki/Bulk-Product-Updates)





