# Rest API with access pattern  

1. [GET: /config/types/belongs-to/${belongsTo}](#get-configtypesbelongs-tobelongsto)
2. [POST: /config/types/belongs-to/${belongsTo}](#post-configtypesbelongs-tobelongsto)
3. [DELETE: /config/types/belongs-to/${belongsTo}/id/${configId}](#delete-configtypesbelongs-tobelongstoidconfigid)
4. [POST: /config/types/belongs-to/${belongsTo}/id/${configId}/status/${status}](#post-configtypesbelongs-tobelongstoidconfigidstatusstatus)

***
## Path Parameters
#### ${belongsTo} allowable values
* expense-category
* pymt-account-type
* currency-profile
#### ${status} allowable values
* enable
* disable

***
## GET: /config/types/belongs-to/${belongsTo}  
api call to get list of config details specified by belongsTo path param  
example urls,
```
/config/types/belongs-to/expense-category
/config/types/belongs-to/expense-category?status=disable
/config/types/belongs-to/expense-category?status=deleted
/config/types/belongs-to/expense-category?status=enable&status=deleted
/config/types/belongs-to/pymt-account-type
/config/types/belongs-to/pymt-account-type?status=disable
/config/types/belongs-to/pymt-account-type?status=deleted
/config/types/belongs-to/pymt-account-type?status=enable&status=deleted
/config/types/belongs-to/currency-profile
/config/types/belongs-to/currency-profile?status=deleted
```
### Query Parameters
#### status
It is an optional param. by default system assumes status values are enable and disable. but it can be overridden by queryParam values
allowable values are `enable`, `disable`, `deleted`.
### Body
Empty
### Authentication
protected - authorization bearer token is required in request header
### Responses
Default [RestApi Responses](https://github.com/rajexcited/personal-finance-backend-aws/wiki/Restapi-responses) schema is listed in link. followings are examples and details on this specific api call
#### 200 - Success
```
Schema
 {
   id: <uuid as string>,
   name: <string>,
   value: <string>,
   color: <optional. hex string>,
   belongsTo: <string>,
   status: <string>,
   description: <optional string>,
   tags: <array of string>,
   auditDetails: {
                   createdOn: <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   createdBy: <fullname>,
                   updatedOn, <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   updatedBy: <fullname>
                 }
 }
```
#### 400 - Validation Errors
#### 403 - Forbidden
#### 500 - Unknown

## POST: /config/types/belongs-to/${belongsTo}  
api call to add a new or update existing config details  
example urls,
```
/config/types/belongs-to/expense-category
/config/types/belongs-to/pymt-account-type
/config/types/belongs-to/currency-profile
```
### Query Parameters
None
### Body
```
Schema
 {
   id: <uuid as string>,
   name: <string, for currency profile this should be country code>,
   value: <string, for currency profile this should be currency code>,
   color: <optional. hex string>,
   belongsTo: <string>,
   status: <string>,
   description: <optional string>,
   tags: <array of string>,
 }
```
### Authentication
protected - authorization bearer token is required in request header
### Responses
Default [RestApi Responses](https://github.com/rajexcited/personal-finance-backend-aws/wiki/Restapi-responses) schema is listed in link. followings are examples and details on this specific api call
#### 200 - Success
```
Schema
 {
   id: <uuid as string>,
   name: <string>,
   value: <string>,
   color: <optional. hex string>,
   belongsTo: <string>,
   status: <string>,
   description: <optional string>,
   tags: <array of string>,
   auditDetails: {
                   createdOn: <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   createdBy: <fullname>,
                   updatedOn, <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   updatedBy: <fullname>
                 }
 }
```
#### 400 - Validation Errors
#### 401 - Unauthorized
Examples,
 * user is not permitted to update config of another account
#### 403 - Forbidden
#### 500 - Unknown


## DELETE: /config/types/belongs-to/${belongsTo}/id/${configId}  
api call to delete config details  
example urls,
```
/config/types/belongs-to/expense-category/id/uuid-123
/config/types/belongs-to/pymt-account-type/id/uuid-123
/config/types/belongs-to/currency-profile/id/uuid-123
```
### Query Parameters
None
### Body
Empty / None
### Authentication
protected - authorization bearer token is required in request header
### Responses
Default [RestApi Responses](https://github.com/rajexcited/personal-finance-backend-aws/wiki/Restapi-responses) schema is listed in link. followings are examples and details on this specific api call
#### 200 - Success
```
Schema
 {
   id: <uuid as string>,
   name: <string>,
   value: <string>,
   color: <optional. hex string>,
   belongsTo: <string>,
   status: "deleted",
   description: <optional string>,
   tags: <array of string>,
   auditDetails: {
                   createdOn: <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   createdBy: <fullname>,
                   updatedOn, <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   updatedBy: <fullname>
                 }
 }
```
#### 400 - Validation Errors
Examples,
 * cannot delete currency profile if there is only 1 available.
 * `TBD` config id not found
#### 401 - Unauthorized
Examples,
 * user is not permitted to update config of another account
#### 403 - Forbidden
#### 404 - Not Found
Examples,
`tbd` * config id is not found for given request uri
#### 500 - Unknown

## POST: /config/types/belongs-to/${belongsTo}/id/${configId}/status/${status}  
api call to enable or disable config  
example urls,
```
/config/types/belongs-to/expense-category/id/uuid-123/status/enable
/config/types/belongs-to/expense-category/id/uuid-123/status/disable
/config/types/belongs-to/pymt-account-type/id/uuid-234/status/enable
/config/types/belongs-to/pymt-account-type/id/uuid-234/status/disable
/config/types/belongs-to/currency-profile/id/uuid-345/status/enable
```
### Query Parameters
None
### Body
Empty / None
### Authentication
protected - authorization bearer token is required in request header
### Responses
Default [RestApi Responses](https://github.com/rajexcited/personal-finance-backend-aws/wiki/Restapi-responses) schema is listed in link. followings are examples and details on this specific api call
#### 200 - Success
```
Schema
 {
   id: <uuid as string>,
   name: <string>,
   value: <string>,
   color: <optional. hex string>,
   belongsTo: <string>,
   status: <string>,
   description: <optional string>,
   tags: <array of string>,
   auditDetails: {
                   createdOn: <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   createdBy: <fullname>,
                   updatedOn, <timestamp string. format: "MM-DD-YYYY HH:mm:ss.SSS Z">,
                   updatedBy: <fullname>
                 }
 }
```
#### 400 - Validation Errors
Examples,
 * cannot update status for currency profile if not admin.
#### 401 - Unauthorized
Examples,
 * user is not permitted to update config of another account
#### 403 - Forbidden
Examples,
 * cannot enable for currency profile if not admin.
 * cannot disable currency profile.
#### 404 - Not Found
Examples,
`tbd` * config id is not found for given request uri
#### 500 - Unknown
