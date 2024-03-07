# Payment Account Table

## Access patterns
* **getDetailsById**: 

    The details will be retrieved are _id, accNo, shortName, accName, accTypeId, tags, institutionName, status_ by payment Account Id. 
    PK - pymtAccId#$paymentAccountId. example, pymtAccId#123
* **createOrUpdateDetailsById**: 

    create or update details _id, accNo, shortName, accName, accTypeId, tags, institutionName, status_ by payment Account Id. 
    PK - pymtAccId#$paymentAccountId. example, pymtAccId#123

* **getPaymentAccountsByUserIdAndPageNo**: 

    retrieves list of payment accounts by userId and pageNo. 
    PK/UP_GSI_PK - userId#$userId, SK - pymtAccId#$paymentAccountId

## Attributes
* partition Key: PK with pattern pymtAccId#$paymentAccountId
* nonKey Attributes: UP_GSI_PK, details (json with props {auditDetails {createdOn, updatedOn, createdBy, updatedBy}, paymentAccountId, accNo, shortName, accName, accTypeId, tags, institutionName, status}.

status is used for reference to expense. when account is deleted, we will delete most of details and will keep only referencing details used for expense.

#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/design/paymentAccount_table.png)

## GSI: 
* **userIdPymtAccIdIndex**: GSI type. 

     PK / UP_GSI_PK - userId#$userId, SK - pymtAccId#$paymentAccountId
     only key attributes included in this index.

#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/design/GSI_userIdPymtAccIdIndex.png)

`By default cash payment account is created for user when signs up.`

## Example Data
#### Table Sample Data
![Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/example_data/paymentAccount_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/example_data/GSI_userIdPymtAccIdIndex.png)
