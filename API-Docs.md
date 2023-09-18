# Haunts

## View all Haunts

Fetches all existing haunts.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /haunts
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find Haunts
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunts couldn't be found",
      "statusCode": 404
    }
    ```

## View a Haunt

Fetches an existing haunt.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /haunts/:id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find Haunt with specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt with id ${id} couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Haunt

Creates a new haunt.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /haunts
  * Body: 

    ```json
    {
      "hostId": 43,
      "title": "a haunt",
      "description": "This place is so spooky. We have a minimum of 10 ghosts that regularly haunt the property.",
      "street": "123 scary ln",
      "city": "Palmer",
      "State": "Alaska",
      "zip_code": 99645,
      "max_guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    // returns created information including images and amenities eager loaded.
    {
      "id": 234,
      "hostId": 43,
      "title": "a haunt",
      "description": "This place is so spooky. We have a minimum of 10 ghosts that regularly haunt the property.",
      "street": "123 scary ln",
      "city": "Palmer",
      "State": "Alaska",
      "zip_code": 99645,
      "max_guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
      "images": [all images uploaded for haunt here],
      "amenities": [all amenities selected for haunt here]
    }
    ```

* Error response: Couldn't create a Haunt
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt couldn't be created, please check your inputs",
      "statusCode": 409
    }
    ```

## Edit a Haunt

Edits an existing haunt.

* Require Authentication: true
* Require proper authorization: Haunt must belong to the current user
* Request
  * Method: PUT
  * URL: /haunts/:id
  * Body: 

    ```json
    // can include one or more of the following key-value pairs to be updated. Does not need all.
    {
      "hostId": 43,
      "title": "a haunt",
      "description": "This place is so spooky. We have a minimum of 10 ghosts that regularly haunt the property.",
      "street": "123 scary ln",
      "city": "Palmer",
      "State": "Alaska",
      "zip_code": 99645,
      "max_guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    // returns updated information including images and amenities eager loaded.
    {
      "id": 234,
      "hostId": 43,
      "title": "a haunt",
      "description": "This place is so spooky. We have a minimum of 10 ghosts that regularly haunt the property.",
      "street": "123 scary ln",
      "city": "Palmer",
      "State": "Alaska",
      "zip_code": 99645,
      "max_guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
      "images": [all images uploaded for haunt here],
      "amenities": [all amenities selected for haunt here]
    }
    ```

* Error response: Couldn't edit this Haunt 
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt couldn't be edited, please check your input",
      "statusCode": 409
    }
    ```

## Delete a Haunt

Deletes an existing haunt.

* Require Authentication: true
* Require proper authorization: Haunt must belong to the current user
* Request
  * Method: DELETE
  * URL: /haunts/:id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find a Haunt with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt couldn't be found",
      "statusCode": 404
    }
    ```

# Bookings

## View all bookings

Fetches a list of the current user's bookings.

* Require Authentication: true
* Require proper authorization: Bookings must belong to the current user
* Request
  * Method: GET
  * URL: /bookings/:userId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find bookings for this user
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bookings for ${user.name} couldn't be found",
      "statusCode": 404
    }
    ```

## View a booking

Fetches a booking for the current user.

* Require Authentication: true
* Require proper authorization: Booking must belong to the current user
* Request
  * Method: GET
  * URL: /bookings/:userId/:bookingId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find this booking
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Booking couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Booking

Creates a new Booking.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /bookings/:userId
  * Body: 

    ```json
    {
      "hauntId": 345,
      "userId": 32,
      "first_name": "Jane",
      "email": "janedoe@gmail.com",
      "check_in": "09/18/2023",
      "check_out": "09/25/2023",
      "num_guests": 3,
      "message": "I'm so excited to stay, please update me on any information I need before arriving."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 32432,
      "hauntId": 345,
      "userId": 32,
      "first_name": "Jane",
      "email": "janedoe@gmail.com",
      "check_in": "09/18/2023",
      "check_out": "09/25/2023",
      "num_guests": 3,
      "message": "I'm so excited to stay, please update me on any information I need before arriving."
    }
    ```

* Error response: Couldn't create Booking
  * Status Code: 409
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Booking couldn't be created, please check your inputs",
      "statusCode": 409
    }
    ```

## Delete a Booking

Deletes an existing Booking.

* Require Authentication: true
* Require proper authorization: Booking must belong to the current user
* Request
  * Method: POST
  * URL: /bookings/:userId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successful",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't create a Booking
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Booking couldn't be found",
      "statusCode": 404
    }
    ```