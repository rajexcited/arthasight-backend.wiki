  
## Rest API with access pattern  

### Retrieve List of Config Type details 
get config type details list querying by userId, belongsTo and status. The `accessToken` in header needs to be authenticated, if authorized, provides user id. `belongsTo` can be refer as category of configDetails, e.g. payment account type, etc.

 * **url:** /config/types/belongs-to/{belongsTo}  
 * **method type:** GET 
 * **query params:** status=multiple values are are allowed. enable, disabled, deleted  
 * **request body:** None
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 200. List of JSON Object `{id: string, belongsTo: string, name: string, value: string, description: string, status: string, color: string, icon: string, auditDetails: {createdOn, updatedOn, createdBy, updatedBy} }`. 
 * **error responses:** following possibilities
   * _validation errors_: 
     1. incorrect field value: `belongsTo` is allowed from enum {expense-category, payment-account-type}.  
`status` is allowed from enum {enable, disable, deleted}  
   * _unauthorize error_: if `accessToken` is not valid or expired

### Create/ Update Config Type details 
create new or update config type details by userId, and belongsTo. The `accessToken` in header needs to be authenticated, if authorized, provides user id. `belongsTo` can be refer as category of configDetails, e.g. payment account type, etc. if `configId` existing, do update otherwise create.  

 * **url:** /config/types/belongs-to/{belongsTo}  
 * **method type:** POST  
 * **query params:** None  
 * **request body:** JSON format `{name: string, value: string, description: string, status: string, color: string, icon: string, id: string}`
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 200 with created config details. JSON Object Format `{id: string, belongsTo: string, name: string, value: string, description: string, status: string, color: string, icon: string, auditDetails: {createdOn, updatedOn, createdBy, updatedBy} }`.  
 * **error responses:** following possibilities
   * _validation errors_: 
     1. incorrect field value: `belongsTo` is allowed from enum {expense-category, payment-account-type}.  
     2. required fields: name, value, are required. all others are optional will have default values.
   * _unauthorize error_: if `accessToken` is not valid or expired

### Update Config Type status
Update status of config type details by userId, and configId. The `accessToken` in header needs to be authenticated, if authorized, provides user id.  

 * **url:** /config/types/id/{id}/status/{status}  
 * **method type:** POST  
 * **query params:** None  
 * **request body:** None
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 200 with created config details. JSON Object Format `{id: string, belongsTo: string, name: string, value: string, description: string, status: string, color: string, icon: string, auditDetails: {createdOn, updatedOn, createdBy, updatedBy} }`.  
 * **error responses:** following possibilities
   * _validation errors_: 
     1. incorrect field value: `status` is allowed from enum {enable, disable, deleted}.  
     2. required fields: id and status are required.
   * _unauthorize error_: if `accessToken` is not valid or expired

### Delete Config Type
Update status to delete of config type details by userId, and configId. The `accessToken` in header needs to be authenticated, if authorized, provides user id.  

 * **url:** /config/types/id/{id}  
 * **method type:** DELETE  
 * **query params:** None  
 * **request body:** None
 * **secure type:** protected api, requires valid accessToken in header. 
 * **success response:** The Http status code is 200 with created config details. JSON Object Format `{id: string, belongsTo: string, name: string, value: string, description: string, status: string, color: string, icon: string, auditDetails: {createdOn, updatedOn, createdBy, updatedBy} }`.  
 * **error responses:** following possibilities
   * _validation errors_: 
     1. required fields: id and status are required.
   * _unauthorize error_: if `accessToken` is not valid or expired


## API Errors 

#### Validation Errors
The Http status code is 400. 
> validation error format  
[{path: string, error: string}] 


#### Unauthorize Error
The Http status code is 401. with response text - "unauthorized user" without giving any more details.


#### Unknown Error
The Http status code is 500. when system doesn't recognize the error.

