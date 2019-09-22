Magento Adobe Stock Integration modules are provided via  metapackage that contain Api, Implementation and Ui modules.

## Modules by packages

The implementation of Adobe Stock Integration contains delivery to the main `magento/adobe-stock-integration` package as well as extracting reusable functionality to `magento/magento2` and authentication and user profile related code to `magento/adobe-ims` module. We also interact with `adobe/stock-api-libphp` repository (`astock/stock-api-libphp` package)

<p align="center">
 <img alt="Modules structure" width="600" src="https://user-images.githubusercontent.com/2028541/65392819-c3a5a800-dd70-11e9-82fc-27c42957bed0.png">
</p>

## Modules by layer

Adobe Stock Integration modules can be divided:

In 3 layers based on the depth:
1. Presentation layer (`UI` suffix modules) - contain only what's needed for the UI
2. API layer (`Api` suffix modules) - contain only the interfaces
3. Implementation layer (all other modules) - the core, containing the `Api` modules implementation

In 3 layers based on how specific to particular Adobe Stock feature the module is
1. Image (implementation for specific asset type)
2. Asset (all functionality related to Adobe Stock assets in general)
3. Client (basement, the module establishing the connection between Magento code and Adobe Stock SDK code)

<p align="center">
 <img alt="Modules structure" width="600" src="https://user-images.githubusercontent.com/2028541/65392912-411de800-dd72-11e9-9774-28060d57f323.png">
</p>