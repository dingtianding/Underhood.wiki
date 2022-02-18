# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
### `users`
* `POST` `/api/users` - users can sign up for an account
* `PATCH` `/api/users/:id` - users can edit their account information
* `DELETE` `/api/users/:id` - users can delete their account

### `session`
* `POST` `/api/session` - users can log in
* `DELETE` `/api/session` - users can log out

### `investments`
* `GET` `/api/investments` - users can search for list of investments
* `GET` `/api/investments/:id` - users can view a specific coin

### `order`
* `POST` `api/order` - users can buy investments
* `DELETE` `api/order/:id` - users can sell investments

### `portfolio`
* `GET` `/api/portfolio/:id` - users can view their portfolio

### `watch`
* `POST` `api/watch` - users can add investments to watchlist
* `DELETE` `api/watch/:id` - users can remove investments from watchlist

### `watchlist`
* `GET` `/api/watchlist` - users can view their watchlist

### `transfer`
* `POST` `/api/transfer` - users can transfer funds into their account