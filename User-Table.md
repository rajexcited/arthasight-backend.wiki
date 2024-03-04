# User Table

## Access patterns
* **getDetailsByUserId**: 

    The details will be retrieved are _firstName, lastName, emailId_ by userId. key can be userId#<userId>. ex, userId#123

## Attributes
* partition Key: PK with pattern userId#<userId>
* nonKey Attributes: details (json with props {firstName, lastName, userName, emailId}

## Indexes: None
