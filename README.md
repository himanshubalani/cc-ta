# cc-ta
Cloud Computing Teacher Assessment Deliverables

## Event-Driven Serverless File Processing on AWS (CloudFormation)

An Infrastructure-as-Code project that deploys an event-driven file processing pipeline using AWS CloudFormation. When a file is uploaded to an Amazon S3 bucket, an S3 Event Notification triggers an AWS Lambda function running in a **private subnet**. The function reads the object's details, writes a processed metadata log back to S3, and sends an execution summary through Amazon SNS to an email subscriber.

Check out the [Template here](https://github.com/himanshubalani/cc-ta/blob/main/cc-ta-template.yaml)


## Architecture

![Architecture Diagram](architecture-diagram.png)

### Event flow

1. A user or system uploads a file to `s3://<bucket>/incoming/`.
2. S3 emits an `s3:ObjectCreated:*` event, which invokes the Lambda function (permitted by an `AWS::Lambda::Permission` for `s3.amazonaws.com`).
3. The Lambda function, running in the private subnet, reads the object's details (bucket name, key, size, content type) through the S3 Gateway VPC Endpoint.
4. The function writes a metadata log to `processed/<key>.metadata.json` in the same bucket.
5. The function publishes an execution summary to the SNS topic. This traffic leaves the VPC through the NAT Gateway and Internet Gateway.
6. SNS delivers the alert to the subscribed email address.

## Resources Provisioned

| Category | Resource | Details |
|---|---|---|
| **Storage** | S3 Bucket | SSE-S3 (AES256) encryption, Public Access Block enabled |
| | Bucket Notification | `s3:ObjectCreated:*` on prefix `incoming/` triggers Lambda |
| **Networking** | VPC | `10.0.0.0/16`, DNS hostnames and DNS resolution enabled |
| | Public Subnet | `10.0.1.0/24`, routed to the Internet Gateway, hosts the NAT Gateway |
| | Private Subnet | `10.0.2.0/24`, default route to the NAT Gateway, hosts the Lambda |
| | Internet Gateway | Attached to the VPC |
| | NAT Gateway + Elastic IP | Provides outbound access for the Lambda (to reach SNS) |
| | S3 Gateway VPC Endpoint | Attached to the private route table for private S3 access |
| | Security Group | Lambda security group (no inbound rules, outbound allowed) |
| **Messaging** | SNS Topic | `FileProcessingAlerts` |
| | Email Subscription | Receives alerts after successful processing |
| **Compute** | Lambda Function | Python 3.12, deployed in the private subnet |
| | IAM Execution Role | `AWSLambdaVPCAccessExecutionRole`, `s3:GetObject`, `s3:PutObject`, `sns:Publish` |
| | Lambda Permission | Resource-based policy allowing `s3.amazonaws.com` to invoke the function |

## Prerequisites

- An AWS account with permissions to create VPC, S3, IAM, Lambda and SNS resources
- [Optional] [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) installed and configured (`aws configure`)
- An email address you can access (for the SNS subscription)

## Deployment

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name file-processing \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides AlertEmail=your-email@example.com
```

Alternatively, create the stack from the AWS Console (CloudFormation → Create stack → Upload `template.yaml`) and enter your email for the `AlertEmail` parameter.

Once the stack reaches `CREATE_COMPLETE`, **open the email from AWS Notifications and click "Confirm subscription"**. Alerts are not delivered until the subscription is confirmed.

### Template parameters

| Parameter | Description |
|---|---|
| `AlertEmail` | Email address that receives the SNS alerts |

## Testing

1. Find the bucket name in the stack's **Outputs** tab (`file-pipeline-<account-id>-<region>`).
2. Upload a test file under the `incoming/` prefix:

   ```bash
   echo "hello from the demo" > demo.txt
   aws s3 cp demo.txt s3://<bucket-name>/incoming/demo.txt
   ```

3. Within a few seconds, verify:
   - **S3:** `processed/incoming/demo.txt.metadata.json` has been created.
   - **Email:** a "File processed" alert arrives in your inbox.
   - **CloudWatch Logs:** the Lambda function's log group shows the invocation.

Example metadata log:

```json
{
  "bucket": "file-pipeline-123456789012-us-east-1",
  "key": "incoming/demo.txt",
  "size_bytes": 20,
  "content_type": "text/plain",
  "processed_at": "2026-11-29T10:15:30.123456+00:00"
}
```

## Design Notes

- **No circular dependency.** The S3 bucket, Lambda function, IAM role and Lambda permission reference each other. The bucket name is built with `!Sub` (`file-pipeline-${AWS::AccountId}-${AWS::Region}`) instead of `!Ref`/`!GetAtt`, and the bucket uses `DependsOn: S3InvokePermission` so S3 can validate the notification target.
- **No infinite invocation loop.** The Lambda writes its output back to the same bucket, so the notification is filtered to the `incoming/` prefix and outputs go to `processed/`.
- **Why a NAT Gateway.** SNS is reached over its public endpoint, so the private-subnet Lambda needs the NAT Gateway for outbound access. The S3 Gateway Endpoint covers S3 traffic only, so S3 access stays off the public internet.
- **URL-decoded keys.** S3 event keys are URL-encoded (for example, spaces become `+`). The function decodes them before reading the object.
- **Single Availability Zone.** The assignment specifies one public and one private subnet. For production, add a second private subnet and NAT Gateway in another AZ.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No metadata file created | File was not uploaded under `incoming/` (check spelling and case) |
| Metadata file created but no email | SNS subscription not confirmed (check spam, or the topic's Subscriptions tab) |
| Lambda times out in logs | Private route table is not routing `0.0.0.0/0` to the NAT Gateway |
| `AccessDenied` in logs | Check the Lambda execution role's inline policy |

## Cleanup

The NAT Gateway is billed hourly, so delete the stack when you are finished. The bucket must be emptied first:

```bash
aws s3 rm s3://<bucket-name> --recursive
aws cloudformation delete-stack --stack-name file-processing
```

## Deliverables

- `template.yaml`: CloudFormation template
- `architecture-diagram.png`: architecture diagram
- `TA2-submission-report.pdf`: (In Google Classroom) execution report with screenshots (stack `CREATE_COMPLETE`, test upload, Lambda trigger, SNS email)

## Author
[Himanshu Balani](https://himanshubalani.com) – Cloud Computing / 15
