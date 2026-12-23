# AWS Backup & Disaster Recovery Platform

A hands-on AWS cloud project demonstrating automated backup, disaster recovery, data restoration, monitoring, event-driven notifications, Lambda automation, and audit logging.

## Project Overview

This project implements a practical backup and disaster recovery workflow using AWS services. It uses an EC2-hosted application with data stored on an additional EBS volume, protects that data using AWS Backup, and validates recovery by restoring a new EBS volume and verifying data integrity.

It also integrates EventBridge, SNS, Lambda, S3, CloudWatch, and CloudTrail to provide automated reporting, monitoring, notifications, and auditing.

**Project type:** Learning / Hands-on Cloud Infrastructure Project  
**AWS Region:** Asia Pacific (Mumbai) — `ap-south-1`  
**Operating System:** Ubuntu Server 26.04 LTS

## Architecture

```mermaid
flowchart TD
    A["EC2 Instance - Ubuntu"] --> B["EBS Data Volume"]
    B --> C["ShopSphere Sample Data"]
    C --> D["AWS Backup Plan"]
    D --> E["Backup Vault"]
    E --> F["Recovery Point"]
    F --> G["Restore to New EBS Volume"]
    G --> H["Read-only Data Verification"]

    D --> I["AWS Backup Job State Change"]
    I --> J["Amazon EventBridge"]
    J --> K["Amazon SNS - Email Notification"]
    J --> L["AWS Lambda"]
    L --> M["Amazon S3 - Automated JSON Reports"]

    A --> N["Amazon CloudWatch"]
    N --> O["Dashboard and Alarms"]

    P["AWS CloudTrail"] --> Q["S3 Audit Log Bucket"]
```

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the Ubuntu application server |
| Amazon EBS | Provides persistent application data storage |
| AWS Backup | Creates and manages scheduled backups |
| Backup Vault | Stores recovery points |
| Amazon S3 | Stores backup, restore, automation, and audit reports |
| Amazon CloudWatch | Monitors EC2 metrics and alarms |
| Amazon EventBridge | Detects AWS Backup job state changes |
| Amazon SNS | Sends email notifications |
| AWS Lambda | Generates automated backup reports |
| AWS CloudTrail | Records AWS account API activity |
| AWS IAM | Controls service permissions and access |

## Implementation — 12 Phases

### Phase 1 — IAM and Permissions
- Created an EC2 IAM role.
- Configured trust relationships and permissions.
- Attached the role to the EC2 instance.
- Verified role-based AWS CLI access.

### Phase 2 — EC2 Setup
- Launched an Ubuntu EC2 instance.
- Installed and configured AWS CLI.
- Configured server access and application environment.

### Phase 3 — EBS Storage
- Created an additional 8 GiB gp3 EBS volume.
- Attached it to the EC2 instance.
- Formatted it with ext4.
- Mounted it at `/data/backup`.
- Configured persistent mounting through `/etc/fstab`.

### Phase 4 — AWS Backup Configuration
- Created the `Backup-DR-Vault` backup vault.
- Created a backup plan named `Backup-DR-Plan`.
- Configured a daily backup schedule.
- Set a seven-day retention period.

### Phase 5 — Backup Assignment and Execution
- Created a resource assignment for the EBS data volume.
- Configured the AWS Backup service role.
- Executed scheduled and on-demand backups.
- Verified completed recovery points.

### Phase 6 — Disaster Recovery and Restoration
- Restored a recovery point to a new EBS volume.
- Attached the restored volume to EC2.
- Mounted the restored filesystem in read-only mode.
- Verified recovered application data using SHA-256 checksums.

**Latest restoration verification:**

| Dataset | Recovered records |
|---|---:|
| Customers | 12 |
| Products | 8 |
| Orders | 1,039 |
| Traffic | 90 |
| **Total** | **1,149** |

All four files were readable and their SHA-256 prefixes matched the original dataset.

### Phase 7 — S3 Reports
Created a private S3 bucket for project reports.

Organized reports into:
- `backup-reports/`
- `restore-reports/`
- `disaster-recovery-reports/`

Uploaded backup recovery point details, restore verification results, and disaster recovery summaries.

### Phase 8 — CloudWatch Monitoring
Created a CloudWatch dashboard named `Backup-DR-Monitoring-Dashboard`.

Dashboard widgets:
- CPU utilization
- EC2 status checks
- Network traffic
- EBS read/write activity

Configured two alarms:
- High CPU utilization alarm (70% threshold).
- EC2 status check failure alarm.

Both alarms were verified in the OK state during final testing.

### Phase 9 — EventBridge and SNS
- Created an SNS topic named `Backup-DR-Notifications`.
- Confirmed the email subscription.
- Created an EventBridge rule for AWS Backup job state changes.
- Configured notifications for completed and failed backup jobs.
- Connected the rule to SNS and Lambda.
- Verified an actual backup completion email.

