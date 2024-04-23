## Expense Receipts

### storage
* the receipt files are uploaded to s3.   
* each receipt gets uuid while uploading.

### supported file types
  * jpg, jpeg image  
  * png image  
  * pdf file  

### s3 key format:  
* **draft/ temp path:**
  > $userId/temp/$receiptId  

* **final path:**
  > $userId/$expenseId/$receiptId  

### lifecycle:  
* **draft/temp path:**
  > 1 day, then delete  

* **final path:**
  > 7 days, then use infrequent storage  

