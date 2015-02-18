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
* `POST /api/amazoncarts/create` should return 200 (PROTECTED RESOURCE).
* `{"id": "AMAZON ID HERE -- CAN GET FROM CATALOG"}