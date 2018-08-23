# Nosto account setup

The plugin creates a new menu item during installation, that is located under the Settings menu in the backend. Note that you may have to clear the cache and reload the backend for the menu item to show up.

![](https://cloud.githubusercontent.com/assets/3352265/8984295/510b61aa-36d9-11e5-9077-35effe378b3e.png)

By clicking the menu item, a window will open showing the Nosto account configuration per shop that is installed. You will need one Nosto account for each shop.

![](https://cloud.githubusercontent.com/assets/3352265/8984290/51044852-36d9-11e5-9198-672d82f326ce.png)

Creating the account is as easy as clicking the install button on the page. Note the email field above it. You will need to enter your own email to be able to activate your account. After clicking install, the window will refresh and show the account configuration.

![](https://cloud.githubusercontent.com/assets/3352265/8984298/512299ce-36d9-11e5-93f3-35a0d7df0ef3.png)

You can also connect and existing Nosto account to a shop, by using the link below the install button. This will take you to Nosto where you choose the account to connect, and you will then be redirected back where you will see the same configuration screen as when having created a new account.

You should now be able to view the default recommendations in your shops frontend by clicking the preview button on the page.


# Plugin Configuration & Feature Flags

To access the plugin configuration page, head to `Configuration` on the top bar, then hit `Basic Settings`
![image](https://user-images.githubusercontent.com/2778820/44520912-09112500-a6da-11e8-8d09-4104a830f188.png)

On the left bar, uncollapse the `Additional Settings` key, and hit the `Personalization For Shopware` item.
On the right panel you can flick the feature flags. <br>

#### Custom Fields
This option enables sending product attributes as custom fields to Nosto. The information is present on the tagging and in the page source, but hidden. If this option is disabled, the information is removed from the page source code.


![screen shot 2018-08-23 at 13 40 59](https://user-images.githubusercontent.com/2778820/44521103-9e141e00-a6da-11e8-90b6-1ea9650676d2.png)


