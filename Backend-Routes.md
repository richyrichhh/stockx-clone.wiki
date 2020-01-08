### `session`
+ `POST /api/session` - login route
+ `DELETE /api/session` - logout route

### `users`
+ `POST /api/users` - route for creating new users
+ `GET /api/users/:id` - route for fetching user profile
+ `PATCH /api/users/:id` - route for editing/updating user information
+ `DELETE /api/users/:id` - route for deleting users, will probably not be in production

### `products`
+ `GET /api/products` - route for product index page
+ `POST /api/products` - route for adding new products
+ `GET /api/products/:id` - route for fetching product information
+ `PATCH /api/products/:id` - route for updating product information

### `sales`
+ `GET /api/products/:product_id/sales` - route for fetching all sales of a product
+ `POST /api/products/:product_id/sales` - route for adding a sale of a product
+ `GET /api/sales/:id/` - route for fetching specific sale info
+ `PATCH /api/sales/:id/` - route for updating sale (for refunds and such)

### `orders`
+ `GET /api/users/:current_user.id/orders` - route for fetching all orders current user is involved in
+ `POST /api/orders/` - route for creating new orders
+ `GET /api/orders/:id` - route for fetching specific order information
+ `PATCH /api/orders/:id` - route for updating order information or status

### `listings`
+ `GET /api/products/:product_id/listings` - route for fetching all listings of a product
+ `PATCH /api/products/:product_id/listings/:listing_id` - route for updating a listing
+ `DELETE /api/listings/:listing_id` - route for removing a listing

### `portfolio`
+ `GET /api/users/:user_id/portfolio` - route for fetching user's portfolio
+ `POST /api/users/:user_id/portfolio` - route for adding items to user's portfolio
+ `DELETE /api/portfolio/:id` - route for deleting items from user's portfolio
-------
+ Maybe won't use these:
+ `GET /api/users/:user_id/history` - route for fetching user's past portfolio values
+ `POST /api/users/:user_id/history` - route for adding new price data for user's portfolio

### `watches`
+ `GET /api/users/:user_id/watches` - route for fetching user's watch list
+ `POST /api/users/:user_id/watches` - route for adding items to user's watch list
+ `DELETE /api/watches/:id` - route for removing items from user's watch list