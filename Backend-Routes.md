```js
users
   POST /api/users - sign up
session
   POST /api/session - log in
   DELETE /api/session - log out
products
   GET /api/products - for the product search feature
   GET /api/products/:id - returns a product listing
   POST /api/products - creates a product listing
   PATCH /api/products/:id - edit a product listing
   DELETE /api/products/:id - delete a product listing
reviews
   POST /api/users/:product_id/reviews - submit a rating and leave a comment
   DELETE /api/users/:product_id/reviews/:id - delete a review left by the user
   PATCH /api/users/:product_id/reviews/: