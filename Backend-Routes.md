# Backend Routes
## HTML 
 - `GET /` `StaticPagesCotroller#root`

## API Endpoints

### `users`
- `GET /api/users/:id` - returns details of a single user, their bookings, and their owned listings, and the reviews they've left
- `POST /api/users` - sign up a new user 

##

### `session`
- `GET /api/session` - check if user logged in
- `POST /api/session` - sign user in
- `DELETE api/session` - log out user

##

### `listings`
- `GET /api/listings` - custom route returns listings filtered by search
- `GET /api/listings/:id` - returns listing and reviews
- `POST /api/listings` - create a listing
- `PATCH /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - delete a listing

##

### `bookings`
- `POST /api/bookings` - make a booking from the listing page
- `GET /api/booking/:id` - show individual booking
- `DELETE /api/bookings/:id` - cancel bookings 

## 

### ```reviews```
- ```POST /api/reviews``` - create review
- ```PATCH /api/reviews/:id``` - update review
- ```DELETE /api/reviews/:id``` - delete review