#  Overview
The current repository contains modules that belong to Adobe Stock Integration functionality only. In order to use the Magento Adobe Stock Integration the package needs to be installed on top of magento2 framework installation.

# Development setup

## Installation via modman

1.  Clone the [`magento2` git repository](https://github.com/magento/magento2) and check out the `2.3-develop` branch. Checking out any `2.3` release tags should work fine as well.

    ```bash
    git clone git@github.com:magento/magento2.git .
    ```

2.  Ensure [Module Manger (modman)](https://github.com/colinmollenhour/modman) is installed:

    ```bash
    brew install modman
    ```

3.  Clone the Adobe Stock Integration repo from the project root directory via modman - the metapackage will be stored inside the `.modman` directory, module symlinks will be created in `app/code` directory:

    ```bash
    modman init
    modman clone git@github.com:magento/adobe-stock-integration.git
    ```

4. Install the Adobe Stock PHP SDK (required dependency) `adobe/stock-api-libphp` via composer

    ```
    composer require astock/stock-api-libphp
    ```

5. Ensure Adobe Stock Integration modules are enabled `bin/magento module:status` / `bin/magento module:enable` (https://devdocs.magento.com/guides/v2.3/extension-dev-guide/build/enable-module.html).

6. Install/Upgrade the database

    ```
    bin/magento setup:install ...
    or
    bin/magento setup:upgrade
    ````

## Installation as a composer package

1.  Clone the [`magento2` git repository](https://github.com/magento/magento2) and check out the `2.3-develop` branch. You may also check out and use any `2.3` release tags.

    ```bash
    git clone git@github.com:magento/magento2.git .
    ```

2.  Create an `ext` directory in the root of the `magento2` project directory:

    ```bash
    cd magento2
    mkdir ext
    ```

3.  Clone the [`adobe-stock-integration`](git@github.com:magento/adobe-stock-integration.git) repository into the appropriate directory inside `ext`:

    ```bash
    git clone git@github.com:magento/adobe-stock-integration.git ext/magento/stock-integration
    ```

3.  Update Composer settings for the project to allow a better development workflow:
    * `minimum-stability` for packages is updated to `dev` value. This allows installation of development modules:

            composer config minimum-stability dev

    * To be able to work with stable packages enable the `prefer-stable` property: `prefer-stable: true`. It should be included right above the `minimum-stability` setting.

    * Next we configure Composer so that it knows where to find new modules. The following command will configure any extension code inside the `ext` directory to be treated as a package and symlinked to the `vendor` directory:

            composer config repositories.ext path "./ext/*/*/*"

5.  Finally, install the `adobe-stock-integration` metapackage:

    ```bash
    composer require magento/adobe-stock-integration
    ```

6. Ensure Adobe Stock Integration modules are enabled `bin/magento module:status` / `bin/magento module:enable` (https://devdocs.magento.com/guides/v2.3/extension-dev-guide/build/enable-module.html).

7. Install/Upgrade the database

    bin/magento setup:install ...
    or
    bin/magento setup:upgrade

At this point, all of the `adobe-stock-integration` modules are symlinked inside the `vendor` directory, which allows both running a Magento installation with additional modules as well as doing development using the standard git workflow.

### Setting up Git workflow
In order to improve the developer experience when working with this repository structure, a few additional items may be configured:

1. Exclude `ext` directories from root directory Git:

    ```bash
    echo ext >> ./.git/info/exclude
    ```

2. Skip root directory `composer.*` files to avoid committing them by mistake:

    ```shell
    git update-index --skip-worktree composer.json
    git update-index --skip-worktree composer.lock
    ```

    This operation is reversible, if needed:

   ```shell
   git update-index --no-skip-worktree composer.json
   git update-index --no-skip-worktree composer.lock
   ```
# Configuration

## Retrieve the Adobe Stock API Key and Secret

In order to use Adobe APIs you need to have an [adobe.com](https://adobe.com) account.

1. Login to [console.adobe.io](https://https://console.adobe.io/)

2. Open Integrations tab using a link in the header or go to [console.adobe.io/integrations](https://console.adobe.io/integrations)

![image](https://user-images.githubusercontent.com/2028541/70395136-adb09680-19f3-11ea-9d29-d0e1f1b20142.png)

3. Create "New Integration"

4. Select "Access an API" integration purpose

![image](https://user-images.githubusercontent.com/2028541/70395156-e3557f80-19f3-11ea-8ca1-4e4e8a741830.png)

5. Select "Creative Cloud" -> "Creative SDK" Adobe service

![image](https://user-images.githubusercontent.com/2028541/70395171-ff592100-19f3-11ea-995a-92d7fc5b1229.png)

6. Fill the "Integration Details" form. Use the following information:

 - Platform: Web
 - Default redirect URI: https://${HOST}/${ADMIN_URI}/adobe_ims/oauth/callback/
 - Redirect URI pattern: https://${HOST}/${ADMIN_URI}/adobe_ims/oauth/callback/.* (add a forward slach "\" before each dot in the hostname)

Where `${HOST}` is your magento2 instance's fully qualified domain name (i.e. https://magento2.test) and `${ADMIN_URI}` is your instance's admin URI (can be retrieved by running `magento info:adminuri`).

For example, if your redirect URI is `https://magento2.test/admin_wa7h9n/adobe_ims/oauth/callback/`, your redirect URI pattern will be `https://magento2\\.test/admin_wa7h9n/adobe_ims/oauth/callback/.*`.

![image](https://user-images.githubusercontent.com/2028541/70395270-f9177480-19f4-11ea-8d0a-1a8268fdf706.png)

7. Once the integration is created copy the "API Key" and "Client Secret" to corresponding fields in Magento System Configuration: `Stores -> Configuration -> Advanced -> System -> Adobe Stock Integration`

![image](https://user-images.githubusercontent.com/2028541/70395311-485da500-19f5-11ea-9017-b89df7038571.png)