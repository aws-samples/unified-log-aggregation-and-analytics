# **Hunters AI SIEM integration with AWS**

Altus Group is utilizing a tool called Hunters AI for their SIEM solution. This solution is to aggregate data from different data sources to a central S3 bucket from the following sources (*CloudWatch, CloudTrail , Route53, GuardDuty*).

## Resource Inventory:

In the central logging account of the organizations, we will be deploying the following resources:

#### List of resources that needs to be present for this solution to work:

1. S3 Bucket - Logging account
2. IAM Hunters AI Federation role - Logging account
3. Kinesis Data Stream and Firehose - Logging account
4. CMK KMS Key - Logging account
5. Lambda Function - Member accounts

#### *Required configuration in the central Logging Account:*

1. KMS Key used to encrypt the buckets and data sources in the organization.
2. Central S3 bucket with CMK KMS key encryption enabled. A Prefix folder for each data source to segregate the data based on its source along with a bucket policy allowing Hunters AI IAM role and cross account AWS data sources to write to the bucket.
3. IAM role with trust policy allowing Hunters AI service account principals to assume the role.
4. Kinesis Firehose to write logs from CloudWatch to the central SIEM Logging bucket via Kinesis Data Streams.

#### *Required configuration in member Accounts:*

StackSet configured in the managed account will deploy a CWlogDestination resource that allows the CW log groups in each member account to subscribe to a Kinesis Data Stream in the logging account.

Each member account will have a Lambda function deployed to subscribe new log groups in the account with a Subscription Filter to the CWLogDestination.

## Solution Design:

![](data:image/png;base64...)

## Operations Runbook for SIEM implementation in Altus Accounts:

Altus has three Landing Zones in AMS. Currently we have configured SIEM integration with their 3rd party tool in one landing zone, i.e., eu-west-1. Operations will need to execute the following steps in-order to close the SIEM RFCs raised by the customer.

**Step 1:** Login to AMS Logging account of each landing zone.

**Logging-Account-ap-southeast-2:** 594182583131

**Logging-Account-us-east-1:** 807229024826

**Step 2:** Manually create CMK via the KMS console using the policy provided in attachment **"SIEM-KMS-key-policy.json"**. Verify the policy with the CA before creation.

**Step 3:** Create a S3 bucket with the following name **"arn:aws:s3:::siem-logging-bucket-<region>"** in the logging account using an automated RFC. Substitute region with "us-east-1" and "ap-southeast-2" according to LZ's primary region.

**Step 4:** Update the bucket policy with the permissions provided in **"SIEM-S3-bucket-policy.json"**.

**Step 5:** Clone the IAM role **"arn:aws:iam::448681156814:role/customer-hunter-assumed-role"** to the respective Logging account of that LZ. Update the KMS Key ID and S3 bucket name according to the LZ.

**Step 6:** Without altering the parameters of the CloudTrail configuration in the management account StackSet, enable  S3 replication between CloudTrail Data from default AMS bucket and custom SIEM S3 bucket.

**Step 7:** Identify the GuardDuty Administrator account of the LZ (usually the Security Account). Under Settings → Findings export options  → S3 Bucket. Add the following values:

S3 bucket ARN: arn:aws:s3:::siem-logging-bucket-<region>
KMS Key ARN: arn:aws:kms:<MALZ-Logging-Account-primary-region>:<MALZ-Logging-Account-ID>:key/Key-ID

**Step 8:** Create a VPC Flowlog to the central S3 bucket from each account in the LZ:

FlowLog Name: SIEM-Log-Forwarding
Destination: Send to an Amazon S3 bucket/ AWS CloudWatch
S3 bucket ARN: arn:aws:s3:::siem-logging-bucket-<region>

Retain the other default configurations and Create FlowLog.

**Step 9:**  Forward CW Logs from all the member accounts of the organization to Kinesis Data Stream

***Source***: CW log groups from all application and core accounts.
***Destination***: Data sent from CloudWatch Logs to Amazon Kinesis Data Stream.

***Implementation***: Deploy following resources through a stackset only to the logging account:

1. IAM role to forward CW logs to Kinesis data streams with CW logs as trust and "firehose:PutRecord" in the IAM policy.
2. IAM role to push transformed/decompressed CW data to S3 bucket via Kinesis Data Firehose.
3. AWS account level CW subscription policy.

<https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters-AccountLevel.html>

Reference Tickets:

<https://docs.hunters.ai/docs/connect-data-through-aws-s3>