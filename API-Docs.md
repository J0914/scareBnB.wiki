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
  * Method: Post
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