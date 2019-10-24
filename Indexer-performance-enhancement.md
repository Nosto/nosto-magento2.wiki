![4.0.0](https://img.shields.io/badge/nosto-4.4.0-green.svg)

Nosto module for Magento 2 has introduced two brand new indexers to the existing magento indexers. These indexers are used to drastically improve the performance of synchronising the product catalog with Nosto.

The indexers can be found by navigating to the Index Management view in the Magento settings.



## Product cache table

From  version 4.0.0 Nosto uses a new table used to store and cache product data rather build it on the fly.

The main focus on this table will be the control fields `is_dirty`, `in_sync` and the `product_data` field for the serialized product itself. 



## Indexer flow

The two indexers are named `InvalidateIndexer` and `DataIndexer`. 

The main focus of the first indexer is to listen for product changes from Magento. In case a product is updated, the indexer will sign the product as dirty in the cached product table. 

The second indexer will listen for changes inside the product cache table itself. When a table entry is set to dirty, the DataIndexer will check and compare that the product has changed. 

The product will be rebuilt, serialised and stored in the product_data field. Then the product is set as out of sync, which means that the data should be sent to Nosto through our APIs.

To further optimise the process, the module makes use of message queues. (ref: https://devdocs.magento.com/guides/v2.3/extension-dev-guide/message-queues/message-queues.html)

All the products that have been rebuilt will be divided into batches and passed as messages to queue processor which will take care of sending the data and set the product as in_sync after it's success. 



## Parallelisation and modes

Starting with the 2.2.6 release, Magento indexers are scoped and multi-threaded and support reindexing in parallel mode. 

Both Nosto's indexers can be executed in parallel mode. The indexers are scoped based on stores. This means that if a merchant has 

n stores, there will be n-threads running in parallel, each indexing a specific store (also called Dimension).

There are a few steps to be taken before enabling parallelisation:

1 - Check the dimension mode for the indexer 

```shell
bin/magento indexer:show-dimensions-mode
```
and the result will be something like
```shell
Product Price:                                     none
Nosto Product Index Data :                         none
Nosto Product Data Invalidator:                    none
```


2 - Set the indexers dimension mode to `store`

```shell
bin/magento indexer:set-dimensions-mode nosto_index_product_data store
```
and 
```shell
bin/magento indexer:set-dimensions-mode nosto_index_product_invalidate store
```
the expected result is
```shell
Dimensions mode for indexer "Nosto Product Index Data " was changed from 'none' to 'store'
```

3 - Make sure that the number of threads declared in the env variable `MAGE_INDEXER_THREADS_COUNT` is equal to the max number of stores.

For testing purposes it can be declared in the cli, like:
```shell
MAGE_INDEXER_THREADS_COUNT=3 php -f bin/magento indexer:reindex nosto_index_product_data
```


## Advices

We strongly advice that both indexer modes are set to `Update by Schedule` for better performance.  This will also make the indexers independent from each other.



## Cronjob

A new cron job is added as a fallback mechanism for products that have not been updated in a long time from the Magento side. 

Basically the cron runs every hour and checks that have not been in x number of hours will be marked as dirty. This works as a expire mechanism for

caching products in our table. The timeframe for which a product should be considered as expired can be set by the merchant.

//ToDo add command for cron and changing the time



## Troubleshooting