## Story
As a Merchant I want to filter stock images by media type (photos, illustrations) to narrow search result to images that better fit my needs

## Business Value
Better stock image search relevance 
 
## Preconditions 
* Admin User is logged into Admin Panel
* Admin User sees stock images

## Acceptance Criteria
* User opens image grid filtering 
* User sees filter by Subcategory
* User sees the default filter "All" applied. It displays both photos and images in search result
* User sees 2 other filtering options available:
- photos: only photographies are displayed in the image search result
- illustrations: only illustrations are displayed in the image search result
* User selects new value for the filter and applies it
* User sees updated search results with images that match filtering
* User sees image grid filter collapses and selected filter displays 
* If filter returns zero results, user sees the message