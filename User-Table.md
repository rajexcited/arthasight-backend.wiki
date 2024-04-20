# User Table

## Access patterns
* **getDetailsByUserId**: 

    retrieving the user details by `userId`. 
    > partitionKey: PK with pattern userId#$userId#details. ex, userId#123-abc#details

* **getTokenDetailsByUserId**: 

    retrieving the token details by `userId`.  
    > partitionKey: PK with pattern userId#$userId#token. ex, userId#123-abc#token

* **getUserIdByEmailId**: 

    retrieving the user by `emailId`.  
    > partitionKey: E_GSI_PK with pattern emailId#$emailId. ex, emailId#user.email@abc.com

* **createUser**: 

    create user details record with `PK`, `E_GSI_PK`, `details` attributes. making sure that `PK` and `E_GSI_PK` are unique in table. details json does not include `tokenExpiresAt, iat`.
    > partitionKey: PK with pattern userId#$userId#details. ex, userId#123-abc#details

* **updateUserById**: 

    update user `details` attribute, record found by `PK`. details json does not include `tokenExpiresAt, iat`.
    > partitionKey: PK with pattern userId#$userId#details  

* **addAuthToken**: 

    create user auth token details record with `PK`, `details` and `ExpiresAt` attributes. details json includes only `tokenExpiresAt, iat`. ExpiresAt is ttl attribute.
    > partitionKey: PK with pattern userId#$userId#token. ex, userId#123-abc#token


## Attributes  

|Attribute|Type|Schema|Description|
|--------|----|------|------------|
|PK|partitionKey|userId#$userId$details|to get user details by userId|
|PK|partitionKey|userId#$userId$token|to get token details by userId|
|E_GSI_PK|GSI partitionKey|emailId#$emailId|get detail by emailId|
|details|-|json|`{id, firstName, lastName, userName, emailId, auditDetails {createdOn, updatedOn, createdBy, updatedBy}, tokenExpiresAt, iat}`|
|ExpiresAt|ttl|number|used for jwt bearer token authentication|
> there is no **sort key** 

## GSI: 
* **EmailIdIndex:** this GSI uses projection type for keys only


#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/user/design/user_table.png)


## Example Data
#### Table Sample Data
![User Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/user/example_data/user_table.png)
