## Listing of Rest API with access pattern

### User login 
User able to login by request json. The response of api gives back `accessToken` through which any other rest calls are authorized for the user. the `accessToken` will be valid for specified time limit(in seconds) 
 * **url:** /user/login 
 * **method type:** POST 
 * **request body:** JSON format `{emailId: string, password: string}`
 * **success response:** JSON format `{accessToken: string, expiresIn: number}`. `expiresIn` represents "number of seconds remaining for `accessToken` to be expired".
 * **error responses:** following possibilities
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
 * **success response:** JSON format `{accessToken: string, expiresIn: number}`. `expiresIn` represents "number of seconds remaining for `accessToken` to be expired".
 * **error responses:** following possibilities
   * _validation errors_: 
     1. required fields: checks for all fields
     2. incorrect format/pattern: checks all fields
     3. already exists: checks if `emailId` has already been registered 


## API Errors 

#### Validation Errors
The Http status code is 400. 
> validation error format  
[{path: string, error: string}] 


#### Unauthorize Error
The Http status code is 401. with response text - "unauthorized user" without giving any more details.


#### Locked Error
The Http status code is 423. without any response text.

