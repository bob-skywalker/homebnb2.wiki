# API Endpoints

# HTML
`GET /` - `StaticPagesController#root`


# API EndPoints

`users`
* `GET /api/users/:id` - user profile
* `POST /api/users` -sign up
* `PATCH /api/users/:id` - change password, change profile pic etc
* `DELETE /api/users/:id` - delete account


`session`
* `POST /api/session` - log in
* `DELETE /api/session` -log out

`booking`
* `POST /api/bookings` -make a reservation for booking
* `GET /api/bookings/:id` -show the specific booking info
* `POST /api/bookings/:id` -edit a booking
* `DELETE /api/bookings/:id` -cancel a booking 

`comments`
* `POST /api/comments` - post all comments for the listing 
* `GET /api/comments/:id` -show a comment for the listing
* `POST /api/comments/:id` - post a comment for the listing 
* `DELETE /api/comments/:id` -delete your comment for the listing 

`listings`
* `GET /api/listings` - returns all listings index page
* `GET /api/listings/:id` - return a specific listing 
* `POST /api/listings/:id` - make a listing 
* `DELETE /api/listings/:id` - delete a listing
