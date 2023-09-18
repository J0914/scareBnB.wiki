## Create a Haunt

Creates an existing haunt.

* Require Authentication: true
* Request
  * Method: Post
  * URL: /haunts
  * Body: 

    ```json
    {
      "name": "a haunt",
      "guests": 4,
      "beds": 3,
      "bedrooms": 2,
      "bathrooms": 2,
      "":
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully created",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't create a Haunt
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Haunt couldn't be created",
      "statusCode": 404
    }
    ```

## Delete a Haunt

Deletes an existing haunt.

* Require Authentication: true
* Require proper authorization: Haunt must belong to the current user
* Request
  * Method: ?
  * URL: ?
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