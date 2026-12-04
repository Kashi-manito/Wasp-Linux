# Wasp Disk Encryption

**Status:** Planned — Not Implemented  
**Component:** Wasp Core Security  
**Primary Technology:** Linux Unified Key Setup (LUKS)

## 1. Purpose

Wasp Disk Encryption will protect user data and sensitive system information against unauthorized access when a storage device is lost, stolen, or accessed outside its intended environment.

## 2. Technology

The initial implementation will use LUKS, preferably LUKS2 where supported.

Encryption will be handled by established Linux storage technologies rather than a proprietary encryption implementation.

## 3. Installation Support

The Wasp installer should offer:

- Full system encryption.
- Encrypted root and home storage layouts where appropriate.
- Unencrypted installation when explicitly selected.
- Support for encrypted Btrfs and EXT4 installation layouts.
- Clear explanations of encryption consequences.

## 4. Authentication

Users will be able to configure an encryption passphrase.

Key management must avoid storing recovery secrets in unsafe locations.

## 5. Recovery

The system should provide clear guidance for securely backing up recovery information.

Lost encryption keys or passphrases may make data permanently inaccessible. Wasp must communicate this risk before installation.

## 6. Performance

Encryption overhead should be measured on both older and modern hardware.

Hardware acceleration may be used when available and supported.

## 7. Security Requirements

- Use established cryptographic implementations.
- Avoid custom cryptographic algorithms.
- Protect encryption keys.
- Never transmit recovery secrets without explicit authorization.
- Clearly distinguish encrypted and unencrypted storage.

## 8. Integration

Wasp Disk Encryption will integrate with the installer, initramfs, cryptsetup, systemd, Wasp Recovery, and supported filesystem configurations.