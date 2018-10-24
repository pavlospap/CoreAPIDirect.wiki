* [Supported methods](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#supported-methods)
  * [GET](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#get)
  * [POST](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#post)
  * [PUT](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#put)
  * [PATCH](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#patch)
  * [DELETE](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#delete)
## Supported methods
The library's controllers support, out of the box, the following HTTP methods:
#### GET
* Get all the resources:

  *https://www.example.com/api/schools*

  *Returns:*

  * ```404 Not Found``` if the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```200 OK``` with a payload, when the request was successful.
* Get a specific resource:

  *https://www.example.com/api/schools/1*

  *Returns:*

  * ```404 Not Found``` if the resource was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```200 OK``` with a payload, when the request was successful.
* Get a list of specific resources:

  *https://www.example.com/api/schools/batch/(1,2,3)*

  *Returns:*

  * ```404 Not Found``` if one of the resources was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```200 OK``` with a payload, when the request was successful.
#### POST
* Post one resource:

  *https://www.example.com/api/schools*

  An example of the request's body would be:
  ```json
  {
     "name":"Coronado High School",
     "yearOfEstablishment": 2001
  }
  ```
  *Returns:*

  * ```404 Not Found``` if the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) has returned errors.
  * ```422 Unprocessable Entity``` if the model is invalid or missing from the request's body.
  * ```201 Created``` with a payload, when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).
* Post a list of resources:

  *https://www.example.com/api/schools/batch*

  An example of the request's body would be:
  ```json
  [
     {
        "name":"Coronado High School",
        "yearOfEstablishment": 2001
     },
     {
        "name":"John Jay High School",
        "yearOfEstablishment": 1956
     },
     {
        "name":"Palo Alto High School",
        "yearOfEstablishment": 1898
     }
  ]
  ```
  *Returns:*

  * ```404 Not Found``` if the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) has returned errors.
  * ```422 Unprocessable Entity``` if any of the models are invalid or the models are missing from the request's body.
  * ```201 Created``` with a payload, when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).
#### PUT
* Update one resource:

  *https://www.example.com/api/schools/1*

  An example of the request's body would be:
  ```json
  {
     "name":"Coronado High School",
     "yearOfEstablishment": 2001
  }
  ```
  *Returns:*

  * ```404 Not Found``` if the resource was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```422 Unprocessable Entity``` if the model is invalid or missing from the request's body.
  * ```204 No Content``` when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).
* Update a list of resources:

  *https://www.example.com/api/schools/batch/(1,2,3)*

  An example of the request's body would be:
  ```json
  [
     {
        "name":"Coronado High School",
        "yearOfEstablishment": 2001
     },
     {
        "name":"John Jay High School",
        "yearOfEstablishment": 1956
     },
     {
        "name":"Palo Alto High School",
        "yearOfEstablishment": 1898
     }
  ]
  ```
  >*The models in the request body must be in the corresponding order of their IDs in the URL.*

  *Returns:*

  * ```404 Not Found``` if one of the resources was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```422 Unprocessable Entity``` if any of the models are invalid or the models are missing from the request's body.
  * ```204 No Content``` when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).
#### PATCH
* Update one resource:

  *https://www.example.com/api/schools/1*

  An example of the request's body would be:
  ```json
  [
     {
        "op": "replace",
        "path": "/name",
        "value": "Coronado High School"
     }
  ]
  ```
  *Returns:*

  * ```404 Not Found``` if the resource was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```422 Unprocessable Entity``` if the patch document is invalid or missing from the request's body.
  * ```204 No Content``` when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).
#### DELETE
* Delete one resource:

  *https://www.example.com/api/schools/1*

  *Returns:*

  * ```404 Not Found``` if the resource was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```204 No Content``` when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).
* Delete a list of resources:

  *https://www.example.com/api/schools/batch/(1,2,3)*

  *Returns:*

  * ```404 Not Found``` if one of the resources was not found, or the [route validation](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) is active and has returned errors.
  * ```204 No Content``` when the request was successful.
  * ```500 Internal Server Error``` if saving changes has failed.
  * Any status code that was returned by the [Flow](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow).