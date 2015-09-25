When doing new releases of the plugin, you need to check the following:

1. The version number
    * Always change the version number when doing a new release
    * The version numbering follows the semantic versioning standard (http://semver.org/)
    * The version number is located in the `Bootstrap.php` file (method `getVersion()`)
    * Always create an entry in the `CHANGELOG.md` file for each new version
2. Update scripts
    * If the changes to the module require database changes, structural or content, then add an update section in the `update()` method inside `Bootstrap.php`
    * Shopware calls this method automatically when updating between versions
3. Double check the Nosto SDK
    * The SDK version is handled via composer, so check you have the correct version installed

In order to publish the new release to the Shopware Community Store, you need to upload a zip archive in the `Plugin Management -> Plugin Overview` section of your Shopware account pages on http://account.shopware.com. Edit the existing plugin on the page and navigate to the `Versions` page. There you can upload the zip archive and request a review for it. Shopware uses an automatic code review that has to be ran each time a new version of the plugin is released. After the review has passed, the plugin is automatically released to the Community Store.

To create the zip archive, create a new folder called `Frontend` and then copy the whole repository inside it as a folder called `NostoTagging`. Then strip out all unnecessary files and folders, i.e. all hidden files (`.*` recursively), the SDK `tests/_output` and `vendor` folders (used for testing the SDK and may not be added if you have never ran the tests) and the `.env` file.

If you are working on a MAC, you need to exclude all mac specific files from the archive, or the plugin cannot be installed in Shopware. To create the zip archive, you can you the command `zip -r NostoTagging-x.x.x.zip Frontend -x "*.DS_Store" -x "__MACOSX"`.