# Automation to Create, Update and Delete AWS Security Group!

This automation is created using aws cdk using python language.

The purpose of this project is to simplify the workload of network team in current company when there's a request to create, delete or maintain security group.

## Flow

1. User upload csv file to s3 bucket
2. 
3. S3 put event trigger lambda
4. lambda will process accordingly
5. Security group will be created, updated or deleted

## Limitation
1. At the moment max row for ingress and egress is 60 for 1 Security group, code in lambda is not compatible for more than 60 row ingress or egress
