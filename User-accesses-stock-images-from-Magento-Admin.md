## Story

As a *Merchant*, I want to access and browse Adobe stock images inside Magento Admin Panel through the fully integrated business friendly user interface. Images include photos and illustrations.

## Business Value

no need to switch between different systems (Adobe Stock and Magento) to access stock images
## Preconditions 
* User logged into Magento Admin Panel 
* Adobe Stock API credentials are stored in Magento.

## Acceptance Criteria

* Admin user access stock images from Magento Media Gallery. If API credentials are missing, user can't access stock images. 
* Admin user sees the most recent stock images
* Admin user sees 32 images per page
* Admin user uses pagination to see the next/previous page

![Image grid](images/image-grid.jpg)