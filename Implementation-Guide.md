# Authentication 
* `API Key` for search and preview download
* `oAuth2` for access to the licensed content

# Backend Endpoints

* Server to server image upload
It should be possible to upload an image from the URL (that's how's preview working)

* Upload image from base64 encoded string
Provide the ability to upload an image from base64 encoded string (licensed image upload)

# Configuration 
* `x-api-key` - required field for any request (can be obtained from the Adobe integration configuration)
* `x-Product` - can be obtained from the Adobe integration configuration (integration name)
* `image width` and `image height` - can be changed to optimize files size

# Storage
Consider storing as much info as we can to simplify further features development.
* `stock id` - for replace image feature
* `title` - can be used for the image alt attribute
* `category id` and `category name` to search similar images
