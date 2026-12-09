# Hetzner Backup – Portable Server Recovery

## Project Overview

This project demonstrates a portable backup and recovery solution for a Hetzner Cloud Server running Ubuntu 24.04 and WordPress.

The objective was to create a downloadable backup image that could be restored outside Hetzner Cloud, with Oracle VirtualBox used as the local recovery environment.

## Objectives

- Create a backup directly from the Hetzner server with root access.
- Store the backup as a downloadable file.
- Restore the system on a local Linux virtual machine.
- Verify that the restored operating system and hosted services can start.

## Research and Selected Solution

Several approaches were considered during the research:

- GNU `dd` with gzip for full-disk imaging.
- Filesystem-level backup using tools such as `rsync` and `tar`.
- Relax-and-Recover (ReaR) for system recovery.

**Relax-and-Recover (ReaR) 2.7** was selected for the practical implementation. It creates bootable recovery media and supports filesystem-level backup.

## Technologies Used

- Hetzner Cloud Server
- Ubuntu Server 24.04.5 LTS
- Relax-and-Recover (ReaR) 2.7
- NETFS backup method
- ISO recovery image
- Oracle VirtualBox 7.2.6
- Ubuntu virtual machine
- Apache, PHP, MySQL and WordPress

## Backup Procedure

The backup was created directly on the Hetzner server using the root account.

ReaR was configured to:

1. Generate a bootable ISO recovery image.
2. Create a compressed backup archive using the NETFS method.
3. Include the system files and application data.
4. Exclude the secondary disk mounted at `/mnt/sdb`.

The generated ISO contained the recovery environment and the compressed backup archive. The archive passed the gzip integrity test.

The ISO was transferred to the local computer for recovery testing.

## Recovery Procedure

The recovery process was tested in Oracle VirtualBox using the following configuration:

- RAM: 4 GB
- CPUs: 2
- Virtual disk: 50 GB
- Network: NAT

The recovery procedure was:

1. Boot the virtual machine from the ReaR ISO.
2. Start the recovery process using `rear recover`.
3. Restore the backup archive to the virtual disk.
4. Install the GRUB2 bootloader.
5. Shut down the recovery environment and detach the ISO.
6. Boot the restored system from the virtual disk.

The restoration completed successfully, and the restored Ubuntu system booted independently of the recovery ISO.

## Verification Results

The following checks were performed on the restored virtual machine:

- Ubuntu 24.04.5 LTS booted successfully.
- MySQL service was active and running.
- Apache service was active and running.
- PHP was installed and the Apache PHP module was loaded.
- WordPress application files were present in `/var/www/html`.
- A local HTTPS request returned **HTTP 200 OK**.

These checks demonstrate that the restored system and its web services started successfully.

## Recovery Screenshots

### VirtualBox Recovery VM

![VirtualBox VM configuration](docs/images/virtualbox-vm-setup.png)

### ReaR Recovery Environment

![ReaR recovery environment](docs/images/rear-recovery-environment.png)

### Successful Restoration

![ReaR restoration completed](docs/images/rear-restoration-completed.png)

### Apache and WordPress Files

![Apache and WordPress verification](docs/images/apache-wordpress-files-verified.png)

### WordPress HTTPS Response

![WordPress HTTPS 200 OK](docs/images/wordpress-https-200-ok.png)

## Limitations and Considerations

The original root password was unavailable after restoration, so a new password was set using the ReaR recovery environment and `chroot`. This change was made only to the local VirtualBox instance and did not affect the original Hetzner server.

The MySQL data directory was included in the backup while the database service was running. However, database consistency at the exact time of backup was not independently verified because no database quiescing or application-aware backup procedure was confirmed.

The restored services responded successfully, but further application-level and database-integrity testing would be required before using this method as a production backup solution.

## Conclusion

The practical test demonstrated that a ReaR backup created on a Hetzner Cloud Server can be transferred to a local computer and restored in Oracle VirtualBox.

The restored Ubuntu system booted from its virtual disk, and the Apache, MySQL and WordPress components passed the initial verification checks.

This demonstrates a portable recovery approach that does not depend on restoring the server within Hetzner Cloud.