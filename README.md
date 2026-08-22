# Serverless Event-Driven Application on AWS

![Status](https://img.shields.io/badge/Status-In%20Progress-f59e0b)
![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E)
![Python](https://img.shields.io/badge/Runtime-Python-3776AB)
![License](https://img.shields.io/badge/License-MIT-green)

A portfolio-ready serverless file-processing application that automatically reacts to file uploads. Amazon S3 generates an event, AWS Lambda processes the file, Amazon DynamoDB stores processing metadata, Amazon SNS sends notifications, and Amazon CloudWatch provides logs and monitoring.

## Project Objective

Build a secure, scalable, event-driven workflow without provisioning or maintaining servers. The project demonstrates serverless computing, AWS service integration, event automation, least-privilege IAM, observability, and cost-conscious cloud design.

## Architecture

```mermaid
flowchart LR
    U[User] -->|Uploads file| S3[Amazon S3]
    S3 -->|Object-created event| L[AWS Lambda]
    L -->|Stores status| D[Amazon DynamoDB]
    L -->|Publishes result| N[Amazon SNS]
    L -->|Logs and metrics| C[Amazon CloudWatch]
    N --> E[Email notification]
```

## Event Flow

1. A user uploads a file to the S3 input bucket.
2. S3 generates an object-created event.
3. The event invokes the Lambda file-processing function.
4. Lambda validates the event and extracts file metadata.
5. Lambda records the processing status in DynamoDB.
6. Lambda publishes a success or failure message to SNS.
7. SNS sends an email notification to the confirmed subscriber.
8. CloudWatch captures logs, metrics, and errors.

## AWS Services

| Service | Purpose |
|---|---|
| Amazon S3 | Stores uploaded files and emits object-created events |
| AWS Lambda | Runs the file-processing logic without managing servers |
| Amazon DynamoDB | Stores file metadata and processing status |
| Amazon SNS | Publishes processing notifications |
| Amazon CloudWatch | Captures logs, metrics, and alarms |
| AWS IAM | Controls permissions between services |
| Amazon EventBridge | Optional extension for advanced event routing |
| Amazon API Gateway | Optional extension for API-based uploads and status checks |

## Planned Repository Structure

```text
.
├── architecture/
│   └── serverless-architecture.png
├── docs/
│   ├── deployment-guide.md
│   └── interview-guide.md
├── infrastructure/
│   └── template.yaml
├── lambda/
│   └── file_processor.py
├── sample-files/
│   └── sample.txt
├── screenshots/
├── .gitignore
├── LICENSE
└── README.md
```

Files and evidence will be added as each stage is implemented and verified.

## Implementation Stages

- [x] Create the GitHub repository
- [ ] Create the S3 input bucket
- [ ] Create the DynamoDB table
- [ ] Create the SNS topic and confirm the email subscription
- [ ] Create the Lambda execution role using least privilege
- [ ] Build and deploy the Lambda function
- [ ] Configure the S3 event notification
- [ ] Test the complete event-driven workflow
- [ ] Configure CloudWatch monitoring and alarms
- [ ] Add infrastructure as code
- [ ] Add architecture diagram and verified screenshots
- [ ] Complete deployment and interview documentation

## Security Practices

- Keep S3 Block Public Access enabled
- Use least-privilege IAM permissions
- Enable encryption at rest where applicable
- Avoid storing credentials or secrets in source code
- Validate uploaded object information before processing
- Use CloudWatch logs and alarms for operational visibility

## Testing Plan

The completed workflow will be tested by uploading a sample file and verifying:

- The S3 object upload succeeds
- Lambda is invoked exactly as expected
- DynamoDB receives the processing record
- SNS sends the notification
- CloudWatch captures execution logs
- Failure scenarios produce useful logs and alerts

## Cost Considerations

This project uses usage-based AWS services and is designed for low-cost portfolio testing. Resources will be reviewed and unnecessary test data will be removed after validation. AWS pricing and Free Tier eligibility depend on the account, Region, and current AWS terms.

## Real-World Use Cases

- Image and document processing
- Invoice validation
- Media-transcoding workflows
- Security-log analysis
- Order and payment notifications
- IoT event processing
- Automated data pipelines

## Current Status

**In Progress** — repository foundation completed. AWS resources and verified evidence will be added during implementation.

## Author

**ARRA SHIVA RAM TEJA**  
Cloud and DevOps Engineer

## License

This project is licensed under the MIT License.
