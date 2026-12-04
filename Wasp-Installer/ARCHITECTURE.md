# Wasp Installer Architecture

**Status:** Planned — Not Implemented  
**Project:** Wasp Linux

## 1. Purpose

Wasp Installer is the official installation system for Wasp Linux. It will guide users through hardware detection, disk preparation, system configuration, package installation, and initial setup.

## 2. Design Principles

- Simple installation workflow.
- Advanced configuration available when needed.
- Support for older and modern x86-64 hardware.
- Reliable installation and error recovery.
- Clear warnings before destructive operations.
- Minimal resource consumption.
- Shared installation architecture for both editions.

## 3. Main Components

- Installer UI
- Hardware Detection
- Storage Manager
- Partition Manager
- Filesystem Manager
- Encryption Manager
- Network Setup
- Edition Selector
- Package Installer
- Bootloader Manager
- User Setup
- Installation Validator

## 4. Installation Workflow

1. Boot installation environment.
2. Detect hardware and firmware.
3. Select language and keyboard layout.
4. Configure network if needed.
5. Select Wasp edition.
6. Select installation disk and partition layout.
7. Configure filesystem and optional encryption.
8. Create user account.
9. Install base system and selected packages.
10. Configure bootloader.
11. Validate installation.
12. Reboot into Wasp Linux.

## 5. Editions

The installer will support:

- Wasp Performance
- Wasp Gaming

Both editions will share the same base installation architecture and use different package selections and system profiles.

## 6. Reliability

The installer must validate every critical stage and provide useful error messages. It must not report success when essential installation steps fail.

## 7. Security

- Validate package signatures.
- Protect encryption secrets.
- Require confirmation before disk formatting.
- Avoid unnecessary administrative exposure.
- Preserve Secure Boot compatibility where supported.

## 8. Development

The installer must be modular, testable, and independent from the desktop interface wherever practical.