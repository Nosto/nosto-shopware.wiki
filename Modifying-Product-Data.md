**NOTE:** you need version 2.0.0 or higher of the Nosto plugin for this to work.

In order to modify the product data that is sent to Nosto, you need to create your own mini-plugin. Why a new plugin? Because in addition to the product meta-data that is added to your shops frontend, Nosto also uses a server-to-server API to send product information when products are updated in the Shopware backend. This is done to always keep the recommendations up-to-date with the newest information. If you would only override the template file for the meta-data in the frontend, the changes would not affect the API calls form the backend, which would cause Nosto to get conflicting information about the same products.

The plugin requires only 1 file to work. Below you can find an example plugin which you can simply copy&paste into your Shopware plugins folder inside your installation. Let's call the module `My Nosto`. First create a folder, `MyNosto`, inside your Shopware plugins folder, i.e. `SHOPWARE/engine/Shopware/Plugins/Local/Frontend/MyNosto`. Then copy paste the file below into that new folder.

**NOTE:** if you cannot make changes directly inside your Shopware installation, you can create a `Frontend/MyNosto` folder structure locally on your own computer and put the file inside the `MyNosto` folder, after which you create a zip archive of the `Frontend"` folder that you can then upload in your Shopware backend like any other plugin.

File `Bootstrap.php`

    <?php
    /**
     * Copyright (c) 2015, Nosto Solutions Ltd
     * All rights reserved.
     *
     * Redistribution and use in source and binary forms, with or without
     * modification, are permitted provided that the following conditions are met:
     *
     * 1. Redistributions of source code must retain the above copyright notice,
     * this list of conditions and the following disclaimer.
     *
     * 2. Redistributions in binary form must reproduce the above copyright notice,
     * this list of conditions and the following disclaimer in the documentation
     * and/or other materials provided with the distribution.
     *
     * 3. Neither the name of the copyright holder nor the names of its contributors
     * may be used to endorse or promote products derived from this software without
     * specific prior written permission.
     *
     * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
     * AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
     * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
     * ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
     * LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
     * CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
     * SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
     * INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
     * CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
     * ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
     * POSSIBILITY OF SUCH DAMAGE.
     *
     * @author Nosto Solutions Ltd <shopware@nosto.com>
     * @copyright Copyright (c) 2015 Nosto Solutions Ltd (http://www.nosto.com)
     * @license http://opensource.org/licenses/BSD-3-Clause BSD 3-Clause
     */
    
    /**
     * Plugin for overriding Nosto default behavior.
     *
     * Depends on the "Personalization for Shopware" plugin by Nosto.
     * Extends Shopware_Components_Plugin_Bootstrap.
     *
     * @package Shopware
     * @subpackage Plugins_Frontend
     * @author Nosto Solutions Ltd <shopware@nosto.com>
     * @copyright Copyright (c) 2015 Nosto Solutions Ltd (http://www.nosto.com)
     */
    class Shopware_Plugins_Frontend_MyNosto_Bootstrap extends Shopware_Components_Plugin_Bootstrap
    {
        /**
         * @inheritdoc
         */
        public function getCapabilities()
        {
            return array(
                'install' => true,
                'update' => true,
                'enable' => true
            );
        }
    
        /**
         * @inheritdoc
         */
        public function getLabel()
        {
            return 'My Nosto';
        }
    
        /**
         * @inheritdoc
         */
        public function getVersion()
        {
            return '0.1.0';
        }
    
        /**
         * @inheritdoc
         */
        public function getInfo()
        {
            return array(
                'version' => $this->getVersion(),
                'label' => $this->getLabel(),
                'source' => $this->getSource(),
                'author' => 'Nosto Solutions Ltd',
                'supplier' => 'Nosto Solutions Ltd',
                'copyright' => 'Copyright (c) 2015, Nosto Solutions Ltd',
                'description' => 'Plugin for overriding Nosto default behavior',
                'support' => 'support@nosto.com',
                'link' => 'http://nosto.com'
            );
        }

        /**
         * @inheritdoc
         */
        public function install()
        {
            $this->registerMyEvents();
            return true;
        }

        /**
         * @inheritdoc
         */
        public function uninstall()
        {
            return true;
        }
    
        /**
         * @inheritdoc
         */
        public function update($version)
        {
            return true;
        }
    
        /**
         * Event listener for `Shopware_Plugins_Frontend_NostoTagging_Components_Model_Product_AfterLoad`.
         *
         * Listener for modifying the Nosto product information before it is used in
         * the shop frontend or the server-to-server API.
         *
         * The event arguments will always include:
         *
         * - "nostoProduct" the Shopware_Plugins_Frontend_NostoTagging_Components_Model_Product
         * - "article" the Shopware Article
         * - "shop" the Shopware Shop
         *
         * Modifying the product object will directly reflect on the data that is
         * sent to Nosto. The object has a public API of setter methods to modify
         * it's content. Some common use cases are document in below method.
         *
         * You can find a full reference of the available product fields in the
         * Nosto support center.
         *
         * @param Enlight_Event_EventArgs $args
         *
         * @see https://support.nosto.com/get-started/tagging-product-pages/
         */
        public function onNostoTaggingComponentsModelProductAfterLoad(Enlight_Event_EventArgs $args)
        {
            /** @var Shopware_Plugins_Frontend_NostoTagging_Components_Model_Product $nostoProduct */
            $nostoProduct = $args->get('nostoProduct');
    
            /*
             * Example 1
             *
             * Adding "tag1", "tag2" and "tag3" properties.
             *
             * These properties are used to include more information about the
             * product that can in turn be used for more granular control in the
             * product recommendations.
             *
             * The tags are string values that can be added to the product.
             */
    //		$nostoProduct->addTag1('test_tag1');
    //		$nostoProduct->addTag2('test_tag2');
    //		$nostoProduct->addTag3('test_tag3');

            // This can be removed when implementing this plugin, it's here only to
            // check that the override works when implemented.
            $nostoProduct->addTag3('nosto');

            /*
             * Example 2
             *
             * Replacing all the tags for "tag1", "tag2" or "tag3" properties.
             *
             * The "tag2" and "tag3" properties will be empty by default, so this
             * method is an easy way to add a set of tag values without looping
             * through them. Be careful with the "tag1" property though, as that can
             * contain pre-defined values, which will be lost of using this method.
             * For the "tag1" property it is safer to use the method is `Example 1`.
             *
             * The format is an array containing string values.
             */
    //		$nostoProduct->setTag1(array('test1_tag1', 'test2_tag1'));
    //		$nostoProduct->setTag2(array('test1_tag2', 'test2_tag2'));
    //		$nostoProduct->setTag3(array('test1_tag3', 'test2_tag3'));

            /*
             * Example 3
             *
             * Changing the product image URL.
             *
             * If you are, for example, using a 3rd party cloud storage for your
             * product images.
             *
             * The url must be absolute and includes the protocol (http or https).
             */
    //		$nostoProduct->setImageUrl('http://example.com/p/example.jpg');
        }
    
        /**
         * Registers events for this plugin.
         *
         * Run on install.
         */
        protected function registerMyEvents()
        {
            /*
             * Register an event listener for the Nosto product object "AfterLoad"
             * event. This event is dispatched when the product object has been
             * loaded with data, before it is used in either the frontend or in the
             * server-to-server API calls. At this point you can modify it's content
             * that is sent to Nosto.
             */
            $this->subscribeEvent(
                'Shopware_Plugins_Frontend_NostoTagging_Components_Model_Product_AfterLoad',
                'onNostoTaggingComponentsModelProductAfterLoad'
            );
        }
    }

Once you've gotten the plugin into your Shopware installation, you should see it inside your Shopware Plugin Manager. Click the `active` button next to the plugin to activate it and clear the shop cache. Now you can start modifying the product information. The changes you make will be taken into use instantly both in the shop frontend (you can view the changes in the handy Nosto debug toolbar when navigating the product pages) and in the backend API requests.

How does it work? The Nosto plugin will dispatch an event called `Shopware_Plugins_Frontend_NostoTagging_Components_Model_Product_AfterLoad` whenever the product is loaded for frontend or backend tasks. By listening to this event you add/modify the product before it is used, and thus your changes will be included when the data is sent to Nosto.