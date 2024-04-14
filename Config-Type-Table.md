# Config Type Table

## Access patterns
* **getDetailsById**:  

    retrieving the config details by `config Id`.  
    > partitionKey: PK - cfgId#$configId. example, cfgId#123-abc  

* **createDetails**: 

    create config details record with `PK`, `UB_GSI_PK`, `UB_GSI_SK` and `details` attribute. default status is enable for create.  

* **updateDetailsById**: 

    update config details by updating details and/or UB_GSI_SK attributes. using `configId` to retrieve the record to update.  

* **getListByBelongsTo**: 

    retrieves list of config details by belongsTo and status for given user.  
    > partitionKey: UB_GSI_KEY - userId#$userId#belongsTo#$belongsTo. example, userId#u11#belongsTo#expene-category  

* **getListByBelongsToAndStatus**: 

    retrieves list of config details by belongsTo and status for given user.  
    > partitionKey: UB_GSI_KEY - userId#$userId#belongsTo#$belongsTo. example, userId#u11#belongsTo#expene-category  
    > sortKey: UB_GSI_SK - status#$status. example, status#enable  


## Attributes
|Attribute|Type|Schema|Description|
|--------|----|------|------------|
|PK|partitionKey|"cfgId#${configId}"|to get details by configId|
|UB_GSI_PK|GSI partitionKey|userId#${userId}#belongsTo#${belongsTo}|get details by userId and belongsTo|
|UB_GSI_SK|GSI sortKey|status#${status}|to filter details by status. 3 allowable statuses for config type are `enable`, `disable`, `deleted`|
|details|nonKey attribute|json|`{auditDetails {createdOn, updatedOn, createdBy, updatedBy}, id, name, value, belongsTo, description, status, color, tags {string array} }`|
> there is no sort key for table

## GSI: 
* **userIdBelongsToIndex**: this GSI projects all attributes. so we can avoid multiple calls to get 1 detail record.  


#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/config_table.png)


#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/GSI_userIdBelongsToIndex.png)

### what are the types of config we will keep?

  we will related the config with belongsTo attribute. the values for belongsTo are `expenseCategory, paymentAccountType, currencyProfile`. 


## Example Data
#### Table Sample Data
![Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/config_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/GSI_userIdBelongsToIndex.png)
