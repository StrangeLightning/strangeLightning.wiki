Primary API Endpoints
=====

Get user information
---------

Per User:

* `GET /api/users/:userId` returns a user (PROTECTED RESOURCE).

Per Vendor:
* `POST /api/vendors/:userId/:data` should return 200 (PROTECTED RESOURCE).

Per Buyer:
* `POST /api/buyers/:userId/:data` should return 200 (PROTECTED RESOURCE).

Per Amazon:

### Create a fresh Cart
* `POST /api/amazoncarts/create` should return 200 (PROTECTED RESOURCE).
* `{"id" : "AMAZON ID HERE -- CAN GET FROM CATALOG"}`

### Get a Cart
* `POST /api/amazoncarts/get` should return 200 (PROTECTED RESOURCE).
* `{
"CartId" : "CART ID -- CAN GET FROM CREATING A FRESH CART",
"HMAC" : "CART HMAC -- CAN GET FROM CREATING A FRESH CART"
}`

### Modify a Cart
* `POST /api/amazoncarts/modify` should return 200 (PROTECTED RESOURCE).
* `{
"id" : "AMAZON ID HERE -- CAN GET FROM CATALOG", 
"ProductId" : "CART ITEM ID -- CAN GET FROM CREATING A FRESH CART"
"CartId" : "CART ID -- CAN GET FROM CREATING A FRESH CART",
"HMAC" : "CART HMAC -- CAN GET FROM CREATING A FRESH CART",
"Quantity" : "Product quantity after updating (if you ADD 1 to a pre-existing count of 4 it should be 5)" 
}`

### Clear a Cart
* `POST /api/amazoncarts/clear` should return 200 (PROTECTED RESOURCE).
* `{
"CartId" : "CART ID -- CAN GET FROM CREATING A FRESH CART",
"HMAC" : "CART HMAC -- CAN GET FROM CREATING A FRESH CART"
}`