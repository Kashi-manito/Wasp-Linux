# Wasp Installer Encryption Manager

**Status:** Planned — Not Implemented  
**Primary Technology:** LUKS2

## 1. Purpose

The Encryption Manager will configure encrypted storage during Wasp Linux installation.

## 2. Technology

The implementation will use established Linux encryption technologies, prioritizing LUKS2 through cryptsetup where supported.

No custom cryptographic algorithms will be developed.

## 3. Installation Options

- Full root storage encryption.
- Encrypted home storage where supported by the selected layout.
- Unencrypted installation.
- Advanced encryption configuration.

## 4. Authentication

Users will configure an encryption passphrase.

The installer must never log or transmit the passphrase.

## 5. Recovery Information

Users must receive clear instructions about recovery keys and secure backups.

Losing all valid encryption credentials may result in permanent data loss.

## 6. Boot Integration

Encrypted installations must correctly configure initramfs, crypttab, systemd, and the boot process.

## 7. Compatibility

The installer must validate the selected filesystem and partition layout before enabling encryption.

## 8. Security

- Protect secrets in memory and temporary storage.
- Avoid writing passphrases into logs.
- Use trusted cryptographic implementations.
- Explain encryption limitations before installation.

## 9. Integration

The module will integrate with Partition Manager, Filesystem Manager, Wasp Recovery, and the bootloader configuration.