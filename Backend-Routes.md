```js
users
   POST /api/users - sign up

session
   POST /api/session - log in
   DELETE /api/session - log out

products
   GET /api/products - for the product search feature
   GET /api/products/:id - returns a product listing

reviews
   POST /api/products/:product_id/reviews - submit a rating and leave a comment
   DELETE /api/products/:product_id/reviews/:id - delete a review left by the user
   PATCH /api/products/:product_id/reviews/:id - edit a review left by the user
   GET /api/products/:product_id/reviews - retrieves - get reviews for a specific product 

tags 
   GET /api/products/tags/{tags.category} - returns products for selected tags

   
