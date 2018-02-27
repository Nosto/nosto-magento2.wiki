## First steps

Set application to development mode with

``` bash
bin/magento deploy:mode:set developer
```

In case you are using one of Magento's built in themes, you need to create a child theme. It is required that you have a theme defined in the `app/design/frontend` directory in order to modify the positioning of Nosto's blocks. <br> 
Notice that any Widget that has been previously defined in Magento's Backend will have to be recreated in the child theme as well. <br>
If you already have a custom theme, go to [Managing Blocks](#managing-blocks)

### Create a storefront theme
Do not directly modify Magento's built in themes, instead create a new custom theme.

The minimal steps required to add a new theme in the Magento system are the following:

- Create a directory for the theme under
 ```
 app/design/frontend/<your_vendor_name>/<your_theme_name>
 ```
- Add a declaration file `theme.xml` 
	``` xml
    <theme xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/theme.xsd">
         <title>You theme name</title> <!-- your theme's name -->
         <parent>Magento/blank</parent> <!-- the parent theme, in case your theme inherits from an existing theme -->
    </theme>```
- Add `registration.php`.
     ``` php
     <?php
         \Magento\Framework\Component\ComponentRegistrar::register(
              \Magento\Framework\Component\ComponentRegistrar::THEME,
              'frontend/<vendor>/<theme_name>',
              __DIR__
         );
     ```

- Activate your theme in the Admin panel.
     - Go to Content on the sidebar

     ![menubar_design](https://user-images.githubusercontent.com/2778820/36483253-4c8532d2-171e-11e8-95b2-ba129bd0ca2c.png)

     - Select configuration under Design
     - Click on your recently created theme
     - Select the Edit action to your corresponding to your store view
     - On the Default Theme section, select your recently created theme in the dropdown

     ![storeview_theme](https://user-images.githubusercontent.com/2778820/36483340-826a6c5a-171e-11e8-93de-449f5744d7ec.png)

     - Save the configuration
     - Clear Magento's cache

# Managing Blocks

## Enable Template Path Hints for Storefront

In order to identify which block, or which template is being used in Magento's front end blocks, we need to activate `Template Path Hints`

- On the Magento 2 Admin Panel, click on `Stores`, then `Configuration` under the Settings tab
- Scroll down and uncollapse the `Advanced` group, now select `Developer`
- Under the `Debug` group you will find `Enabled Template Path Hints for Storefront`, select `Yes` from the dropdown menu and hit the `Save Config` button.

Your frontend now should look like this:
![screen shot 2018-02-26 at 11 52 47](https://user-images.githubusercontent.com/2778820/36664059-349c6272-1aec-11e8-9a8e-ecebd0a616d2.png)

## Add Layout and Template Files - Overriding
After identifying which template we want to override, in this example we will use the `element.phtml` template,
we will now look at it's layout file located in the `Vendor\Nosto` folder of your Magento 2 Installation.

Navigate to `vendor\nosto\module-nostotagging\view\frontend\templates` and you will find the `element.phtml`
Now, if we want to override this template, we need to create a folder with the name of the module we are overriding. In this case the module name is `Nosto_Tagging`, so we will create this folder in the theme we created during the previous steps.

In the path `app/design/frontend/<vendor>/<theme_name>/Nosto_Tagging` we need to create 2 new directories.

- Create a new folder named `layout` and another folder named `templates`
- Inside the `templates` directory, we put the new templates structure we want Nosto to use, so create a file `element.phtml` with this content:
```php
<div class="nosto_element" id="<?php echo $this->escapeHtml($this->getElementId()); ?>">
    <?php echo __('This is a superb custom text'); ?>
</div>

```
- Inside the `layout` folder we need to create a new file named default.xml, the basic structure for this file is:
 ```xml
<?xml version="1.0"?>

<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="content">
            <block class="Nosto\Tagging\Block\Element" name="customelement" template="Nosto_Tagging::element.phtml"></block>
        </referenceContainer>
    </body>
</page>
```
Clear cache and visit Magento's FrontEnd, and you should see the text in Nosto's element.

![screen shot 2018-02-26 at 14 31 16](https://user-images.githubusercontent.com/2778820/36670715-ca1c7868-1b01-11e8-9c69-e0bed2dfbe3a.png)

## Moving Blocks Position
In order to move a block inside a page, we need to set the tag `move` in out layout file. <br>
Navigate to `app/design/frontend/<vendor>/<theme_name>/Nosto_Tagging/layout` and use the corresponding xml file to define which block you will move to where. In this case, let's use the `default.xml` to move the `Recommendations for you block`:

```xml
<body>
     <move element="nosto.page.home1" destination="header.container" as="new_alias"/>
</body
```
You can also use the attributes `after="-"` and `before="-"` to define exactly after or before which element you will put the new one. The dash `-` means all elements.
- The tag above will move the `nosto.page.home1` block to the very top of the page.
- Set the destination container in the `destination` tag attribute
- Set the new alias in the `as` attribute
- You can also set the order using the `before` and after `elements` to move inside the same container
- Additionally, you can find the Nosto block names in the xml files under the `%magento_installation_path%/vendor/nosto/module-nostotagging/view/frontend/layout` directory

<img width="1439" alt="screen shot 2018-02-26 at 17 19 06" src="https://user-images.githubusercontent.com/2778820/36678371-370b9352-1b19-11e8-9de3-6250ea6abf94.png">

