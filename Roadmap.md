## MVP - Prototype of marketplace

- [x] Database schemas created
- [x] Idea of how to show products in 3D environment
     * 20 3D models in mesh environment
- [x] Know where to get product images and information 
     * Get products from Amazon Product Advertising API [(Node.js API)](https://github.com/dmcquay/node-apac) 
- [x] Name found
     * Sphereable
- [x] Style Guide, Contributions, and Readme
- [x] Login and signup via Facebook working
- [x] Have all webpages designed, edited, and running
- [x] App deployed to AWS
- [x] MVP sent to Facebook for Open Graph application

## MVP+1 (Monday, February 23)

### Three.js
- [x] Basic lighting, shadow, and camera set up
- [x] Basic 3D objects
- [x] Link environment to website
- [x] 3D objects to embed IDs, so we can link to Amazon products later
- [x] Have surrounding environment

### MongoDB
- [x] Store from Amazon Product API to MongoDB
- [x] Schedule jobs to store from Amazon Product API to MongoDB

### Search
- [x] Store from MongoDB to CloudSearch
- [x] Schedule jobs to store from MongoDB to CloudSearch

### ProductAPP
- [x] Setup basic cloud server for the ProductAPP
- [x] Integrate with the same MongoDB instance as the MainAPP

### Data
- [x] Poll Amazon API for most related items and store them in MongoDB

### Testing
- [x] Tests implemented for the shopping cart 

## MVP+2 - 3D world linked to Amazon (Monday, March 2)

- [x] Group aim for better documentation

### Dev ops
- [x] Ability to filter products
- [x] Faceting (filter by price, category, or color)
- [x] Sorting
- [x] Paging

### Three.js
- [x] On object click, open a sliding in 'div'
- [x] Scene populated with 3D models
- [x] Water landscape with environment
