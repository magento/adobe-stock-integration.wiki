## Story
As a Merchant I want to filter stock images to exclude premium content and narrow search result to images that better fit my needs

## Business Value
Better stock image search relevance 
 
## Preconditions 
* Admin User is logged into Admin Panel
* Admin User sees stock images

## Acceptance Criteria
* User opens image grid filtering 
* User sees filter by Price
* User sees the default filter "All" applied. It doesn't filter search result
* User sees other filtering options available:
* * standard
* * premium
* User selects new value for the filter and applies it
* User sees updated search results with images that match filtering
* User sees image grid filter collapses and selected filter displays 
* If filter returns zero results, user sees the message