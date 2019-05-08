## Story
As a Merchant I want to search stock images by keywords inside Magento Admin Panel. 

## Business Value
no need to switch between systems (Stock and Magento) to find relevant stock images

## Preconditions 
Admin User is logged into Admin Panel
Admin User accessed stock images inside Media Gallery

## Acceptance Criteria
* User inserts search phrase, confirms the input and sees images updated with the search result
* If search returns no images matching search phrase, user sees the message
* User sees total number of images matching search criteria and number of images on the page
* User sees up to 32 images on the page
* User can use pagination to get to next/previous page
* If Adobe Stock server is not responding, user sees timeout message 
![Search started](images/search-start.jpg)
*Search started*

![Search results](images/search-results.jpg)
*Search results*

![Search no results](images/search-no-results.jpg)
*Search no results*