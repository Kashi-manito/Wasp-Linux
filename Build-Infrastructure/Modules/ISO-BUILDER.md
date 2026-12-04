# Wasp ISO Builder

**Status:** Planned — Not Implemented

## 1. Purpose

The ISO Builder will assemble bootable Wasp Linux installation images.

## 2. ISO Editions

The system will generate:

- Wasp Performance ISO.
- Wasp Gaming ISO.

Both images will use the same core installation architecture and Wasp Installer.

## 3. Image Contents

Each image may contain:

- Linux kernel.
- Initramfs.
- systemd-boot-compatible installation media boot configuration where applicable.
- Wasp Installer.
- Required firmware.
- Live environment.
- Edition-specific package selections.
- Installation documentation.

## 4. Image Construction

ISO generation must use controlled package inputs and recorded build configurations.

The process must not include unapproved packages or unverified artifacts.

## 5. Boot Compatibility

The builder must validate supported UEFI boot configurations and document any legacy BIOS limitations.

Secure Boot support must only be advertised after the complete signing and verification chain has been tested.

## 6. Validation

Generated images must undergo:

- Integrity verification.
- Boot tests.
- Installer launch tests.
- Hardware compatibility tests.
- Installation tests in virtual machines and supported physical hardware.

## 7. Image Metadata

Each ISO must identify its edition, release version, architecture, build date, and source revision.

## 8. Integration

ISO Builder will integrate with Repository Publisher, Package Signing, Wasp Installer, and Build Validation.