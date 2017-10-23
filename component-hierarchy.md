# React Component Hierarchy
## Session
* SessionFormContainer + SessionForm
  * Route: /#/signin and /#/signup
  * State: errors.login
## Listings
* ListingIndexContainer + ListingIndex
  * Route: /#/listings
  * State: listings, users
  * Components: ListingIndexItem
* ListingShowContainer + ListingShow
  * Route: /#/listings/:listingId
## Reviews
* ReviewFormContainer + ReviewForm
  * Route: /#/listings/:listingId and /#/listings/:listingId/new
## NavBar
* NavBar
  * SessionButtonsContainer + SessionButtons