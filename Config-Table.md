# Config Table

## Access patterns
* **getDetailsById**: 

    The details will be retrieved are _id, name, value, belongsTo, description, status_ by config Id. 
    PK - cfgId#$configId. example, cfgId#123

* **createOrUpdateDetailsById**: 

    create or update config details by config Id. 
    PK - cfgId#$configId. example, cfgId#123

* **getConfigByUserIdAndBelongsTo**: 

    retrieves list of configs by userId and belongsTo. 
    PK - userId#$userId#belongsTo#$belongsTo, SK - cfgId#$configId

## Attributes
* partition Key: PK with pattern cfgId#$configId
* nonKey Attributes: userId, details (json with props {auditDetails {createdOn, updatedOn, createdBy, updatedBy}, configId, name, value, belongsTo, description, status}.

status is used for reference to belongsTo param. when config is deleted, we will update status with delete but keep all the details to be referenced.

#### Table Design
![Design Table](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/config_table.png)

## Indexes: 
* **userIdBelongsToIndex**: GSI type. 

     PK - userId#$userId#belongsTo#$belongsTo, SK - cfgId#$configId
     only key attributes included in this index.

#### GSI Design
![GSI design](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/design/GSI_userIdBelongsToIndex.png)

### what are the types of config we will keep?

  we will related the config with belongsTo attribute. the values for belongsTo are `expenseCategory, paymentAccountType, currencyProfile`. 

## Example Data
#### Table Sample Data
![Table Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/config_table.png)

#### GSI Sample Data
![GSI Sample Data](https://github.com/rajexcited/personal-finance-backend-aws/blob/docs/dynamodb/images/config/example_data/GSI_userIdBelongsToIndex.png)
