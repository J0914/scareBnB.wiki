## Create a Haunt

Creates an existing haunt.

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
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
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
      "message": "Haunt couldn't be created",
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