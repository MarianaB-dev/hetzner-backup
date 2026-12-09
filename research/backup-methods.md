
# Hetzner Backup – Technical Research

## 1. Project Overview

The goal of this project is to develop a reliable and portable backup solution for a Hetzner Cloud Server running Ubuntu 24.04 and WordPress.

The backup must be downloadable as a file and restorable on a Linux system outside Hetzner Cloud.

The primary target environment for restoration is a local VirtualBox virtual machine.

The restored system should retain its operating system, installed software, configurations, services, and WordPress installation with minimal adjustments.

## 2. Backup Requirements

The proposed solution must meet the following requirements:

1. Full root access to the original Hetzner server.
2. Backup creation initiated directly from the server.
3. Backup stored as a downloadable file.
4. Restoration possible outside Hetzner Cloud.
5. Compatibility with a local VirtualBox Linux virtual machine.
6. Preservation of the operating system, applications, configurations, and data.
7. Minimal configuration changes after restoration.

## 3. Possible Backup Approaches

### 3.1 Full Disk Imaging

Full disk imaging creates a sector-level copy of a disk or block device.

Possible tools:
- GNU dd
- Partclone
- Clonezilla

Advantages:
- Can preserve partition tables and filesystem structures.
- Can provide a close copy of the original system.
- Suitable for full-system recovery.

Limitations:
- May require special handling of virtual disks and partition layouts.
- A raw image can be large.
- Hardware and boot configuration may need adjustment.

### 3.2 Filesystem-Level Backup

Filesystem-level backup copies files and directories while preserving important filesystem metadata.

Possible tools:
- rsync
- tar

Advantages:
- Flexible backup and restoration.
- Can exclude temporary or unnecessary files.
- Can be transferred efficiently over SSH.

Limitations:
- Does not automatically preserve the complete disk partition layout.
- Bootloader and system recovery configuration may require additional steps.

### 3.3 Bare-Metal Recovery

Bare-metal recovery aims to restore an entire operating system onto a new or empty machine.

Possible tool:
- Relax-and-Recover (ReaR)

Advantages:
- Designed for system recovery.
- Can generate recovery media.
- Supports restoration to different hardware configurations.

Limitations:
- Requires configuration and testing.
- Compatibility with the original server and target virtual machine must be verified.

## 4. Initial Research Conclusion

Several approaches may satisfy the project requirements.

Full disk imaging offers a close representation of the original server, while filesystem-level backup provides more flexibility.

Bare-metal recovery tools may simplify the restoration process.

Further research and practical testing are required before selecting the final solution.

## 5. Research of Specific Tools and Methods

### 5.1 GNU dd and gzip

The dd utility can create a raw image of a block device. Combined with gzip, it can compress the image during data transfer.

A documented approach for Hetzner Cloud involves:

1. Creating a Hetzner snapshot.
2. Creating a temporary server from that snapshot.
3. Booting the temporary server into Rescue Mode.
4. Copying the complete disk using dd.
5. Compressing the disk image using gzip.
6. Transferring the resulting file to local storage.

An important consideration is to image the entire disk rather than only one partition when a bootable system image is required.

The resulting raw image can be converted into a VirtualBox-compatible VDI image.

Advantages:
- Simple command-line tools.
- No commercial software required.
- Produces a portable raw disk image.
- Suitable for VirtualBox conversion.

Limitations:
- Requires careful handling of disk devices.
- Imaging a running filesystem may produce an inconsistent backup.
- Restoration may require bootloader and UUID adjustments.

### 5.2 Relax-and-Recover (ReaR)

ReaR is an open-source Linux disaster recovery framework.

It creates bootable recovery media and supports different backup methods, including tar, rsync and block-level cloning.

It supports Ubuntu 24.04 and can help restore systems to different hardware configurations.

Advantages:
- Designed for Linux disaster recovery.
- Supports bootable ISO recovery media.
- Supports different hardware and virtualization environments.
- Offers flexible backup methods.

Limitations:
- Requires configuration and testing.
- Hardware differences may require manual adjustments.
- It is a recovery framework rather than a standalone disk-image export utility.

### 5.3 Clonezilla

Clonezilla is an open-source disk imaging and cloning solution.

It can save and restore complete disk images, including partition tables and bootloader information.

Advantages:
- Supports full disk imaging.
- Supports image compression.
- Provides disk restoration functionality.
- Suitable for physical and virtual machine disk operations.

Limitations:
- Normally requires booting into Clonezilla Live.
- Direct integration with a running Hetzner Cloud server needs additional investigation.
- Hardware and boot configuration may require adjustments.

### 5.4 Hetzner Rescue System

Hetzner provides a Rescue System that allows administrators to access server disks independently of the installed operating system.

The system can be used to mount the original server's filesystem and transfer data using SSH, SCP or rsync.

This approach is particularly useful when the original operating system must not be running during the backup process.

### 5.5 Comparison and Initial Evaluation

| Method | Full disk image | VirtualBox restoration | Main consideration |
|---|---|---|---|
| dd + gzip | Yes | Yes, after conversion if needed | Disk consistency and manual configuration |
| ReaR | Through supported backup methods | Possible through recovery workflow | Configuration complexity |
| Clonezilla | Yes | Yes, through disk image restoration | Cloud boot environment |
| rsync | No, filesystem-level | Possible with additional system setup | Bootloader and partition reconstruction |

### 5.6 Research Sources

1. Hannes: Backing up Hetzner snapshots locally
   https://hannes.enjoys.it/blog/2023/07/backing-up-hetzner-snapshots-locally/

2. Reddit: Locally backup the backups on Hetzner Cloud?
   https://www.reddit.com/r/hetzner/comments/1ad1q7q/locally_backup_the_backups_on_hetzner_cloud/

3. ReaR official documentation
   https://relax-and-recover.org/documentation/

4. Clonezilla official documentation
   https://clonezilla.org/clonezilla-live-doc.php

5. Hetzner documentation: Backing up data
   https://docs.hetzner.com/cloud/servers/how-to-rescue/back-up-data/

### 5.7 Practical Outcome and Conclusion

Relax-and-Recover (ReaR) was selected for the practical implementation. A bootable ISO containing a compressed backup archive was successfully generated on the Hetzner server and transferred to local storage.

The ISO was booted in Oracle VirtualBox, and `rear recover` restored the Ubuntu system to a 50 GB virtual disk. The restored system booted independently of the recovery ISO. MySQL and Apache started successfully, WordPress files were present, and a local HTTPS request returned HTTP 200 OK.

MySQL data files were included in the backup, but database consistency at backup time was not independently verified because no database quiescing or application-aware backup procedure was confirmed. This remains a limitation for production use.