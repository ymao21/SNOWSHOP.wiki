### API Routes Summary

**FRONTEND**

**Products**

* As a user, I can view the products available.   
(URL: GET /products) 
* As a user, I can view each available product
(URL: GET /products/:productId) 
* As a logged-in user, I can add new postings for my product
(URL: POST /products) 
* As a logged-in user, I can edit my posting for my product
(URL: PUT /products/:productId) 
* As a logged-in user, I can delete my posting for my product
(URL: DELETE /products/:productId) 

**Reviews/comments**

* As a user, I can view reviews
(URL: GET /product/:productId/reviews)
* As a logged-in user, I can add reviews/comments
(URL: POST /product/:productId/reviews)
* As a logged-in user, I can edit my reviews/comments
(URL: PUT /product/:productId/reviews/:reviewId)
* As a logged-in user, I can delete my reviews/comments
(URL: DELETE /reviews/:reviewId)

**Cart**

* As a user, I can view my cart
(URL: GET /cart)
* As a user, I can add products to my cart
(URL: POST /cart)
* As a user, I can edit the number of products in my cart
(URL: PUT /cart/:productId)
* As a user, I can delete products from my cart
(URL: DELETE /cart/:productId)

**Search/Querying products**
* As a user, I can filter to see products
(URL: GET /product?type=type/color=color/category=category)

**BACKEND**


**Products**

* GET /api/product
* GET /api/product/:productId 
* POST /api/product 
* PUT /api/product/:productId 
* DELETE /api/product/:productId 

**Reviews/comments**

* GET /api/product/:productId/reviews
* POST /api/product/:productId/reviews
* PUT /api/product/:productId/reviews/:reviewId
* DELETE /api/reviews/:reviewId

**Cart**

* GET /api/cart
* POST /api/cart
* PUT /api/cart/:productId
* DELETE /api/cart/:productId

**Search/Querying products**

* GET /api/product?type=type/color=color/category=category

Images
* Same as reviews/comments since they will be displayed on the same page

### API Routes Details

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```
### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```
### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: get
  * URL: /api/session
  * Body: none

* Successful Response when there is a logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "userName": "JohnSmith123",
        "password": "password",
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "about": "snowboarder for 5 years",

      }
    }
    ```
* Successful Response when there is no logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```
### Log In as a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: post
  * URL: /api/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "password"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "userName": "JohnSmith123",
        "password": "password",
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "about": "snowboarder for 5 years",
      }
    }
    ```
* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```
* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```
### Log In as a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: post
  * URL: /api/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "userName": "JohnSmith123",
        "password": "password",
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "about": "snowboarder for 5 years",
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: post
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
      "about": "snowboarder for 5 years"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
      "about": "snowboarder for 5 years"
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
### Products
### Get all products owned by the Current User
Returns all the products owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: get
  * URL: /api/products
  * Body: none
* Require Authentication: true
* Request
  * Method: get
  * URL: /api/products
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 1,
          "name": "Women's Burton Yeasayer Flat Top Snowboard",
          "price": 499.95,
          "type": "snowboard",
          "color": "pink",
          "category": "women",
          "description": "Twin shape is perfectly symmetrical for a balanced ride so you can spin and stomp with outstanding stability whether you're riding regular or switch",
          "previewImageUrl": "image URL",
          "userId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
### Get details of a product from an id
Returns the details of a product specified by its id.

* Require Authentication: false
* Request
  * Method: get
  * URL: /api/products/:productId
  * Body: none

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found"
    }
    ```
### Create a product

Creates and returns a new product.

* Require Authentication: true
* Request
  * Method: post
  * URL: /api/product
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "id": 1,
      "name": "Women's Burton Yeasayer Flat Top Snowboard",
      "price": 499.95,
      "type": "snowboard",
      "color": "pink",
      "category": "women",
      "description": "Twin shape is perfectly symmetrical for a balanced ride so you can spin and stomp with outstanding stability whether you're riding regular or switch",
      "previewImageUrl": "image URL",
      "userId": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
   ```
* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
      "name": "name must be less than 50 characters",
      "price": "price is required",
      "type": "type is required",
      "color": "Color is required",
      "category": "category is required",
      "description": "Description is required",
      "previewImageUrl": "image is required",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      }
    }
    ```
### Edit a product

Updates and returns an existing product.

* Require Authentication: true
* Require proper authorization: the product must belong to the current user
* Request
  * Method: put
  * URL: /api/product/:productId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Women's Burton Yeasayer Flat Top Snowboard",
      "price": 499.95,
      "type": "snowboard",
      "color": "pink",
      "category": "women",
      "description": "Twin shape is perfectly symmetrical for a balanced ride so you can spin and stomp with outstanding stability whether you're riding regular or switch",
      "previewImageUrl": "image URL",
      "userId": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```
* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
      "name": "name must be less than 50 characters",
      "price": "price is required",
      "type": "type is required",
      "color": "Color is required",
      "category": "category is required",
      "description": "Description is required",
      "previewImageUrl": "image is required",
      "userId": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      }
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found"
    }
    ```
### Delete a Product

Deletes an existing product.

* Require Authentication: true
* Require proper authorization: the product must belong to the current user
* Request
  * Method: delete
  * URL: /api/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "product couldn't be found"
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* Require Authentication: true
* Request
  * Method: get
  * URL: /api/product/:productId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "body": "This was an awesome product!",
          "rating": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "product": {
            "id": 1,
            "rating": 4.5,
            "name": "Women's Burton Yeasayer Flat Top Snowboard",
            "price": 499.95,
             "type": "snowboard",
            "color": "pink",
            "category": "women",
            "description": "Twin shape is perfectly symmetrical for a balanced ride so you can spin and stomp with outstanding stability whether you're riding regular or switch",
          },
          "ReviewImages": [
            {
              "id": 1,
              "URL": "image URL"
            }
          ]
        }
      ]
    }
    ```
### Create a Review for a product based on the product's id

Create and return a new review for a product specified by id.

* Require Authentication: true
* Request
  * Method: create
  * URL: /api/product/:productId/reviews/:reviewId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome product!",
      "rating": 5,
    }
    ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 1,
      "review": "This was an awesome product!",
      "rating": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "review": "Review text is required",
        "rating": "rating must be an integer from 1 to 5",
      }
    }
   ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "product couldn't be found"
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: The review must belong to the current user
* Request
  * Method: delete
  * URL: /api/product:productId/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found"
    }
    ```
### Add a product to the cart based on the product's id

add to the cart from a product specified by id.

* Require Authentication: false
* Request
  * Method: post
  * URL: /api/cart
  * Body:

    ```json
    {
      "quantity": 2,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "userId": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "quantity": "Quantity cannot be empty"
      }
    }
    ```
### Delete from the cart

Delete an existing product from cart

* Require Authentication: false
* Request
  * Method: Delete
  * URL: /api/cart/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "product couldn't be found"
    }