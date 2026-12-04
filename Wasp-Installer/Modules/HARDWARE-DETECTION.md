# Wasp Installer Hardware Detection

**Status:** Planned — Not Implemented

## 1. Purpose

Hardware Detection will identify system components and determine installation compatibility.

## 2. Detection Scope

- CPU architecture and capabilities.
- Available RAM.
- GPU vendors and devices.
- Storage devices.
- Network adapters.
- Audio controllers.
- USB controllers.
- UEFI or legacy boot environment.
- Secure Boot state.
- Available hardware sensors when supported.

## 3. Hardware Compatibility

The installer will verify that the system meets minimum requirements and warn about unsupported or limited hardware.

The initial target architecture is x86-64.

## 4. Driver Preparation

Hardware information will help select appropriate drivers and firmware packages from trusted repositories.

Proprietary drivers must be handled according to their licenses and distribution requirements.

## 5. Safety

Detection must not modify firmware settings or hardware configuration without explicit authorization.

## 6. Reporting

The installer will provide a hardware summary and identify components that may require additional configuration after installation.

## 7. Performance

Detection should use lightweight system interfaces and avoid unnecessary repeated scans.

## 8. Integration

Hardware Detection will integrate with Wasp Core Hardware Manager, the driver repository, and the installer package-selection system.