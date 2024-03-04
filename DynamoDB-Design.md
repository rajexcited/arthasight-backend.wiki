# User Table

## Access patterns
* **getDetailsByUserId**: 

    The details will be retrieved are _firstName, lastName, emailId_ by userId. key can be userId#<userId>. ex, userId#123

## Attributes
* partition Key: PK with pattern userId#<userId>
* nonKey Attributes: details (json with props {firstName, lastName, userName, emailId}

## Indexes: None

# Expense Table

## Access patterns
* **getDetailsByExpenseId**: 

    The details will be retrieved are __ by expenseId. key can be xpnsId#<expenseId>. ex, xpnsId#123

* **getExpenseItemsByExpenseId**: 

    get list of expenseItem details by expense Id.

* **getExpensesByUserIdAndPageNo**: 

    retrieves list of expenses by userId and pageNo sorted by purchaseDate. 

## Attributes
* partition Key: PK with pattern xpnsId#<expenseId>
* sort Key: SK with pattern purchaseDate#<ddmmyyyy>
* nonKey Attributes: details (json with props {firstName, lastName, userName, emailId}

## Indexes: None