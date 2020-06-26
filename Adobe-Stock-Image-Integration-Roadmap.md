
Phase 1 - **Search and upload watermarked preview**
1. Image search GUI in Magento Admin
2. Image Search API
3. Integration with Media Gallery
4. Save image attributes into DB

Phase 2 - **License stock images**
1. Adobe login with IMS 
2. Image License API

Phase 3 - **Replace watermarked preview with licensed image**
1. Update Media Gallery UI to display image attributes
2. License preview image
3. Replace preview with licensed copy in Media Storage and content pages

Phase 4 - **Manage images in Media Gallery**
1. Filter images that are not used in the content
2. Filter images used in the content space
3. Filter images used in catalog space 

Phase 5 - **Optimize Adobe Stock images to use on the website**
1. Programmatically generate web optimized image rendition based on configuration parameters  
2. Programmatically generate image source set
3. User creates image rendition for individual images 
2. User selects image rendition to use inside the content on a particular breakpoint

# Phase 1 

![AdobeStockSequense-2](https://user-images.githubusercontent.com/5603216/56696198-c52f4f00-66b0-11e9-9ae0-974f834a2ff6.png)

## Stories
* [Masonry Grid Component](https://github.com/magento/adobe-stock-integration/issues/28)
* [User configures Adobe Stock integration](https://github.com/magento/adobe-stock-integration/issues/29)
* [Adobe and Magento teams views report on Adobe Stock integration KPIs](https://github.com/magento/adobe-stock-integration/issues/30)
* [User accesses stock images from Magento Admin](https://github.com/magento/adobe-stock-integration/issues/22)
*  [User searches images by keywords](https://github.com/magento/adobe-stock-integration/issues/23)
* [User views the image details](https://github.com/magento/adobe-stock-integration/issues/24)
* [User saves image preview](https://github.com/magento/adobe-stock-integration/issues/26)
* [User returns to the same state of image grid after saving image preview](https://github.com/magento/adobe-stock-integration/issues/31)
* [User filters images by type](https://github.com/magento/adobe-stock-integration/issues/32)
* [User filters images by orientation](https://github.com/magento/adobe-stock-integration/issues/33)
* [User filters images by price](https://github.com/magento/adobe-stock-integration/issues/34)
* [User filters safe content images](https://github.com/magento/adobe-stock-integration/issues/35)
* [User filters isolated image only](https://github.com/magento/adobe-stock-integration/issues/36)
* [User filters images by image color](https://github.com/magento/adobe-stock-integration/issues/37)
* [User chooses the number of images to display on the page](https://github.com/magento/adobe-stock-integration/issues/38)
* [User sorts the order of images in the grid](https://github.com/magento/adobe-stock-integration/issues/39)
* [User navigates to next/previous image from the currently viewed](https://github.com/magento/adobe-stock-integration/issues/40)
* [User controls access to Adobe Stock images from Admin Panel in ACL](https://github.com/magento/adobe-stock-integration/issues/42)

# Phase 2
![Image 8-7-19 at 1 22 PM](https://user-images.githubusercontent.com/5603216/62647636-96af4a00-b916-11e9-9e4d-37859036c7ee.JPG)

## Stories
* [User sees the curated images when open Stock](https://github.com/magento/adobe-stock-integration/issues/344)
* [User logs into Adobe Stock](https://github.com/magento/adobe-stock-integration/issues/308)
* [User licenses an image](https://github.com/magento/adobe-stock-integration/issues/307)
* [User views licensed images in the grid](https://github.com/magento/adobe-stock-integration/issues/309)
* [User saves licensed image into Magento Media Gallery](https://github.com/magento/adobe-stock-integration/issues/310)
* [User locates licensed and uploaded image inside Media Gallery](https://github.com/magento/adobe-stock-integration/issues/312)
* [User set the image name ](https://github.com/magento/adobe-stock-integration/issues/328)
* [User locates preview image in the Media Gallery](https://github.com/magento/adobe-stock-integration/issues/329)
* [User sees images from the same series as the currently viewed image](https://github.com/magento/adobe-stock-integration/issues/324)
* [User searches for images from the same series as the currently viewed one](https://github.com/magento/adobe-stock-integration/issues/346)
* [User sees images of the same model as currently viewed](https://github.com/magento/adobe-stock-integration/issues/345)
* [User searches for images of the same model as the currently viewed one](https://github.com/magento/adobe-stock-integration/issues/347)
* [User sees current image tags](https://github.com/magento/adobe-stock-integration/issues/349)
* [User searches for an image by its tag](https://github.com/magento/adobe-stock-integration/issues/348)
* [User sees credits available on their account ](https://github.com/magento/adobe-stock-integration/issues/356)
* [User signs out from Stock](https://github.com/magento/adobe-stock-integration/issues/389)
* [User sees stock interface localized](https://github.com/magento/adobe-stock-integration/issues/41)
* [Developer can leverage AdobeLogin implementation in 3d party modules](https://github.com/magento/adobe-stock-integration/issues/390)

# Phase 3
* [User sees basic image attributes in Media Gallery](https://github.com/magento/adobe-stock-integration/issues/428)
* [User licenses the image inside Media Gallery](https://github.com/magento/adobe-stock-integration/issues/429)
* [User views stock license status in Media Gallery grid](https://github.com/magento/adobe-stock-integration/issues/430) 
* [User views limited image information from the image grid in Media Gallery](https://github.com/magento/adobe-stock-integration/issues/460)
* [User sees pages the image is used in Magento](https://github.com/magento/adobe-stock-integration/issues/717) 
* [User filters images by the license status](https://github.com/magento/adobe-stock-integration/issues/755)
* [User filters images by the upload date](https://github.com/magento/adobe-stock-integration/issues/756)
* [User filters images by the modified date](https://github.com/magento/adobe-stock-integration/issues/757)
* [User filters images by their keywords](https://github.com/magento/adobe-stock-integration/issues/725)
* [User uses pagination to navigate through the images in Media Gallery](https://github.com/magento/adobe-stock-integration/issues/758) 
* [User accesses Media Gallery from the Admin Panel main navigation](https://github.com/magento/adobe-stock-integration/issues/937)
* [User saves filters state as a grid view](https://github.com/magento/adobe-stock-integration/issues/1485)

# Phase 4
## Iteration 1 - Filter images used in Magento Storefront 
* [Magento extracts image meta data from file](https://github.com/magento/adobe-stock-integration/issues/1183)
* [User edits image attributes in Media Gallery](https://github.com/magento/adobe-stock-integration/issues/724)
* [User manages ACL rules for Media Gallery]()
* [User sees entities where asset is used in](https://github.com/magento/adobe-stock-integration/issues/1292)
* [User filters images that are not used in the content](https://github.com/magento/adobe-stock-integration/issues/1059)
* [User sees warning when deleting image if it's used on storefront](https://github.com/magento/adobe-stock-integration/issues/1310)
* [User deletes images in bulk from Media Gallery](https://github.com/magento/adobe-stock-integration/issues/461)  
* [User filters images by the area they used in](https://github.com/magento/adobe-stock-integration/issues/1291)
* [User finds image duplicates](https://github.com/magento/adobe-stock-integration/issues/1484)



# Phase 5
## Iteration 1 - Programmatically generate web optimized image rendition based on configuration parameters 
* [User sets the image rendition parameters for all breakpoints](https://github.com/magento/adobe-stock-integration/issues/1287)
* [User inserts image rendition to the content with text area + Insert image button](https://github.com/magento/adobe-stock-integration/issues/1286)
* [User inserts image rendition to the content with TinyMCE](https://github.com/magento/adobe-stock-integration/issues/1289)
* [User inserts image rendition to the content with Page Builder]
## Iteration 2 - Programmatically generate image source set
* [User sets the image rendition parameters separately for each breakpoint](https://github.com/magento/adobe-stock-integration/issues/1290)
* [User inserts image source set to the content with text area + Insert image button]
* [User inserts image source set to the content with TinyMCE]
* [User inserts image source set to the content with Page Builder]
## Iteration 3 - User creates image rendition for individual images and selects a rendition to use on each breakpoint 
* [User creates image renditions for particular image](https://github.com/magento/adobe-stock-integration/issues/894) 
* [User selects image rendition to use in the content](https://github.com/magento/adobe-stock-integration/issues/900)
* [Images are processed and served by external services](https://github.com/magento/adobe-stock-integration/issues/893) 