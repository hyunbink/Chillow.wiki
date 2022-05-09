# HTML

* `GET / StaticPagesController#root`

# API Endpoints

## `users`

* `POST /api/users` - sign up

## `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `listings`

* `GET /api/listings` - returns relevant listings (filtered by data/params)
* `GET /api/listings/:id` - returns listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edit a listing
* `DELETE /api/listings/:id` - remove a listing

## `favorites`

* `POST /api/homes/:listings_id/saves` - favorite a listing
* `DELETE /api/homes/:listings_id/saves` - un-favorite a listing