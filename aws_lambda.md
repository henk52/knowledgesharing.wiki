# AWS Lambdas


## Purpose

### Reference

- [Understanding AWS Lambda’s invoke throttling limits](https://aws.amazon.com/blogs/compute/understanding-aws-lambdas-invoke-throttle-limits/)

TODO 

- how to deploy lambdas
- what languages are supported by lambdas


## Logs

### AWS Console - Cloudwatch logs

#### Find the logs Directly in Cloudwatch

- Navigate to: AWS Console -> CloudWatch -> Logs -> Log groups
- Find the log group
  - Search for: /aws/lambda/pre-production-engineEntityListAlpha
  - Or filter by: /aws/lambda/pre-production-
- View logs
  - Click on the log group
  - Click on any log stream to see the actual logs
  - Log streams are organized by date/time
  - Alternative: From Lambda Console
  - Go to Lambda

#### Find the logs via the lambda entry

- AWS Console -> Lambda -> Functions
- Find the function
  - Search for: pre-production-engineEntityListAlpha
- View logs
  - Click on the function
  - Go to the Monitor tab
  - Click View CloudWatch logs button
  - Or click View logs in CloudWatch from the dropdown

#### Get the logs via aws cli

-  List recent log streams
  - aws logs describe-log-streams --log-group-name /aws/lambda/pre-production-engineEntityListAlpha --order-by LastEventTime --descending --max-items 10
- or Get the latest logs (last 10 minutes)
  - aws logs tail /aws/lambda/pre-production-engineEntityListAlpha --since 10m --follow