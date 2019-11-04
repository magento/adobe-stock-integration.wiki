#  Overview
The current repository contains modules that belong to Adobe Stock Integration functionality only. 
To provide the ability to develop the project locally we introduced a development workflow that can help external developers work with the project. 

# Development setup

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

At this point, all of the `adobe-stock-integration` modules are symlinked inside the `vendor` directory, which allows both running a Magento installation with additional modules as well as doing development using the standard git workflow.

You may need to ensure that there are no `Magento_Adobe*` modules listed as disabled when you run `bin/magento module:status`. If they are, [follow the docs on how to enable modules](https://devdocs.magento.com/guides/v2.3/extension-dev-guide/build/enable-module.html).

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

### Dependency installation

The required external dependency is `adobe/stock-api-libphp`

    composer config repositories.stock-api-libphp vcs git@github.com:adobe/stock-api-libphp.git
    composer require astock/stock-api-libphp:1.1.2

# Adobe Stock API Setup

## Generating the API Keys

In order to use Adobe APIs you need to have an [adobe.io Console](https://console.adobe.io) account. 

Next, create a new integration to obtain an `Api-Key` and `Private Key` which are required to make requests to Adobe services.

![Screenshot 2019-07-28 at 20 52 23](https://user-images.githubusercontent.com/1080386/62012145-426bd380-b17a-11e9-98e1-3f94704d37a6.png)

Select the `Creative SDK` option. `magento/adobe-stock-integration` does not currently support `Adobe Stock` because of missing several important features.

![image](https://user-images.githubusercontent.com/39480008/65178209-de78d380-da75-11e9-922a-9711255eb2ff.png)

![image](https://user-images.githubusercontent.com/1080386/62152246-0e1f2100-b2fa-11e9-8e68-14ab46709a02.png)

The correct value to use for the redirect URI depends on your Magento instance. The URI will look like:

    ${HOST}/${ADMIN_URI}/adobe_ims/oauth/callback/

Where `${HOST}` is your magento2 instance's fully qualified domain name (i.e. https://magento2.test) and `${ADMIN_URI}` is your instance's admin URI (can be retrieved by running `magento info:adminuri`).

The redirect URI pattern is the same as your redirect URI with two changes:

1. Any periods (`.`) need to be escaped with two backslashes.
2. You will need to add `.*` to the end of the pattern.

For example, if your redirect URI is `https://magento2.test/admin_wa7h9n/adobe_ims/oauth/callback/`, your redirect URI pattern will be `https://magento2\\.test/admin_wa7h9n/adobe_ims/oauth/callback/.*`.

## Using the API Keys

Use the `Api-Key` and `Private Key` generated in the previous step to fill out the system configuration form in your Magento instance(Stores -> Configuration -> Advanced -> System -> Adobe Stock Integration).
![image](https://user-images.githubusercontent.com/52645/66237868-23327a80-e6c4-11e9-9252-60af7143c445.png)