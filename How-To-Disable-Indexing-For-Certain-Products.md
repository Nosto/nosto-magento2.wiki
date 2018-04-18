In order to remove certain products from Nosto indexing, it's necessary to override the product data. <br>

Start by following the steps described in [Extending Nosto's Module](https://github.com/Nosto/nosto-magento2/wiki/Extending-Nosto's-Module).

Similarly to steps described in the article [Overriding Product Data](https://github.com/Nosto/nosto-magento2/wiki/Overriding-Product-Data), register the event in the `app/code/My/Nosto/etc/events.xml` file and set the validation to false in `app/code/My/Nosto/Observer/Product/Load.php`

## Required files and configurations
##### 1. The events config `app/code/My/Nosto/etc/events.xml`
```xml
<?xml version="1.0"?>
<!--suppress XmlUnboundNsPrefix -->
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">
    <event name="nosto_product_load_before">
        <observer name="nosto_product_load_before" instance="My\Nosto\Observer\Product\Load" />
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
     * Observer for "nosto_product_load_before" event
     *
     * @param Observer $observer
     * @return void
     */
    public function execute(Observer $observer)
    {
        /* @var $product \NostoProduct */
        $product = $observer->getProduct();
        $modelFilter = $observer->getData('modelFilter');

        // If the product meets your desired criteria, set valid to false
        foreach ($product->getCategories() as $category) {
            if ($category === 'category') {
                $modelFilter->setValid(false);
            }
        }
    }
}
```
