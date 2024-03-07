# Config Table

## Access patterns
* **getDetailsById**: 

    retrieving the details are _id, name, value, belongsTo, description, status_ by config Id. 
    > partitionKey: PK - cfgId#$configId. example, cfgId#123 

* **createOrUpdateDetailsById**: 

    create or update config details by config Id. 
    > partitionKey: PK - cfgId#$configId. example, cfgId#123  

* **getConfigByUserIdAndBelongsTo**: 

    retrieves list of configs by userId and belongsTo. 
    > partitionKey: UB_GSI_KEY - userId#$userId#belongsTo#$belongsTo  
    > sortKey: PK - cfgId#$configId

* **getConfigByUserIdAndBelongsToAndStatus**: 

    retrieves list of configs querying by userId, belongsTo and status. 
    > partitionKey: UB_GSI_KEY - userId#$userId#belongsTo#$belongsTo  
    > sortKey: PK - cfgId#$configId  
    > nonKey Attr: STATUS  


## Attributes
* **partition Key:** `PK` with pattern cfgId#$configId
* **nonKey Attributes:** `UB_GSI_KEY`, `STATUS`, details (json with props {auditDetails {createdOn, updatedOn, createdBy, updatedBy}, configId, name, value, belongsTo, description, status}.

`status` is used for reference to `belongsTo` param. when config is deleted, we will update `status` to `deleted` but keep all the details to be referenced.

#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/config_table.png)


## GSI: 
* **userIdBelongsToIndex**: GSI type

  * **partitionKey:** `UB_GSI_KEY` - userId#$userId#belongsTo#$belongsTo
  * **sortKey:** `PK` - cfgId#$configId
  * add nonKey attribute `STATUS` included in this index.


#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/GSI_userIdBelongsToIndex.png)

### what are the types of config we will keep?

  we will related the config with belongsTo attribute. the values for belongsTo are `expenseCategory, paymentAccountType, currencyProfile`. 


## Example Data
#### Table Sample Data
![Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/config_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/GSI_userIdBelongsToIndex.png)
