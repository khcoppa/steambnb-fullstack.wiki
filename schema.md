# Database Schema
### users
* id :integer
* email
* password_digest
* session_token
* img_url
* booked_listing_ids: array
### listings
* id :integer
* title
* host_id :integer
* image_url
* price :integer
* location
* guests :integer
* bedrooms :integer
* beds :integer
* bath :integer
### reviews
* id :integer
* title
* body
* rating :integer
* author_id :integer  // foreign key to users
* listing_id :integer // foreign key to listings
### bookings
* listing_id :integer // foreign key to listings
* booker_id :integer  // foreign key to users
* start_date :date
* end_date :date