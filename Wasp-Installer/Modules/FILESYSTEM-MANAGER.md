# Wasp Installer Filesystem Manager

**Status:** Planned — Not Implemented

## 1. Purpose

The Filesystem Manager will create and configure supported filesystems during installation.

## 2. Supported Filesystems

- EXT4
- Btrfs

Both will be officially supported installation choices.

## 3. EXT4

EXT4 will provide a reliable and straightforward installation option.

The installer will configure mount points and filesystem parameters using conservative defaults.

## 4. Btrfs

Btrfs will provide advanced storage features, including:

- Subvolumes.
- Filesystem checks.
- Snapshot compatibility.
- Compression options where appropriate.

The default subvolume layout must be documented and tested with Wasp Recovery.

## 5. Mount Configuration

The installer will generate and validate the system mount configuration.

It must correctly configure root, EFI, home, and other selected partitions.

## 6. SSD and HDD Support

Storage configuration should account for SSD, NVMe, and HDD devices.

Periodic TRIM should be enabled for compatible SSDs through established Linux mechanisms.

## 7. Safety

Filesystem creation and formatting are destructive operations and require explicit confirmation.

## 8. Integration

The Filesystem Manager will integrate with Partition Manager, Disk Encryption, Wasp Recovery, and systemd.