# Detailed System Architecture

## 1. Architecture Overview

The AWS Backup & Disaster Recovery Platform uses two connected workflows:

1. **Backup and recovery workflow:** Protects ShopSphere application data using Amazon EBS and AWS Backup.
2. **Monitoring and automation workflow:** Uses EventBridge, Lambda, SNS, CloudWatch and CloudTrail to automate reporting, notifications, monitoring and auditing.

## 2. Backup and Recovery Workflow

### Step 1 — Application Data Storage

- The ShopSphere sample application runs on an Ubuntu EC2 instance.
- Application data is stored on a separate 8 GiB gp3 EBS volume.
- The volume is mounted at `/data/backup`.
- Keeping application data separate from the root volume makes storage backup and restoration easier to manage.

### Step 2 — Scheduled Backup

- AWS Backup manages the scheduled backup process.
- A backup plan named `Backup-DR-Plan` runs daily at 07:30 Asia/Calcutta.
- The backup rule uses seven-day retention.
- The resource assignment identifies the EBS data volume to protect.
- Completed backups create recovery points in `Backup-DR-Vault`.

### Step 3 — Recovery Point Restoration

When recovery is required:

1. Select a completed recovery point in AWS Backup.
2. Start an EBS restore operation.
3. AWS Backup creates a new EBS volume.
4. Attach the restored volume to an EC2 instance.
5. Identify the Linux NVMe device.
6. Mount the restored filesystem separately from the original data volume.

### Step 4 — Data Integrity Verification

The restored filesystem is mounted read-only for verification.

The project uses a Python script:

` scripts/verify_data.py `

The verification checks four datasets:

| Dataset | Expected records |
|---|---:|
| Customers | 12 |
| Products | 8 |
| Orders | 1,039 |
| Traffic | 90 |
| **Total** | **1,149** |

SHA-256 checksums are compared against the original dataset to validate the recovered files.

## 3. Event-Driven Automation Workflow

### EventBridge

Amazon EventBridge monitors AWS Backup job state-change events.

The rule is named `Backup-DR-Backup-Job-Notifications`.

It matches events from:

- Source: `aws.backup`
- Detail type: `Backup Job State Change`

The configured states include completed, failed, partial, expired and aborted jobs.

### SNS Notification

EventBridge forwards matching backup events to the SNS topic:

`Backup-DR-Notifications`

The confirmed email subscription receives backup job notifications.

### Lambda Automation

EventBridge also invokes:

`Backup-DR-Automation`

The Lambda function:

1. Receives the backup job event.
2. Extracts relevant backup job information.
3. Generates a JSON report.
4. Uploads the report to Amazon S3.
5. Writes execution information to CloudWatch Logs.

### S3 Report Storage

Generated reports are stored in the private project S3 bucket under:

`backup-reports/lambda-automation/`

This provides a persistent record of automated backup reporting.

## 4. Monitoring and Alerting

Amazon CloudWatch provides monitoring for selected EC2 metrics.

The `Backup-DR-Monitoring-Dashboard` contains:

- CPU utilization
- EC2 status checks
- Network traffic
- EBS read/write activity

Two CloudWatch alarms monitor high CPU utilization and EC2 status-check failures.

The alarms use the SNS topic for email notifications when they enter the alarm state.

## 5. Audit Logging

AWS CloudTrail records AWS account API activity.

The trail `Backup-DR-Audit-Trail` is configured for:

- Multi-region management events
- Management read and write activity
- S3 log delivery
- Log file validation

CloudTrail helps investigate AWS API operations such as EBS volume creation and attachment.

**Important:** Linux filesystem operations such as `mount` and `umount` are operating-system-level actions. They are not directly recorded as CloudTrail management API events.

## 6. Architecture Boundaries and Limitations

- The project uses a single EC2 application server.
- Cross-region backup and recovery have not been implemented.
- Automatic application failover is not configured.
- CloudWatch monitors selected infrastructure metrics.
- Linux-level filesystem auditing requires separate operating-system monitoring.
- The project demonstrates backup and recovery workflows but is not a production-ready high-availability design.


## 8. Complete Architecture Diagram

```mermaid
flowchart TD
    A["ShopSphere Application"] --> B["Ubuntu EC2 Instance"]
    B --> C["EBS Data Volume"]
    C --> D["AWS Backup Plan"]
    D --> E["Backup Vault"]
    E --> F["Recovery Point"]
    F --> G["Restore as New EBS Volume"]
    G --> H["Read-only Mount and Data Verification"]

    D --> I["EventBridge"]
    I --> J["SNS Notifications"]
    I --> K["Lambda Automation"]
    K --> L["Amazon S3 Reports"]

    B --> M["Amazon CloudWatch"]
    M --> N["Dashboard and Alarms"]
    N --> J

    O["AWS CloudTrail"] --> P["S3 Audit Logs"]

    style E fill:#d9ead3,stroke:#38761d
    style K fill:#cfe2f3,stroke:#1155cc
    style H fill:#d9ead3,stroke:#38761d


## 7. Main Recovery Objective

The main objective is to demonstrate that application data stored on an EBS volume can be backed up, restored to a new volume and independently verified.

The successful recovery test validated 1,149 records across four datasets using SHA-256 checksum comparison.
