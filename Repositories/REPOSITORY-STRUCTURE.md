# Wasp Linux — Repository Structure

**Status:** Planned  
**Version:** 1.0  
**Project:** Wasp Linux

## 1. Purpose

This document defines the official package repository architecture of Wasp Linux.

The repository system will organize packages by purpose and release channel.

## 2. Repository Categories

### 2.1 Wasp Core

Contains essential system packages:

- Core system components.
- Kernel packages.
- System libraries.
- Wasp Core modules.
- Boot and system utilities.

### 2.2 Wasp Apps

Contains user applications and utilities:

- Official Wasp applications.
- Desktop applications.
- System utilities.
- Productivity tools.
- Gaming applications and tools.

### 2.3 Wasp Drivers

Contains hardware support packages:

- GPU drivers.
- Network drivers.
- Audio drivers.
- Peripheral drivers.
- Hardware firmware.

## 3. Release Channels

### Stable

The Stable channel contains tested and approved packages.

It is intended for normal system use and reliability.

### Testing

The Testing channel contains packages undergoing validation before potential Stable release.

Packages must pass the required tests before promotion.

## 4. Edition Profiles

Wasp Performance and Wasp Gaming will share the official repository infrastructure.

Edition differences will be handled through package selection and configuration profiles.

This avoids unnecessary package duplication.

## 5. Package Security

All packages in official repositories must:

- Have valid cryptographic signatures.
- Pass integrity verification.
- Use trusted signing keys.
- Include valid package metadata.
- Be protected against unauthorized modification.

Invalid signatures must cause package rejection.

These protections are mandatory.

## 6. Repository Maintenance

The repository infrastructure must support:

- Package version management.
- Dependency metadata.
- Package updates.
- Stable and Testing promotion.
- Removal of obsolete packages.
- Repository integrity checks.
- Secure signing key management.

## 7. Repository Layout

The logical repository structure will be:

- Core / Stable
- Core / Testing
- Apps / Stable
- Apps / Testing
- Drivers / Stable
- Drivers / Testing

## 8. Development Status

This document describes the planned repository architecture.

The official repositories have not been implemented yet.