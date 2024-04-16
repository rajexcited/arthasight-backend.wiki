# Payment Account Table

## Access patterns

* **getDetailsById**:  

    retrieving payment account details by `payment Account Id`. 
    > partitionKey: PK with pattern pymtAccId#$paymentAccountId. example, pymtAccId#123  

* **createPymtAcc**:  

    create payment account record with `PK`, `UP_GSI_PK`, `UP_GSI_SK`, `details` attributes. making sure UP_GSI_SK is unique under UP_GSI_PK partition.  

* **updateByPymtAccId**:  

    update payment account record by updating `details` attribute. using `payment account Id` to retrieve the record.  

* **getListByUserIdAndStatus**:  

    retrieves list of enabled/deleted payment accounts by userId.  
    > partitionKey: UP_GSI_PK with pattern userId#$userId#status#$status. example, userId#123-abc#status#enable
    > sortKey: UP_GSI_SK with pattern shortname#$shortname. example, shortname#acc_one  


## Attributes
|Attribute|Type|Schema|Description|
|--------|----|------|------------|
|PK|partitionKey|pymtAccId#${paymentAccountId}|to get details by payment account Id|
|UP_GSI_PK|GSI partitionKey|userId#${userId}status#${status}|get list by userId and status. 2 allowable statuses are `enable`, `deleted`|
|UP_GSI_SK|GSI sortKey|shortname#${shortname}|to filter list by shortname. shortname mustbe unique|
|details|nonKey attribute|json|`{auditDetails {createdOn, updatedOn, createdBy, updatedBy}, paymentAccountId, accNo, shortName, accName, accTypeId, tags {string array}, institutionName, status }`|
> there is no sort key for table  
> status is used for reference to expense. when account is deleted, we will delete most of details and will keep only referencing details used for expense.

## GSI: 
* **userIdStatusShortNameIndex**: this GSI projects all attributes. so we can avoid multiple calls to get 1 detail record GSI type.  


#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/design/paymentAccount_table.png)

#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/design/GSI_userIdPymtAccIdIndex.png)

`By default cash payment account is created for user when signs up.`

## Example Data
#### Table Sample Data
![Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/example_data/paymentAccount_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/paymentAccount/example_data/GSI_userIdPymtAccIdIndex.png)
