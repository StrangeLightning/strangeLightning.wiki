## Primary API Endpoints

### Get user information

Per User

* `GET /api/users/:userId` returns a user - _Protected resource_

Per Buyer
* `POST /api/buyers/:userId/:data` should return 200 - _Protected resource_

Per Amazon:

### Create a fresh Cart
* `POST /api/amazoncarts/create` should return 200 - _Protected resource_
* `{"id" : "Amazon ID for the catalog - Can get from catalog"}`
   Returns : CartID, HMAC, (local)CartItemId
### Get a Cart
* `POST /api/amazoncarts/get` should return 200 - _Protected resource_
* `{
"CartId" : "Cart ID - Can get from creating a fresh cart",
"HMAC" : "Cart HMAC - Can get from creating a fresh cart"
}`

### Modify a Cart
* `POST /api/amazoncarts/modify` should return 200 - _Protected resource_
* `{
"id" : "Amazon ID here - Can get from catalog", 
"ProductId" : "Cart item ID - Can get from creating a fresh cart"
"CartId" : "Cart ID- Can get from creating a fresh cart",
"HMAC" : "Cart HMAC - Can get from creating a fresh cart",
"Quantity" : "Product quantity after updating (if you add 1 to a pre-existing count of 4 it should be 5)" 
}`

### Clear a Cart
* `POST /api/amazoncarts/clear` should return 200 - _Protected resource_
* `{
"CartId" : "Cart ID - Can get from creating a fresh cart",
"HMAC" : "Cart HMAC - Can get from creating a fresh cart"
}`

###Per Moongose###
### Create Cart###
PUT /api/cart/name/:username
[{'name' : 'nameOfProd', 'price' : 'priceOfProd'},..]
###Update Cart###
POST /api/cart/name/:username
[{'name' : 'nameOfProd', 'price' : 'priceOfProd'},..]
### Get a Cart###
GET /api/cart/name/:username
###Clear a Cart###
DELETE /api/cart/name/:username
