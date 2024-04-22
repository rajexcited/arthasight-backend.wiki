# Expense Table

## Access patterns
* **getDetailsByExpenseId**: 

    retrieving expense details by `expenseId`.  
    > partitionKey:  PK with pattern expenseId#$expenseId#details. example expenseId#x123#details  
* **createDetails**: 

    create expense details record with `PK`, `details`, `UD_GSI_PK`, `UD_GSI_SK`, `UD_GSI_ATTR1` attributes.  
* **updateDetailsByExpenseId**: 

    update expense details record by updating `details`, `UD_GSI_ATTR1` attributes. using `PK` to retrieve record. update `UD_GSI_SK` if required.
    > partitionKey: PK with pattern expenseId#$expenseId#details. example expenseId#x123#details  
* **updateStatusByExpenseId**: 

    update status of expense details record by updating `UD_GSI_PK`, `UD_GSI_UPDATE` attributes. using `PK` to retrieve record. if status is `enable`, removed `ExpiresAt` attribute.  
    > partitionKey: PK with pattern expenseId#$expenseId#details. example expenseId#x123#details  
* **getExpenseItemsByExpenseId**: 

    get list of expense Item details by `expense Id`. all expenseItems are stored in `details` attribute.
    > partitionKey: PK with pattern expenseId#$expenseId#items. example expenseId#x123#details  
* **CreateOrUpdateExpenseItemByExpenseId**: 

    create or update list of expenseItem details by expense Id. all expenseItems are stored in `details` attribute.
    > partitionKey: PK with pattern expenseId#$expenseId#items. example expenseId#x123#details  
* **getListByUserIdAndMonthYearOfPurchaseDate**: 

    retrieves list of expenses by `userId`, `month` and `year` sorted by `purchaseDate`.  
    > partitionKey: UD_GSI_PK with pattern userId#$userId#status#$status. example, userId#123-abc#status#enable  
    > sortKey: UD_GSI_SK with pattern purchaseDate#yyyy-mm-dd. example, purchaseDate#2024-04-20  
* **getListByUserIdAndMonthYearOfUpdateDate**: 

    retrieves list of expenses by `userId`, `month` and `year` sorted by `updatedOn`.  
    > partitionKey: UD_GSI_PK with pattern userId#$userId#status#$status. example, userId#123-abc#status#enable  
    > non Key Attribute: UD_GSI_UPDATE with pattern updatedOn#yyyy-mm-dd. example, updatedOn#2024-04-20  
* **deleteExpenseByExpenseId**: 

    delete expense details by `expense Id` by update `ExpiresAt`, `UD_GSI_PK` attributes. `ExpiresAt` is ttl attribute  
    > partitionKey: PK with pattern expenseId#$expenseId#items. example expenseId#x123#details  
* **deleteExpenseItemsByExpenseId**: 

    delete list of expenseItem details by `expense Id`. update `ExpiresAt` attribute. `ExpiresAt` is ttl attribute.
    > partitionKey: PK with pattern expenseId#$expenseId#items. example expenseId#x123#details  
* **getCountListByUserIdAndMonthYearOfUpdateDate**: 

    retrieves count list of expenses by `userId`, `month` and `year` sorted by `updatedOn`.  
    > partitionKey: UD_GSI_PK with pattern userId#$userId#status#enable#count. example, userId#123-abc#status#enable#count  
    > sortKey: UD_GSI_SK with pattern updatedOn#yyyy-mm-dd. example, updatedOn#2024-04-20  


## Attributes
|Attribute|Type|Schema|Description|
|--------|----|------|------------|
|PK|partitionKey|PK with pattern expenseId#${expenseId}#details|to get details by expense Id|
|PK|partitionKey|PK with pattern expenseId#${expenseId}#items|to get item detail list by expenseId|
|UD_GSI_PK|GSI partitionKey|userId#${userId}#status#${status}|to get list of expense details by userId and status. 2 allowable statuses are `enable`, `deleted`|
|UD_GSI_SK|GSI sortKey|purchaseDate#${yyyy-mm-dd}|to filter list by purchase date. can be used with between operator|
|UD_GSI_UPDATE|GSI sortKey|updatedOn#${yyyy-mm-dd}|to filter list by update date. can be used with between operator|
|details|nonKey attribute|json|`{auditDetails {createdOn, updatedOn, createdBy, updatedBy}, expenseId, purchasedDate(yyyy-mm-dd), billName, amount, paymentAccountId, description, verifiedTimestamp, expenseCategoryId, receipts[{ receiptId, type}]}, tags [{string}], status, [{expenseItems{seq/id, billname, amount, expenseCategoryId, description } }] }`|
|ExpiresAt|ttl|number|t oschedule deletion of expenses|
> there is no sort key for table  
> when status is deleted, the expense is scheduled to be deleted within 3 days.

## GSI: 
* **userIdStatusDateIndex**: this GSI projects key attributes. this will help with preparing list of expenses to fetch.  


#### Table Design
![Table Design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/design/expense_table.png)

#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/design/GSI_userIdExpenseIdIndex.png)

## Example Data
#### Table Sample Data
![Sample Table data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/example_data/expense_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/example_data/GSI_userIdExpenseIdIndex.png)

