## Story

As a Developer, I want a configurable and extendable grid component that allows to display images using masonry layout in a responsive grid, so that I can use it in Magento extensions or core functionality

## Business Value

unified admin user experience, reduce code duplication, save time on development by reusing existing grid components in Magento UI library

## Acceptance Criteria

* Masonry grid component displays images and attributes associated with them. Some examples of successful: implementation: 
  * [Responsive grid prototype](https://codepen.io/belbiy/full/gJYwjv)
  * [Building the Image Grid from Google Photos](https://medium.com/@danrschlosser/building-the-image-grid-from-google-photos-6a09e193c74a)
  * [Building the Google Photos Web UI](https://medium.com/google-design/google-photos-45b714dfbed1)

* Responsiveness achieved by resizing images and wrapping them. Space between images always remains the same.
  * Default Space between images - `20px` (UI component configuration)
  * Default maximum image height - `240px` (UI component configuration)
* Grid supports pagination
* Grid saves its state during user session


* 3d party developer can extend grid component with the following:
  * show image attributes on user action
  * display selected attributes on top of the image (overlay)
  * add call to action buttons on top of the images (overlay)

![Image grid](images/image-grid.jpg)