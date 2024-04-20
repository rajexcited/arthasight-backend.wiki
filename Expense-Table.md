# Expense Table

## Access patterns
* **getDetailsByExpenseId**: 

    retrieving expense details by `expenseId`.  
    > partitionKey:  PK with pattern expenseId#$expenseId#details. example expenseId#x123#details  
* **createDetails**: 

    create expense details record with `PK`, `details` attributes.  
* **updateDetailsByExpenseId**: 

    update expense details record by updating `details` attributes. using `PK` to retrieve record
    > partitionKey: PK with pattern expenseId#$expenseId#details. example expenseId#x123#details  
* **getExpenseItemsByExpenseId**: 

    get list of expense Item details by `expense Id`. all expenseItems are stored in `details` attribute.
    > partitionKey: PK with pattern expenseId#$expenseId#items. example expenseId#x123#details  
* **CreateOrUpdateExpenseItemByExpenseId**: 

    create or update list of expenseItem details by expense Id. all expenseItems are stored in `details` attribute.
    > partitionKey: PK with pattern expenseId#$expenseId#items. example expenseId#x123#details  

* **getListByUserIdAndPageNo**: 

    retrieves list of expenses by userId and pageNo sorted by expenseDate. $$\color{red} How \space to \space utilize \space Pagination? \space TBD$$ 
    PK - userId#$userId, SK - xpnsId#$expenseId

## Attributes
* partition Key: PK with pattern xpnsId#$expenseId
* sort Key: SK with following patterns,
    * pattern1: xpnsDt#${mmddyyyy}
    * pattern2: item#$itemSequenceNumber
* nonKey Attributes: UE_GSI_PK, details (json with props {auditDetails {createdOn, updatedOn, createdBy, updatedBy}, expenseId, purchasedDate, billName, amount, paymentAccountId, description, tags, verifiedTimestamp, expenseCategoryId, receipts[{ receiptId, type}]}.

the expense item details json schema is follows the same structure as expense Details

#### Table Design
![Table Design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/design/expense_table.png)

## GSI: 
* **userIdExpenseIdIndex**: GSI type. 

     PK / UE_GSI_PK - userId#$userId, SK - xpnsId#$expenseId
     only key attributes included in this index.

#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/design/GSI_userIdExpenseIdIndex.png)

### Receipts

the receipt image or pdf are uploaded to s3. the keyName of receipt file will be considered as id and file extension as type for receipt. each receipt is stored under key combinations of userId and year to group properly.

## Example Data
#### Table Sample Data
![Sample Table data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/example_data/expense_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/expense/example_data/GSI_userIdExpenseIdIndex.png)

