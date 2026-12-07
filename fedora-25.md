# Fedora Installation

This was last verified on Fedora 25.  Use a Fedora Everything ISO.

## Partitioning

### Primary Disk Partition Layout

| Mount Point | Size | Filesystem | Purpose |
| --- | --- | --- | --- |
| /boot | 2 GiB | ext4 | Boot Filesystem |
| /boot/efi | 1 GiB | EFI System Partition | EFI System Partition |
| vgroot (sub-volumes below) | Remaining Space | Btrfs | System / Data |

### Primary Disk Btrfs Subvolumes

These should all be created as flat siblings.

| Mount Point | Name | Purpose |
| --- | --- | --- |
| / | @ | Root filesystem |
| /home | @home | Personal files and settings |
| /.snapshots | @snapshots_root | Root Snapshots |
| /var/log | @var_log | Logs to be preserved across snapshot rollback |

## Software Selection

### Base Environment

Select Fedora Custom Operation System

### Additional software for Selected Environment

Generally don't select anything.  If this is a VM you can select "Guest Agents".

## Other Settings

Set a hostname (fqdn).

Setup NTP to your correct timezone.

Enable root account and set a secure password.  DO NOT Allow root SSH login with password.

Create regular user with secure password.  Give admin privileges.
