# User Table

## Access patterns
* **getDetailsByUserId**: 

    retrieving the details are _firstName, lastName, emailId_ by userId. 
    > partitionKey: PK with pattern userId#$userId. ex, userId#123


## Attributes
* **partition Key:** `PK` with pattern userId#$userId
* **sort key:** not required 
* **nonKey Attributes:** details (json with props {firstName, lastName, userName, emailId, auditDetails {createdOn, updatedOn, createdBy, updatedBy}}

#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/user/design/user_table.png)


## GSI: None


## Example Data
#### Table Sample Data
![User Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/user/example_data/user_table.png)
