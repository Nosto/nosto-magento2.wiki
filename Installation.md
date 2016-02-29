The preferred way of installing the extension is via Composer. If you don't have composer installed yet you can get it by following [these instructions](https://getcomposer.org/doc/00-intro.md). It's recommended to install composer globally. Once you have composer installed you can install Nosto extension (nosto/magento2-extension).

```composer require nosto/magento2-extension```

After the packages are installed you still need to enable the module by running following commands inside Magento's installation base directory. Before running the bin/magento command make sure the file is executable. 

```bin/magento module:enable Nosto_Tagging --clear-static-content```

```bin/magento setup:upgrade```

You might need to change file permissions or ownership of the generated files after the installation.  

After running the commands above you can login to the store admin. You will find Nosto -link from the main navigation bar.