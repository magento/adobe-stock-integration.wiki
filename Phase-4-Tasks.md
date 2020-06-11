[Magento extracts image meta data from file](https://github.com/magento/adobe-stock-integration/issues/1183)
 - Create MediaGalleryMetadata and MediaGalleryMetadataApi modules
 - Create Exif reader
 - Create Xmp reader
 - Create IPTC reader
 - Create Exif writer
 - Create Xmp writer
 - Create IPTC writer
 - Create GetMetadataInterface implementation
 - Create AddMetadataInterface implementation
 - Get metadata from file on image uploading (media gallery & framework unloaders).
 - Save metadata to file on editing (depends on Edit attributes story & Add description filed to media asset)
 - Add metadata to synchronization process

[User edits image attributes in Media Gallery](https://github.com/magento/adobe-stock-integration/issues/724)
 - Add `description` and `hash` fields to media asset (P1)
 - Populate value when saving image from Adobe Stock
 - [SaveAssetsKeywordsInterface to delete keywords that are linked to the asset but not provided in the argument](https://github.com/magento/adobe-stock-integration/issues/1391)
 - Create an endpoint for saving asset attributes
 - Create a form for editing attributes on side panel opening from image details

[User sees warning when deleting image if it's used on storefront](https://github.com/magento/adobe-stock-integration/issues/1310)
 - [Add used in information to the warning](https://github.com/magento/adobe-stock-integration/issues/1390)

[User sees entities where asset is used in](https://github.com/magento/adobe-stock-integration/issues/1292)
 - Add ability to set the filters on UI grid via GET parameters of request (requires investigation)
 - Add asset filter to product grid
 - Add asset filter to cms page grid
 - Add asset filter to cms block grid
 - Add Category grid page
 - Add asset filter to category grid
 - Add links to grids to the image details panel

[User filters images by the area they used in](https://github.com/magento/adobe-stock-integration/issues/1291)
 - Update media gallery data provider to utilize collection processor and migrate current filters/joins
 - Introduce Used In filter
 - Introduce Store view filter
 - Introduce Enabled filter
 - Introduce User In Products filter
 - Introduce User In Categories filter
 - Introduce User In Pages filter
 - Introduce User In Blocks filter

[User filters images that are not used in the content](https://github.com/magento/adobe-stock-integration/issues/1059)
 - Add "No used anywhere" option to the Used In filter

User finds image duplicates (depends on `hash` field)
 - Add duplicated images filter

[User deletes images in bulk from Media Gallery](https://github.com/magento/adobe-stock-integration/issues/461)
 - Introduce the mode context to the media gallery UI (two available modes by default: regular and massaction) mode switching should be done by toolbar buttons
 - Introduce the ability to select multiple images in the massaction mode
 - Add indication of number of selected records to massaction mode
 - Show only Delete and Cancel buttons in massaction mode
 - Remove image context menu in the massaction mode
 - Add selection checkboxes in massaction mode

Technical tasks
 - Extact AdobeIms functionality to separate repo
 - Move MediaGallery related modules to magento core
 - Use Adobe Stock stub for CICD