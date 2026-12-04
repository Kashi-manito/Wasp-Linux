# Wasp Installer Bootloader Manager

**Status:** Planned — Not Implemented  
**Primary Bootloader:** systemd-boot

## 1. Purpose

The Bootloader Manager will configure the boot process for Wasp Linux.

## 2. Primary Technology

Wasp Linux will use systemd-boot as its planned default boot manager on compatible UEFI systems.

## 3. Configuration

The module will configure:

- EFI System Partition.
- Bootloader installation.
- Kernel boot entries.
- Initramfs images.
- Kernel command-line parameters.
- Default boot entry.
- Boot entry validation.

## 4. Kernel Support

The installer must support the planned Wasp kernel options:

- LTS kernel.
- Stable kernel.

The selected kernel must have a valid initramfs and boot entry.

## 5. Secure Boot

Where Secure Boot is enabled, the installer must validate the required signing and verification chain.

It must not claim Secure Boot compatibility without testing the complete boot chain.

## 6. Multiple Operating Systems

The installer should avoid overwriting unrelated boot entries and provide a safe approach to dual-boot configurations.

## 7. Recovery

If bootloader configuration fails, the installer must provide diagnostics and a recovery path.

## 8. Integration

The Bootloader Manager will integrate with systemd-boot, initramfs generation, Wasp Kernel Manager, and Wasp Recovery.