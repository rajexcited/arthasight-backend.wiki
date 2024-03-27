

## Rest API with access pattern

### User login 
User able to login by request json. The response of api gives back `accessToken` through which any other rest calls are authorized for the user. the `accessToken` will be valid for specified time limit(in seconds) 
 * **url:** /user/login 
 * **method type:** POST 
 * **request body:** JSON format `{emailId: string, password: string}`
 * **secure type:** public (not protected) api. 
 * **success response:** The Http status code is 200. JSON format `{accessToken: string, expiresIn: number}`. `expiresIn` represents "number of seconds remaining for `accessToken` to be expired".
 * **error responses:** following possibilities
   * _api gateway errors_: UserLoginModel is configured to validate request body by apigateway
   * _validation errors_: 
     1. required fields: checks all fields 
     2. incorrect format/pattern: checks all fields 
   * _unauthorize error_: if `emailId` and `password` combination not matching with any registered app user
   * _locked error_: if user gets unauthorized error multiple times for specific time limit, lock error will be generated regardless request. try to block session to avoid any resource utilization on server.

### User signup 
User able to signup by request json. The response of api gives back `accessToken` through which any other rest calls are authorized for the user similar to login api. The `accessToken` will be valid for specified time limit(in seconds). 

During signup process, system will create user and configure for default values.
 * **url:** /user/signup 
 * **method type:** POST 
 * **request body:** JSON format `{emailId: string, password: string, firstName: string, lastName: string}`
 * **secure type:** public (not protected) api
 * **success response:** The Http status code is 201. JSON format `{accessToken: string, expiresIn: number}`. `expiresIn` represents "number of seconds remaining for `accessToken` to be expired".
 * **error responses:** following possibilities
   * _api gateway errors_: UserLoginModel is configured to validate request body by apigateway
   * _validation errors_: 
     1. required fields: checks for all fields
     2. incorrect format/pattern: checks all fields
     3. already exists: checks if `emailId` has already been registered 

### User logout 
User able to logout. if authorized, it will give sucess empty response. 

 * **url:** /user/logout 
 * **method type:** POST 
 * **request body:** None
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 204, because it doesn't have any response text
 * **error responses:** following possibilities
   * _unauthorize error_: if `accessToken` is not valid  

### User renew token 
User able to refresh accessToken to extend time to access apis. The response of api gives back `accessToken` through which any other rest calls are authorized for the user. the `accessToken` will be valid for specified time limit(in seconds) 
 * **url:** /user/refresh 
 * **method type:** POST 
 * **request body:** None
 * **secure type:** protected api. 
 * **success response:** The Http status code is 200. JSON format `{accessToken: string, expiresIn: number}`. `expiresIn` represents "number of seconds remaining for `accessToken` to be expired".
 * **error responses:** following possibilities
   * _unauthorize error_: if `emailId` and `password` combination not matching with any registered app user

### Retrieve User details 
User able to get details by user id. The `accessToken` in header needs to be authenticated, if authorized, provides user details. 

 * **url:** /user/details  
 * **method type:** GET 
 * **request body:** None
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 200. JSON format `{emailId: string, firstName: number, lastName: string}`. 
 * **error responses:** following possibilities
   * _validation errors_: 
     1. required fields: `userId`, if authorized, userId will be retrieved through accessToken header
   * _unauthorize error_: if `accessToken` is not valid

### Update User details 
User able to update details by user id. The `accessToken` in header needs to be authenticated, if authorized, updates user's details. this api supports either password update or name update.

 * **url:** /user/details  
 * **method type:** PUT 
 * **request body:** JSON format `{password: string, newPassword: string, firstName: string, lastName: string}`
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 204. because it doesn't have any response text.
 * **error responses:** following possibilities
   * _validation errors_: 
     1. required fields: `userId`; if `password` exists, `newPassowrd` must be given, otherwise optional. if password is not in request, check for firstName and lastName fields.
   * _unauthorize error_: if `accessToken` is not valid


## API Errors 

#### Validation Errors
The Http status code is 400. 
> validation error format  
[{path: string, error: string}] 


#### Unauthorize Error
The Http status code is 401. with response text - "unauthorized user" without giving any more details.


#### Locked Error
The Http status code is 423. without any response text.

#### Unknown Error
The Http status code is 500. when system doesn't recognize the error.

