# Disaster Recovery and Restore Procedure

## 1. Objective

The purpose of this test was to verify that data stored on an EBS volume could be recovered using an AWS Backup recovery point.

The restored volume was mounted separately and checked without modifying the original data volume.

## 2. Recovery Architecture

The recovery process follows these steps:

1. Select a completed recovery point in AWS Backup.
2. Restore the recovery point as a new EBS volume.
3. Attach the restored volume to the EC2 instance.
4. Identify the restored device in Linux.
5. Mount the restored filesystem in read-only mode.
6. Verify the recovered ShopSphere data.
7. Unmount and detach the temporary restored volume.

## 3. Restore from AWS Backup

1. Open the AWS Backup console in the `ap-south-1` region.
2. Navigate to the Backup vault `Backup-DR-Vault`.
3. Select a completed recovery point.
4. Choose the restore action.
5. Restore the recovery point as a new EBS volume.
6. Select the appropriate Availability Zone.
7. Wait until the restored volume becomes available.

The original EBS volume remains separate from the restored volume.

## 4. Attach and Identify the Restored Volume

Attach the restored EBS volume to the EC2 instance in the same Availability Zone.

Identify available disks:

```bash
lsblk
```

Inspect filesystem information:

```bash
sudo blkid
```

Identify the restored EBS device carefully before mounting it.

**Important:** The restored volume can have the same filesystem UUID as the original volume because it is a copy of that filesystem. Do not rely on the UUID alone to distinguish the two disks.

## 5. Mount the Restored Volume Safely

Create a temporary mount directory:

```bash
sudo mkdir -p /mnt/shopsphere-restore-latest
```

Mount the identified restored device in read-only mode:

```bash
sudo mount -o ro,noload /dev/nvme2n1 /mnt/shopsphere-restore-latest
```

The device name is an example from the lab. Confirm the actual restored device using `lsblk` before running the command.

Verify the mount:

```bash
findmnt /mnt/shopsphere-restore-latest
```

The mount options should indicate read-only access.

## 6. Verify Recovered Data

List the recovered files:

```bash
ls -lh /mnt/shopsphere-restore-latest/shopsphere-data/
```

Expected data files:

- `customers.json`
- `products.json`
- `orders.json`
- `traffic.json`

The restored dataset was checked against the expected project data:

| Dataset | Expected records |
|---|---:|
| Customers | 12 |
| Products | 8 |
| Orders | 1,039 |
| Traffic | 90 |
| **Total** | **1,149** |

The recovered data was readable and its integrity was verified using the project's data verification process and file hashes.

## 7. Complete the Recovery Test Safely

After verification:

Unmount the restored filesystem:

```bash
sudo umount /mnt/shopsphere-restore-latest
```

Confirm it is no longer mounted:

```bash
findmnt /mnt/shopsphere-restore-latest
```

No output indicates that the mount is no longer active.

Then detach the temporary restored volume through the EC2 console.

After confirming that the restored volume is no longer needed, it can be deleted to avoid unnecessary EBS storage charges.

**Never delete or detach the original data volume or the EC2 root volume during this cleanup.**

## 8. CloudTrail Audit Considerations

CloudTrail records AWS API operations such as:

- `CreateVolume`
- `AttachVolume`
- `DetachVolume`

However, Linux filesystem commands such as `mount` and `umount` are operating-system actions. They are not directly recorded as EC2 API events in CloudTrail.

## 9. Recovery Test Result

The restore test demonstrated that:

- A completed AWS Backup recovery point could be restored.
- A new EBS volume could be attached to the EC2 instance.
- The restored filesystem could be mounted separately in read-only mode.
- ShopSphere data files could be accessed and verified.
- The temporary restored volume could be unmounted and detached safely.

**Result:** The EBS restore and data verification procedure was successfully tested in the lab.

## 10. Limitations

This was a manual EBS restore test, not a fully automated disaster recovery failover.

The project demonstrates backup, recovery, data verification, monitoring and notification workflows. It does not currently provide automatic multi-region failover or a guaranteed recovery time objective (RTO) or recovery point objective (RPO).
