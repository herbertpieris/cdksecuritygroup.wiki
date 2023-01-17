# Automation to Create, Update and Delete AWS Security Group!

This automation is created using aws cdk using python language.

The purpose of this project is to simplify the workload of network team in current company when there's a request to create, delete or maintain security group.

## Flow

1. User upload csv file to s3 bucket
2. S3 put event trigger lambda
3. lambda will process accordingly
4. Security group will be created, updated or deleted

## Limitation
1. At the moment max row for ingress and egress is 60 for 1 Security group, code in lambda is not compatible for more than 60 row ingress or egress

## CSV name convention
There's view rule on naming the csv file

### Create
NEW_SG_[vpc id]_[security group name].csv

### Update
UPDATE_SG_[security group id].csv

### Delete
DELETE_SG_[security group id].csv

# Deployment