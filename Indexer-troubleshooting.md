![4.0.0](https://img.shields.io/badge/nosto-4.0.0-green.svg)

If you are having issues with indexing you want to first enable Magento's debug logging https://devdocs.magento.com/guides/v2.3/config-guide/cli/logging.html. This will enable more verbose logging for the indexing. You will find indexing related logs from debug log (`debug.log` by default). All log entries are prefixed with "nosto".

## Indexer is not keeping up with product updates
If you are frequently updating massive amount of products (for example via API or import) there's a chance that the indexer cannot process the previous update before the next update batch is executed. In these cases we recommend [parallelising the indexer](https://github.com/Nosto/nosto-magento2/wiki/Indexer-performance-enhancement#indexer-parallelisation).        

## Warning about `innodb_buffer_pool_size`
You will most likely see this warning in your Magento logs if you've installed MySQL using the defaults. To get rid of this warning we recommend increasing `innodb_buffer_pool_size` on you MySQL server configuration. You can find more info about indexer optimization from [the official Magento documentation](https://devdocs.magento.com/guides/v2.3/extension-dev-guide/indexer-batch.html). 


