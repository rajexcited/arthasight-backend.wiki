# Common Api Responses

## Api Responses supported  

 |Code|description|
 |--|--|
 |200|Success with json content|
 |204|Success without any content|
 |400|Validation Errors with json content|
 |404|Not Found|
 |403|Forbidden|
 |401|Unauthorized|
 |423|Account Locked|
 |500|Unknown Error|

`TBD` - error response if content type does not match

### Details on response
#### 200 - Success
When api call is successful. json schema varies by api call
#### 204 - Success
When api call is successful. there is no content for response.
#### 400 - Validation Errors
api error schema
```
 {
   message:  <validation error message>
   path: <fieldName for which validation error occur>
 }
```
When apigateway validation error occurs, error response is having following schema  
```
{
   Message: string
}
```
Examples, 
* required fields are missing 
* pattern of value is not correct 
* unexpected value 
#### 403 - Forbidden
If user is not permitted to access this api
Examples,
* access token expired
* access token is invalid
* user is not allowed to access the api resource
#### 404 - Not Found  
If api resource / path is not found.  
Examples,
* api resource is not available
* api resource is not configured
#### 401 - Unauthorized
If user is not permitted to access this api
Examples,
* emailId through which user is trying to login, is not found in system/DB
* user is trying to access resource which does not belong to ownself. cross user access
#### 423 - Locked Error
Examples,
* `TBD` _locked error_: if user gets unauthorized error multiple times for specific time limit, lock error will be generated regardless request. try to block session to avoid any resource utilization on server.
#### 500 - Unknown
if unexpected error occurs. 
Examples,
* request gets timeout.
* unable to catch the error
* unexpected error
