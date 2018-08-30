## PHP Requirements

The Nosto Magento 2 extension requires at least PHP version 5.5.0 and it's also compatible with PHP >= 7.0.0

## Installing the extension

Currently the only way of installing the extension is via [Composer](https://getcomposer.org/). If you don't have composer installed yet you can get it by following [these instructions](https://getcomposer.org/doc/00-intro.md). It's recommended to install composer globally. You will also need public key and private key from Magento Marketplace or Magento Connect in order to install packages to Magento 2 via Composer. Please follow these instructions to get public key and private key http://devdocs.magento.com/guides/v2.2/install-gde/prereq/connect-auth.html. Once you have composer installed you can install Nosto extension (nosto/module-nostotagging).

```composer require --no-update nosto/module-nostotagging:"@stable" && composer update --no-dev```

After the packages are installed you still need to enable the module by running following commands inside Magento's installation base directory. Before running the bin/magento command make sure the file is executable. 

```php bin/magento module:enable --clear-static-content Nosto_Tagging```

```php bin/magento setup:upgrade```

```php bin/magento cache:clean```

```php bin/magento setup:di:compile```

You might need to change file permissions or ownership of the generated files after the installation.

After running the commands above you can login to the store admin. You will find Nosto -link under Marketing section. 

[![asciicast](https://asciinema.org/a/5008700lv8agyc29wfbrk71gb.png)](https://asciinema.org/a/5008700lv8agyc29wfbrk71gb?speed=5)