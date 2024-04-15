# Rest API with access pattern

1. [POST: /user/login](#post-userlogin)
2. [POST: /user/signup](#post-usersignup)
3. [POST: /user/logout](#post-userlogout)
4. [POST: /user/refresh](#post-userrefresh)
5. [GET: /user/details](#get-userdetails)
6. [POST: /user/details](#post-userdetails)

***
## POST: /user/login  
api call to login to system.
### Body
```
Schema
 {
   "emailId": string;
   "password": string;
 }
```
### Authentication
unprotected / public - no auth is required
### Responses
Other than the common [RestApi Responses](https://github.com/rajexcited/personal-finance-backend-aws/wiki/Restapi-responses) listed in link, following specific examples and details on login api 
#### 200 - Success
```
Schema
 {
   "accessToken": <signed bearer token>,
   "expiresIn": <number of seconds till token is valid>
 }
```
#### 400 - Validation Errors
#### 401 - Unauthorized
Examples,
* emailId and password through which user is trying to login, is not found in system / DB
#### 500 - Unknown
Examples,
* `TBD` _locked error_: if user gets unauthorized error multiple times for specific time limit, lock error will be generated regardless request. try to block session to avoid any resource utilization on server.

## POST: /user/signup  
api call to register new user to system. along with this, all default configurations are created as signup steps.
### Body
```
Schema
 {
   "firstName": string;
   "lastName": string;
   "emailId": string;
   "password": string;
   "countryCode": string;
 }
```
### Authentication
unprotected / public - no auth is required
### Responses
#### 200 - Success
When user registration is successful. 
```
Schema
 {
   "accessToken": <signed bearer token>,
   "expiresIn": <number of seconds till token is valid>
 }
```
#### 400 - Validation Errors
Examples,
 * if `emailId` has already been registered 
#### 500 - Unknown

## POST: /user/logout  
api call to logout user from session. this will invalidate the session and bearer token.  
### Body
Empty
### Authentication
protected - authorization bearer token is required in request header
### Responses
#### 204 - Success
No content
#### 403 - Forbidden
#### 500 - Unknown

## POST: /user/refresh  
api call to refresh the `access token` to extend the session.   
### Body
Empty
### Authentication
protected - authorization bearer token is required in request header
### Responses
#### 200 - Success
```
Schema
 {
   "accessToken": <signed bearer token>,
   "expiresIn": <number of seconds till token is valid>
 }
```
#### 403 - Forbidden
#### 500 - Unknown

## GET: /user/details  
api call to get user details.  
### Body
Empty
### Authentication
protected - authorization bearer token is required in request header
### Responses
#### 200 - Success
```
Schema
 {
   emailId: string;
   firstName: string;
   lastName: string;
 }
```
#### 400 - Validations
#### 403 - Forbidden
#### 500 - Unknown

## POST: /user/details  
api call to update user detail.  
### Body
request to change password
```
 {
   password: string;
   newPassword: string;
 }
```
request to change name
```
 {
   firstName: string;
   lastName: string;
 }
```
### Authentication
protected - authorization bearer token is required in request header
### Responses
#### 204 - Success
#### 400 - Validations
#### 403 - Forbidden
#### 500 - Unknown
