## Module

`Magento\MediaGalleryUi` module is responsible for Ui implementation of the MediaGallery.

## Functionality

MediaGalleryUi provides the UI implementation that allows the user to organize and manage their media assets on the server. This interface is accessible through the `Content` -> `Media Gallery` page, features like filters, pagination and sorting are available to the user to facilitate the management of assets.

## MediaGallery Updates

`Magento\MediaGalleryUi` will use `Magento\Framework\Api\SearchCriteria\CollectionProcessorInterface` to process the `SearchCriteria`, we will replace the internal implementation that is using `SelectModifierInterface` as extension point for the `DataProvider`.

![MediaGalleryUi Diagram](https://user-images.githubusercontent.com/3008360/84629373-19634700-aee2-11ea-9b9b-20aefddf9888.png)

### Changes required

In order to achieve the behavior described above we will need to:

* Inject the `Magento\Framework\View\Element\UiComponent\DataProvider\CollectionFactory` directly to our `DataProvider` in order to create the collection required on the `SearchCriteria`.
* Inject the `Magento\Framework\Api\SearchCriteria\CollectionProcessorInterface` that will be responsible to process the `SearchCriteria`
* Override the `getSearchResult` method to create the collection and call the `CollectionProcessorInterface` with the collection and `SearchCriteria`.
* Update the di.xml to introduce collection processors for Filters, Sorting, Pagination and Joins.

## Extending MediaGallery

`Magento\MediaGalleryUi` will provide the `CollectionProcessorInterface` for Filters, Sorting, Pagination, and Joins and these will be the extension points for other modules to extend the behavior.

