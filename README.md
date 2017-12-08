# aws-automated-saml-provider
> This repo contains instructions and files with how to setup a cloud formation template to notify SNS which triggers Lambda to do a STS Cross Account Role to add a Saml Provider.
---
### Assumptions:
* You have a central account
* You will run cloudformation in a new account

### Steps:
1. [Create your SNS Topic in your Central Account](#create-your-sns-topic-in-your-central-account)
2. Create S3 Bucket in your Central Account
3. Populate S3 Bucket in your Central Account
4. Create your Lambda Function in your Central Account
5. Run your CloudFormation Template in New Account

### Operations:
---
##### Create your SNS Topic in your Central Account
