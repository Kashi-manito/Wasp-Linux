# Wasp Hardware Compatibility Testing

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

This document defines how Wasp Linux hardware support will be evaluated across supported computers and peripherals.

## 2. Hardware Categories

Testing should cover:

- x86-64 processors.
- Integrated and dedicated graphics.
- AMD, Intel, and NVIDIA GPUs.
- RAM configurations.
- SATA and NVMe storage.
- Wired and wireless network adapters.
- Bluetooth adapters.
- Audio devices.
- Keyboards and mice.
- Game controllers.
- Displays and webcams.
- Printers and scanners.
- Laptop batteries and power controls.

## 3. Hardware Matrix

WQA should maintain a hardware compatibility matrix containing:

- Manufacturer and model.
- Hardware identifiers.
- Relevant firmware information.
- Kernel version.
- Driver and firmware versions.
- Tested Wasp edition.
- Test date.
- Compatibility status.
- Known limitations.

## 4. Compatibility Status

Use clearly defined classifications:

- **Supported:** passed applicable tests.
- **Partially Supported:** works with documented limitations.
- **Untested:** no sufficient validation has been performed.
- **Unsupported:** known incompatibility or unavailable required functionality.

Untested hardware must never be advertised as fully supported.

## 5. Older Hardware

Testing must include representative modest systems, particularly configurations near the project's 4 GB RAM target.

Resource usage and essential functionality must be evaluated together.

## 6. Driver Validation

Driver selection must consider licensing, upstream support, firmware requirements, stability, and hardware compatibility.

Proprietary drivers require explicit documentation and appropriate distribution handling.

## 7. Physical Testing

Virtual machines can validate selected device interfaces but cannot replace physical testing of firmware, GPUs, wireless adapters, battery behavior, and other hardware-specific features.

## 8. Project Status

The compatibility lab and hardware database are planned and have not yet been implemented.