# User Table

## Access patterns
* **getDetailsByUserId**: 

    retrieving the details are _firstName, lastName, emailId_ by `userId`. 
    > partitionKey: PK with pattern userId#$userId#details. ex, userId#123#details

* **getTokenDetailsByUserId**: 

    retrieving the token details by `userId`. also this is TTL enabled.
    > partitionKey: PK with pattern userId#$userId#token. ex, userId#123#token

* **getUserByEmailId**: 

    retrieving the user by `emailId`. 
    > partitionKey: PK/E_GSI_PK with pattern emailId#$emailId. ex, emailId#user.email@abc.com

## Attributes
* **partition Key:** `PK` with pattern userId#$userId
* **sort key:** not required 
* **nonKey Attributes:** E_GSI_PK, details (json with props {id, firstName, lastName, userName, emailId, auditDetails {createdOn, updatedOn, createdBy, updatedBy}}, tokenExpiresAt, ExpiresAt (TTL to remove item timely manner)

#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/user/design/user_table.png)


## GSI: 
* **EmailIdIndex:** GSI Type

PK / E_GSI_PK - emailId#$emailId only key attributes included in this index.


## Example Data
#### Table Sample Data
![User Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/user/example_data/user_table.png)
