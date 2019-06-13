#  Overview
The current repository contains modules that belong to Adobe Stock Integration functionality only. 
To provide the ability to develop the project locally we introduced flow that can help the external developers work with it. 

# Production/testing setup

1. Install Magento framework following the [Installation Guide]

I.e. use the following command to retrieve the composer metapackage:

    composer create-project --repository=https://repo.magento.com/ magento/project-community-edition <install-directory-name>

2. Install the Adobe Stock Integration metapackage using composer:

    `composer require magento/adobe-stock-integration`

3. Install/upgrade Magento database:

    `bin/magento setup:upgrade`

# Development setup

## Installation as a composer package

1.  [Magento git repository](https://github.com/magento/magento2) is cloned and `2.3-develop` branch is checked out. Checking out any `2.3` release tags should work fine as well.

    ```bash
    git clone git@github.com:magento/magento2.git .
    ```

2.  Create `ext` directory in the root directory of Magento:

    ```bash
    mkdir ext
    ```

3.  Git clone the [`adobe-stock-integration`](git@github.com:magento/adobe-stock-integration.git) repository into the appropriate directory inside `ext`:

    ```bash
    git clone git@github.com:magento/adobe-stock-integration.git ext/magento/stock-integration
    ```

3.  Update Composer settings for the project to allow a better development workflow:
    * `minimum-stability` for packages is updated to `dev` value. This allows to install development modules:

            composer config minimum-stability dev
    * Local package sources are configured, to let Composer know where to find the modules. The following command will configure the extension code, inside `ext` directory, to be treated as a package and symlinked to the `vendor` directory:

            composer config repositories.ext path "./ext/*/*/*"

5.  Finally, install the `adobe-stock-integration` metapackage:

    ```bash
    composer require magento/adobe-stock-integration
    ```

At this point, all of the `adobe-stock-integration` modules are symlinked to `vendor` directory, which allows both running Magento installation with additional modules and development using the git workflow.

### Setting up Git workflow
In order to improve Developer Experience when working with this repository structure, a few additional items may be configured:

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

1.  [Magento git repository](https://github.com/magento/magento2) is cloned and `2.3-develop` branch is checked out. Checking out any `2.3` release tags should work fine as well.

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
    composer require astock/stock-api-libphp:dev-master

# Adobe Stock API Setup 

In order to use Adobe API account on the https://console.adobe.io should be created. 
Create new integration to obtain `x-api-key` and `X-Product` to make requests.  