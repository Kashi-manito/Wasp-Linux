# Wasp Power Manager — Architecture

**Status:** Planned  
**Version:** 1.0  
**Project:** Wasp Linux

## 1. Purpose

Wasp Power Manager coordinates CPU power management, system power profiles, energy consumption, and hardware-aware performance settings.

## 2. Power Profiles

### Performance
- Prioritize system responsiveness.
- Allow higher CPU performance when appropriate.
- Optimize power settings for demanding workloads.
- Respect thermal and hardware limits.

### Balanced
- Balance performance and energy consumption.
- Adapt to workload intensity.
- Avoid unnecessary power consumption.

### Power Saving
- Reduce energy consumption.
- Prefer efficient CPU operating policies.
- Reduce unnecessary background activity.
- Extend laptop battery runtime where possible.

## 3. CPU Management

The system will integrate with native Linux CPU frequency and power-management mechanisms.

Planned capabilities:
- CPU frequency policy management.
- Hardware-aware power configuration.
- Workload-based adjustments.
- Temperature-aware behavior.
- Integration with supported CPU drivers.

## 4. Laptop Integration

Wasp Power Manager will coordinate with Wasp Battery.

It will support:
- Battery status monitoring.
- AC and battery power detection.
- Power profile switching.
- Battery-aware configuration.
- Integration with KDE power management.

## 5. Thermal Protection

The system must respect firmware and hardware thermal protections.

Power optimizations must never bypass temperature safety limits.

## 6. Edition Profiles

Wasp Performance and Wasp Gaming will use the same Power Manager with different default configurations.

## 7. User Interface

The graphical interface will provide:
- Power profile selection.
- Current power status.
- CPU power information.
- Battery information where available.
- Customizable supported settings.

## 8. Integration

Wasp Power Manager will integrate with:
- Wasp Core Manager.
- Wasp Hardware Manager.
- Wasp Battery.
- KDE Power Management.
- Native Linux power-management services.

It will coordinate existing mechanisms rather than unnecessarily replacing them.

## 9. Testing

Testing must cover:
- CPU power policies.
- Profile switching.
- Laptop battery behavior.
- Thermal safety.
- Resource consumption.
- Hardware compatibility.

## 10. Development Status

This document describes the planned Wasp Power Manager architecture.

The component has not been implemented yet.