In order to modify the product data that is sent to Nosto you must create a small Magento 2 module. Start by following the steps described in the wiki page [Extending Nosto's Module](https://github.com/Nosto/nosto-magento2/wiki/Extending-Nosto's-Module). <br>
By creating a M2 module you can override the product model in a way that the modifications take place in API calls, exports and in the tagging. The extension requires only 5 files to work.

## Required files and configurations

##### 1. The events config `app/code/My/Nosto/etc/events.xml`

```xml
<?xml version="1.0"?>
<!--suppress XmlUnboundNsPrefix -->
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">
    <event name="nosto_product_load_after">
        <observer name="nosto_product_load_after" instance="My\Nosto\Observer\Product\Load" />
    </event>
</config>
```

##### 2. The observer `app/code/My/Nosto/Observer/Product/Load.php`

```php
<?php

namespace My\Nosto\Observer\Product;

use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;

class Load implements ObserverInterface
{
    public function __construct()
    {
    }

    /**
     * Observer for "nosto_product_load_after" event
     *
     * @param Observer $observer
     * @return void
     */
    public function execute(Observer $observer)
    {
        /* @var $product \NostoProduct */
        $product = $observer->getProduct();
        $product->setTag3(['Nosto test']);
    }
}
```
If all the steps were followed correctly, your final directory structure should have these files:
```bash
app
├── code
│   └── My
│       └── Nosto
│           ├── Observer
│           │   └── Product
│           │       └── Load.php
│           ├── composer.json
│           ├── etc
│           │   ├── events.xml
│           │   └── module.xml
│           ├── registration.php
```