# Wasp Core — Module Specifications

**Status:** Planned  
**Version:** 1.0  
**Project:** Wasp Linux

## 1. Purpose

This document defines the responsibilities, boundaries, and interactions of the Wasp Core modules.

Wasp Core will use an independent modular architecture coordinated by the Wasp Core Manager.

All modules must prioritize performance, security, maintainability, and compatibility with standard Linux components.

## 2. Wasp Core Manager

The Wasp Core Manager is the central userspace coordination layer.

Responsibilities:
- Coordinate communication between Wasp modules.
- Manage shared system configuration.
- Load edition-specific profiles.
- Monitor Wasp services and module status.
- Coordinate system events.
- Record relevant errors and diagnostic information.

The manager must not replace the Linux kernel, systemd, or established Linux services.

## 3. Core Modules

### 3.1 Kernel Manager

Responsibilities:
- Manage supported kernel configurations.
- Support LTS and Stable kernel branches.
- Apply edition-specific kernel settings.
- Coordinate kernel updates.
- Validate Wasp kernel patches.
- Provide kernel information and diagnostics.

### 3.2 Hardware Manager

Responsibilities:
- Detect hardware components.
- Identify available drivers and firmware.
- Coordinate hardware configuration.
- Monitor hardware status.
- Support CPU, GPU, memory, storage, and peripherals.
- Apply hardware-aware configuration profiles.

### 3.3 Security Manager

Responsibilities:
- Coordinate system security policies.
- Manage trusted repository keys.
- Enforce package signature verification.
- Support firewall configuration through nftables.
- Coordinate security profiles.
- Monitor relevant security events.

Mandatory package signature verification and integrity protection must never be silently disabled.

### 3.4 Package Manager

Responsibilities:
- Integrate with Pacman.
- Coordinate package installation and removal.
- Manage package metadata and dependencies.
- Integrate official repositories.
- Support Stable and Testing channels.
- Coordinate package updates and integrity checks.

### 3.5 Service Manager

Responsibilities:
- Coordinate Wasp-specific background services.
- Detect unnecessary service activity.
- Apply edition-specific service profiles.
- Monitor service status.
- Preserve essential Linux and security services.

System service lifecycle management remains under systemd.

### 3.6 Power Manager

Responsibilities:
- Coordinate Performance, Balanced, and Power Saving profiles.
- Integrate with native Linux power-management mechanisms.
- Apply hardware-aware CPU and power settings.
- Coordinate laptop battery management.
- Integrate with KDE power management.

## 4. Module Communication

Modules must communicate through documented interfaces.

Design requirements:
- Clear interface definitions.
- Permission-controlled operations.
- Input validation.
- Error reporting.
- Minimal inter-module dependencies.
- Compatibility between supported module versions.

The Wasp Core Manager coordinates communication without forcing every module to depend directly on every other module.

## 5. Edition Profiles

Wasp Performance and Wasp Gaming will share the same Wasp Core architecture.

Their differences will be defined through configuration profiles and selected package collections.

### Wasp Performance
- Lower background resource consumption.
- Conservative memory usage.
- Hardware-aware performance settings.
- Minimal unnecessary services.

### Wasp Gaming
- Gaming-oriented configuration.
- GPU and driver optimizations.
- Gaming compatibility components.
- Workload-aware performance settings.

## 6. Reliability and Security

All modules must:
- Validate configuration before applying changes.
- Handle errors without corrupting system state.
- Use controlled permissions.
- Produce useful diagnostic logs.
- Preserve essential system protections.
- Avoid unnecessary resource consumption.

## 7. Development and Testing

Each module must have:
- Documented responsibilities.
- Defined interfaces.
- Unit tests.
- Integration tests where applicable.
- Compatibility tests.
- Performance testing.

Modules must be validated before being included in official releases.

## 8. Development Status

This document describes the planned architecture.

No Wasp Core modules have been implemented yet.