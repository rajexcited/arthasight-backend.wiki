# Rest API with access pattern

### Expense
1. [GET: /expenses](#get-list-of-expense)  
2. [GET: /expenses/count](#get-count-of-expense)  
3. [GET: /expenses/{belongsTo}/id/{expense_id}/receipts/id/{receipt_id}](#download-receipt-by-belongsTo-and-receipt-id)  
4. [POST: /expenses/{belongsTo}/id/{expense_id}/receipts/name/{receipt_name}](#upload-receipt-for-belongsTo-and-expense-id)  

### Purchase
5. [GET: /expenses/purchase/id/{purchase_id}](#get-details-of-purchase-by-id)  
6. [POST: /expenses/purchase](#add-update-purchase)  
7. [DELETE: /expenses/purchase/id/{purchase_id}](#delete-purchase-by-id)  
8. [GET: /expenses/purchase/tags](#get-list-of-purchase-tags)  

### Refund
09. [GET: /expenses/refund/id/{refund_id}](#get-details-of-refund-by-id)  
10. [POST: /expenses/refund](#add-update-refund)  
11. [DELETE: /expenses/refund/id/{refund_id}](#delete-refund-by-id)  
12. [GET: /expenses/refund/tags](#get-list-of-refund-tags)  

### Income
13. [GET: /expenses/income/id/{income_id}](#get-details-of-income-by-id)  
14. [POST: /expenses/income](#add-update-income)  
15. [DELETE: /expenses/income/id/{income_id}](#delete-income-by-id)  
16. [GET: /expenses/income/tags](#get-list-of-income-tags)  

### Investment
17. [GET: /expenses/investment/id/{investment_id}](#get-details-of-investment-by-id)  
18. [POST: /expenses/investment](#add-update-investment)  
19. [DELETE: /expenses/investment/id/{investment_id}](#delete-investment-by-id)  
20. [GET: /expenses/investment/tags](#get-list-of-investment-tags)  

***
## Path Parameters
#### ${belongsTo} allowable values
* purchase
* refund
* income
* investment

***