### Phase 10 — Lambda Automation
Created a Lambda function named `Backup-DR-Automation` using Python.

The function:
- Receives AWS Backup job events.
- Extracts backup job details.
- Generates a JSON report.
- Uploads the report to S3.
- Writes execution information to CloudWatch Logs.

Verified the function with a test event and an actual completed backup job.

### Phase 11 — CloudTrail Auditing
- Created a multi-region CloudTrail trail named `Backup-DR-Audit-Trail`.
- Enabled management read and write events.
- Configured S3 log delivery.
- Enabled log file validation.
- Verified CloudTrail event history and delivered audit log files.

CloudTrail was used to inspect AWS API operations such as volume creation and attachment. Operating-system-level mount and unmount commands are not directly recorded as CloudTrail API events.

### Phase 12 — Final Testing and Documentation
- Created a fresh backup recovery point.
- Restored the latest recovery point to a new EBS volume.
- Verified all recovered datasets and checksums.
- Checked S3 reports.
- Verified CloudWatch dashboard and alarms.
- Verified EventBridge targets and SNS subscription.
- Verified Lambda execution and generated report.
- Verified CloudTrail logging.
- Prepared this GitHub documentation.

## Sample Data Verification

The project uses a fictional ShopSphere dataset stored on the EBS data volume.

Verification command:

```bash
SHOPSPHERE_DATA_DIR=/mnt/shopsphere-restore-latest/shopsphere-data \
./venv/bin/python scripts/verify_data.py
```

Expected verification summary:

```text
customers.json       12 records
products.json         8 records
orders.json        1039 records
traffic.json         90 records

OK: all data files are readable and consistent.
```

## Security Considerations

- Used IAM roles instead of embedding AWS credentials in application code.
- Kept S3 buckets private.
- Used restricted S3 object permissions for report uploads.
- Mounted restored filesystems read-only during verification.
- Enabled CloudTrail log file validation.
- Avoided storing credentials, access keys, and account-specific identifiers in this repository.

## Cost Considerations

This project was designed as a low-cost learning environment.

- Used small gp3 EBS volumes.
- Configured seven-day backup retention.
- Avoided unnecessary always-on infrastructure.
- Used Lambda for event-driven report generation.
- Monitored AWS resource usage and storage costs.

**Important:** EC2 stop operations do not stop charges for attached EBS volumes, snapshots, AWS Backup recovery points, S3 storage, or other billable resources.

## Project Limitations

This is a hands-on learning project, not a production-ready disaster recovery platform.

- Backups are stored in the configured AWS region; cross-region disaster recovery was not implemented.
- The project uses a single EC2 application server.
- Application-level high availability and automatic failover were not implemented.
- Monitoring and alerting cover selected metrics and events.
- Linux filesystem mount operations require OS-level monitoring if they need to be audited.

## Skills Demonstrated

- AWS EC2 and EBS administration
- AWS Backup and restore workflows
- Linux storage and filesystem management
- IAM roles and policies
- S3 report storage
- CloudWatch dashboards and alarms
- EventBridge event-driven architecture
- SNS email notifications
- Python and AWS Lambda automation
- CloudTrail auditing
- AWS CLI and Git/GitHub
- Disaster recovery validation and documentation

## Repository

[View the project on GitHub](https://github.com/Pratham104530/AWS-Backup-Disaster-Recovery-Platform)

## Disclaimer

This project was created for educational and practical cloud engineering experience. Resource names, configurations, and architecture are documented for learning purposes. Do not use this configuration as a production disaster recovery design without additional security, resilience, testing, and cost reviews.

## 📸 Project Screenshots

### AWS Infrastructure
![EC2 Instance](screenshots/AWS%20EC2.png)
![AWS Backup Recovery Points](screenshots/AWS%20recovery%20points.png)

### Monitoring
![CloudWatch Dashboard](screenshots/AWS%20CloudWatch.png)
![CloudWatch Alarms](screenshots/AWS%20Alarm.png)

### Automation
![EventBridge Event Pattern](screenshots/AWS%20Eventbridge%20event%20pattern.png)
![EventBridge Targets](screenshots/AWS%20Eventbridge%20targets.png)
![Lambda Function](screenshots/AWS%20Lambda.png)

### Storage and Auditing
![S3 Reports](screenshots/AWS%20S3.png)
![CloudTrail Audit](screenshots/AWS%20Cloudtrail%20audit.png)
![CloudTrail Audit Details](screenshots/AWS%20Cloudtrail%20audit%201.png)

### Disaster Recovery
![Disaster Recovery Test](screenshots/AWS%20Disaster%20Recovery.png)
