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
      "message": "Successfully recieved haunts",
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