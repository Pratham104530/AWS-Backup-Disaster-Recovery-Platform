# Implementation Guide

## 1. Environment

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services |
| AWS Region | Asia Pacific (Mumbai) — `ap-south-1` |
| Operating System | Ubuntu Server 26.04 LTS |
| EC2 Instance Type | `t3.micro` |
| Root EBS Volume | 8 GiB |
| Data EBS Volume | 8 GiB gp3 |
| Filesystem | ext4 |
| Data Mount Point | `/data/backup` |

## 2. IAM Configuration

Created an EC2 instance role named `EC2-Backup-DR-Role`.

The role provides the EC2 instance with permissions required for selected AWS operations without embedding long-term AWS credentials in application code.

Configured the trust relationship and attached the role to the EC2 instance.

## 3. EC2 and Linux Configuration

- Launched an Ubuntu EC2 instance.
- Installed and configured the application environment.
- Configured AWS CLI access using the EC2 instance role.
- Deployed the ShopSphere Flask application.
- Configured the application as a systemd service.
- Used Nginx as the web server.

## 4. EBS Storage Configuration

Created an additional 8 GiB gp3 EBS volume.

Linux storage configuration:

- Filesystem: ext4
- Mount point: `/data/backup`
- Persistent mount configuration: `/etc/fstab`

The application data is stored separately from the EC2 root filesystem.

## 5. AWS Backup Configuration

Created the following resources:

| Resource | Name |
|---|---|
| Backup vault | `Backup-DR-Vault` |
| Backup plan | `Backup-DR-Plan` |
| Backup rule | `Daily-Backup-Rule` |
| Resource assignment | `ShopSphere-EBS-Assignment` |

Backup configuration:

- Schedule: Daily at 07:30
- Time zone: Asia/Calcutta
- Retention: 7 days
- Backup resource: ShopSphere EBS data volume

Verified completed recovery points in the backup vault.

## 6. Amazon S3 Configuration

Created a private S3 bucket for project reports.

Configured separate prefixes for:

- `backup-reports/`
- `restore-reports/`
- `disaster-recovery-reports/`
- `backup-reports/lambda-automation/`

Uploaded backup recovery point details, restore verification results and disaster recovery summaries.

Configured restricted S3 permissions for automated report uploads.

## 7. CloudWatch Configuration

Created the dashboard:

`Backup-DR-Monitoring-Dashboard`

Configured four monitoring widgets:

1. CPU utilization
2. EC2 status checks
3. Network traffic
4. EBS read/write activity

Created two alarms:

- High CPU utilization alarm with a 70% threshold.
- EC2 status-check failure alarm.

Both alarms were verified in the OK state during final testing.

## 8. EventBridge and SNS Configuration

Created the SNS topic:

`Backup-DR-Notifications`

Confirmed the email subscription.

Created the EventBridge rule:

`Backup-DR-Backup-Job-Notifications`

Configured it to detect AWS Backup job state changes and forward matching events to:

- Amazon SNS
- AWS Lambda

Verified an actual backup completion notification.

## 9. Lambda Automation

Created the Python Lambda function:

`Backup-DR-Automation`

The function processes AWS Backup job events, generates JSON reports and uploads them to S3.

Configured an execution role with logging permissions and restricted S3 object upload permissions.

Verified successful execution using a test event and an actual backup job event.

## 10. CloudTrail Configuration

Created a multi-region trail:

`Backup-DR-Audit-Trail`

Enabled management read and write events, S3 log delivery and log file validation.

Verified CloudTrail event history and delivered audit log files.

## 11. Cost Management

The project was designed to minimize unnecessary infrastructure costs.

- Used small EC2 and EBS resources.
- Configured seven-day backup retention.
- Stopped the EC2 instance when it was not needed for demonstrations.
- Reviewed AWS billing and resource usage.
- Retained awareness of ongoing EBS, snapshot, backup and S3 storage costs.

## 12. Implementation Result

The completed environment demonstrates:

- Scheduled EBS backups.
- Recovery point management.
- EBS volume restoration.
- Data integrity verification.
- Automated backup reporting.
- Email notifications.
- Infrastructure monitoring.
- AWS API auditing.

This implementation provides practical experience with AWS infrastructure, backup administration, Linux storage management and event-driven automation.
