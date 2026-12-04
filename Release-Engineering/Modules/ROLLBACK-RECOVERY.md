# Wasp Rollback and Recovery Policy

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

This document defines how Wasp Linux handles failed updates, regressions, and system recovery.

## 2. Design Principles

- Protect user data.
- Avoid destructive automatic recovery.
- Preserve system integrity.
- Explain recovery options clearly.
- Record recovery actions.
- Prefer supported package-manager operations.

## 3. Update Failure Detection

The update process should detect:

- Package installation failures.
- Dependency conflicts.
- Interrupted transactions.
- Missing or invalid package files.
- Boot failures associated with recent changes.
- Critical regressions reported after installation.

## 4. Package Rollback

Where supported, users should be able to reinstall a previously available package version.

Rollback must account for dependencies, configuration changes, and database consistency.

Downgrading packages without checking compatibility must not be presented as universally safe.

## 5. Btrfs Snapshots

On Btrfs installations, Wasp Recovery may integrate with a supported snapshot mechanism.

Snapshots can help restore system state, but they must not be treated as a replacement for independent backups.

Snapshot creation and restoration must account for subvolumes, boot configuration, and data outside the snapshot.

## 6. EXT4 Recovery

EXT4 installations must provide an alternative recovery strategy.

This may include recovery media, package repair, configuration backups, and documented system restoration procedures.

The distribution must clearly explain that EXT4 does not provide the same native snapshot workflow as Btrfs.

## 7. Boot Recovery

Wasp Recovery should provide tools to diagnose boot problems and restore supported boot configurations.

Users must receive clear information before bootloader or system configuration changes are applied.

## 8. User Confirmation

Potentially destructive operations require explicit confirmation.

Recovery tools must not silently delete user files or format storage devices.

## 9. Recovery Records

Recovery actions should be recorded, including timestamps, affected components, selected operations, and outcomes.

## 10. Project Status

Rollback and Recovery integration is planned and has not yet been implemented.