# Wasp Installer Partition Manager

**Status:** Planned — Not Implemented

## 1. Purpose

The Partition Manager will prepare storage devices for Wasp Linux installation.

## 2. Supported Partition Tables

- GPT.
- MBR for compatible legacy BIOS installations, subject to bootloader validation.

GPT will be the recommended layout for UEFI systems.

## 3. Installation Options

- Use an entire selected disk.
- Install alongside an existing operating system when supported.
- Manual partition configuration.
- Reuse existing compatible partitions.
- Create a custom partition layout.

## 4. UEFI Layout

A UEFI installation will require a compatible EFI System Partition.

The installer must validate its filesystem, size, mount configuration, and compatibility before proceeding.

## 5. Manual Partitioning

Advanced users may configure:

- EFI System Partition.
- Root partition.
- Home partition.
- Swap partition or swap file configuration.
- Additional data partitions.

## 6. Safety Requirements

- Clearly identify the selected physical disk.
- Display all planned destructive operations.
- Require explicit confirmation before formatting or deleting partitions.
- Never silently overwrite another operating system.
- Detect mounted or in-use partitions.
- Validate the final partition layout.

## 7. Compatibility

Partitioning must account for existing installations, firmware mode, filesystem requirements, and bootloader limitations.

## 8. Integration

The module will integrate with the filesystem manager, encryption manager, and bootloader manager.