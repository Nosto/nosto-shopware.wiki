## How does Nosto pickup the product data for configurable products
As Nosto does not index variations separately it uses one variation as a "main product". Nosto picks up the values from the preselected (see screenshot below) variation for the main product. In other words Nosto picks the product price and image url from the preselected variation.  

![shopware-preselection](https://user-images.githubusercontent.com/15191701/40541338-07acc27a-6024-11e8-8c0a-e0c7c809eecd.png)

When the plugin encounters an error, it logs it in the Shopware plugins error log. You can find the log file in 
## How do I view plugin errors?

When the plugin encounters an error, it logs it in the Shopware plugins error log. You can find the log file in `SHOPWARE/logs/plugin_production-YYYY-MM-DD.log` on your server. When encountering an error with the plugin, please attach the log when reporting the issue to Nosto.