# Wasp Release Testing

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

Release Testing defines the validation activities required before Wasp packages, installation images, and system updates are published.

## 2. Testing Principles

- Test both Wasp editions.
- Validate supported hardware configurations.
- Prioritize essential system functionality.
- Record test results.
- Revalidate after relevant changes.
- Block releases when mandatory tests fail.

## 3. Test Categories

### Build Validation

- Source verification.
- Toolchain validation.
- Dependency checks.
- Build completion.
- Package integrity.

### Installation Testing

- Bootable ISO verification.
- Installer startup.
- Disk partitioning.
- EXT4 installation.
- Btrfs installation.
- Optional disk encryption.
- Bootloader installation.
- First boot.

### System Testing

- Kernel startup.
- systemd service behavior.
- Network connectivity.
- Audio functionality.
- Graphics and display.
- Storage access.
- User authentication.
- Desktop functionality.

### Update Testing

- Package installation.
- Package upgrades.
- Dependency transitions.
- Interrupted transaction recovery.
- Kernel update behavior.
- Update history recording.

### Security Testing

- Package signature verification.
- Repository trust validation.
- Access-control behavior.
- Firewall functionality.
- Security update validation.

### Performance Testing

- Idle memory consumption.
- Boot behavior.
- CPU usage.
- Disk activity.
- Application responsiveness.
- Gaming-related functionality.

Performance comparisons must use documented hardware and test conditions.

## 4. Edition Validation

Performance and Gaming must be tested separately.

Performance testing must emphasize modest hardware and resource efficiency.

Gaming testing must emphasize graphics drivers, gaming dependencies, and supported gaming workflows.

## 5. Regression Testing

Fixes must be tested against the original defect and relevant surrounding functionality.

Previously passing critical tests must be repeated when changes could affect them.

## 6. Test Reports

Each report must include:

- Test identifier.
- Tested version and build.
- Edition and hardware configuration.
- Test procedure.
- Result.
- Relevant logs.
- Known limitations.

## 7. Release Gates

Mandatory release tests must pass before Stable publication.

Failures must be documented, evaluated, and resolved or formally treated according to release policy.

## 8. Project Status

The testing framework is planned and has not yet been implemented.