# Routes
## HTML
* GET / StaticPagesController#root
## Frontend Routes
* /login
* /signup
* /listings - listing feed
* /users/:userId - user profile
* /listings/new - create a listing
* /listings/:listingId - listing show (has reviews for this listing)
* /listings/:listingId/reviews/new - write a review

## API Endpoints
### users
* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up
### listings
* GET /api/listings - returns relevant listings (filtered by location/availability/Google Maps search)
* GET /api/listings/:id - returns a listing
* POST /api/listings - creates a new listing
* PATCH /api/listings/:id - edit a listing
* DELETE /api/listings/:id - remove a listing
### reviews
* POST /api/reviews - review a listing
* DELETE /api/reviews - delete review on a listing