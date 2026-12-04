# Wasp Hardware Manager — Architecture

**Status:** Planned  
**Version:** 1.0  
**Project:** Wasp Linux

## 1. Purpose

The Wasp Hardware Manager is responsible for detecting, identifying, monitoring, and coordinating hardware configuration across Wasp Linux.

It will use native Linux hardware interfaces and integrate with specialized Wasp components.

## 2. Supported Hardware Categories

The Hardware Manager will identify and coordinate:

- CPUs.
- GPUs.
- RAM.
- Motherboards and chipsets.
- Storage devices.
- Network adapters.
- Audio devices.
- USB peripherals.
- Bluetooth devices.
- Cameras and webcams.
- Printers and scanners.
- Sensors and cooling systems.
- Laptop batteries.

Hardware support will depend on Linux kernel drivers, firmware availability, and device compatibility.

## 3. Hardware Detection

The manager will use established Linux interfaces and utilities to identify hardware.

Potential information sources include:

- `/sys`.
- `/proc`.
- PCI subsystem.
- USB subsystem.
- udev.
- DMI and SMBIOS information.

Detection must avoid unnecessary polling and excessive resource consumption.

## 4. Driver Management

The manager will identify suitable drivers for supported hardware.

It must:
- Detect available kernel drivers.
- Identify missing firmware where possible.
- Report unsupported devices.
- Coordinate driver installation through Pacman.
- Validate driver compatibility.
- Account for proprietary driver licensing.

Driver installation must require appropriate authorization.

## 5. CPU Management

The CPU module will provide:

- Processor identification.
- Core and thread information.
- Frequency monitoring where supported.
- Temperature monitoring where available.
- Power-management integration.
- Wasp Power profile coordination.

## 6. GPU Management

The GPU module will identify NVIDIA, AMD, and Intel graphics hardware.

Planned capabilities:

- Driver identification.
- GPU usage monitoring.
- Temperature and frequency monitoring where supported.
- VRAM monitoring where available.
- Gaming profile integration.
- Hardware acceleration diagnostics.

## 7. Memory Management

The memory module will monitor:

- Total RAM.
- Used and available RAM.
- Swap usage.
- Memory pressure.
- ZRAM or Zswap status.

It will coordinate with Wasp Core memory-management policies.

## 8. Storage Management

The storage module will identify:

- SATA devices.
- NVMe devices.
- SSDs.
- HDDs.
- Removable storage.

It will provide device information, health monitoring where supported, and integration with appropriate storage policies.

## 9. Network and Peripheral Integration

The Hardware Manager will coordinate device detection with:

- Wasp Network.
- Wasp Audio.
- Wasp Bluetooth.
- Wasp USB.
- Wasp Devices.
- Wasp Camera.
- Wasp Print.

Specialized components will remain responsible for their own device-management interfaces.

## 10. Sensors and Cooling

The manager will detect available temperature and fan sensors.

It will coordinate with Wasp Cooling to provide monitoring and supported fan-control functionality.

Hardware and firmware thermal protections must never be bypassed.

## 11. Laptop Support

Laptop detection will include supported battery and power information.

The manager will integrate with Wasp Battery and Wasp Power.

## 12. Hardware Profiles

The manager will support hardware-aware configuration profiles.

Profiles must consider:
- Available hardware.
- System capabilities.
- Power requirements.
- Thermal limits.
- Selected Wasp edition.

## 13. Security and Permissions

Hardware configuration changes must use controlled privileges.

The manager must validate operations, protect sensitive interfaces, and avoid unnecessary privileged background processes.

## 14. Testing

Hardware Manager must undergo:

- Hardware detection tests.
- Driver compatibility tests.
- Monitoring accuracy tests.
- Resource consumption tests.
- Laptop compatibility tests.
- Integration tests with Wasp Core modules.

## 15. Development Status

This document describes the planned Wasp Hardware Manager architecture.

The component has not been implemented yet.