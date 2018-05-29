![2.8.0](https://img.shields.io/badge/nosto-2.8.0-green.svg)

As of version [2.8.0](https://github.com/Nosto/nosto-magento2/releases/tag/2.8.0) Nosto's Magento 2 extension will be automatically adding `marketing_permission` field to the customer tagging and to the buyer ("customer") object in order confirmation. The marketing permission field tells Nosto whether the customer has given [GDPR](https://www.eugdpr.org/) compliant consent of receiving marketing via email or not.

By default Nosto's Magento 2 extension uses Magento's newsletter subscription as a source of information for populating this field. In other words if a customer is also a newsletter subscriber `marketing_permission` field will be set to `true` and Nosto considers that the customer has given GDPR compliant marketing permission consent. If a customer is not a newsletter subscriber `marketing_permission` field will be set to `false` and Nosto considers that the customer has not given GDPR compliant marketing permission.

**Please note if you are using Magento < 2.1.10 the marketing permission info is not sent to Nosto in real time when user updates the newsletter subscription field. This is due to a [Magento bug](https://github.com/magento/magento2/issues/6818) that was fixed in 2.1.10.**   

<img width="758" alt="create_new_customer_account" src="https://user-images.githubusercontent.com/15191701/38088088-49ef30fc-3363-11e8-9287-d5b4911e23b0.png">

If your store has a custom process for gathering marketing permissions or the default logic explained above doesn't fit for your store, you can extend Nosto's Magento 2 extension and amend your logic to the extension. Please read more detailed instructions below.

# Adding custom marketing permission detection
In order to modify marketing permission detection you must create a small Magento 2 module. Start by following the steps described in the wiki page [Extending Nosto's Module](https://github.com/Nosto/nosto-magento2/wiki/Extending-Nosto's-Module).

## Required files and configurations

##### 1. The events config `app/code/My/Nosto/etc/events.xml`

```xml
<?xml version="1.0"?>
<!--suppress XmlUnboundNsPrefix -->
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">
    <event name="nosto_person_load_after">
        <observer name="nosto_person_load_after_marketing_permission" instance="My\Nosto\Observer\Person\Load" />
    </event>
</config>
```

##### 2. The observer `app/code/My/Nosto/Observer/Person/Load.php`

```php
<?php
namespace My\Nosto\Observer\Person;

use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;
use Nosto\Object\AbstractPerson;
use Nosto\Object\ModelFilter;
use Nosto\Tagging\Model\ElementFilter;

class Load implements ObserverInterface
{
    /**
     * NOTE! You must inject the classes / services required to determinate
     * the marketing permission consent
     */
    public function __construct()
    {
    }

    /**
     * Observer for "nosto_person_load_after" event
     *
     * @param Observer $observer
     * @return void
     */
    public function execute(Observer $observer)
    {
        /* @var ModelFilter $modelFilter */
        $modelFilter = $observer->getData('modelFilter');

        // Note that you can disable completely person data processing
        // with the modelFilter
        // $modelFilter->setValid(false);

        /* @var AbstractPerson $person */
        $person = $observer->getData('person');
        if ($modelFilter instanceof ModelFilter
        && $person instanceof AbstractPerson) {
            $person->setMarketingPermission(
                $this->hasMarketingPermissions($person)
            );
        }
    }

    /**
     * Custom marketing permission detection
     *
     * @param AbstractPerson $person
     * @return boolean
     */
    private function hasMarketingPermissions(AbstractPerson $person)
    {
        if ($person->getEmail()) {
            // Do your extra validation here
        }

        return $person->getMarketingPermission();
    }
}
```
