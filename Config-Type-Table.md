# Config Type Table

## Access patterns
* **getDetailsById**: 

    retrieving the config details are _id, name, value, belongsTo, description, status_ by config Id. 
    > partitionKey: PK - cfgId#$configId. example, cfgId#123 

* **createOrUpdateDetailsById**: 

    create or update config details by config Id. 
    > partitionKey: PK - cfgId#$configId. example, cfgId#123  

* **getDetailsByUserIdAndBelongsTo**: 

    retrieves list of config details by userId and belongsTo. 
    > partitionKey: UB_GSI_KEY - userId#$userId#belongsTo#$belongsTo  

* **getDetailsByUserIdAndBelongsToAndStatus**: 

    retrieves list of details querying by userId, belongsTo and status. 
    > partitionKey: UB_GSI_KEY - userId#$userId#belongsTo#$belongsTo  
    > sortKey: UB_GSI_SK - status#$status  


## Attributes
|Attribute|Type|Schema|Description|
|--------|----|------|------------|
|PK|partitionKey|"cfgId#${configId}"|to get details by configId|
|UB_GSI_PK|GSI partitionKey|userId#${userId}#belongsTo#${belongsTo}|get details by userId and belongsTo|
|UB_GSI_SK|GSI sortKey|status#${status}|to filter details by status. 3 allowable statuses for config type are `enable`, `disable`, `deleted`|
|details|nonKey attribute|json|`{auditDetails {createdOn, updatedOn, createdBy, updatedBy}, id, name, value, belongsTo, description, status, color, tags {string array} }`|

* **nonKey Attributes:** `UB_GSI_KEY`, `UB_GSI_SK`, details (json with props {auditDetails {createdOn, updatedOn, createdBy, updatedBy}, id, name, value, belongsTo, description, status}.

`status` is used for reference to `belongsTo` param. when config is deleted, we will update `status` to `deleted` but keep all the details to be referenced.

#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/config_table.png)


## GSI: 
* **userIdBelongsToIndex**: GSI type

  * **partitionKey:** `UB_GSI_KEY` - userId#$userId#belongsTo#$belongsTo
  * **sortKey:** `UB_GSI_SK` - status#$status


#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/GSI_userIdBelongsToIndex.png)

### what are the types of config we will keep?

  we will related the config with belongsTo attribute. the values for belongsTo are `expenseCategory, paymentAccountType, currencyProfile`. 


## Example Data
#### Table Sample Data
![Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/config_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/GSI_userIdBelongsToIndex.png)
