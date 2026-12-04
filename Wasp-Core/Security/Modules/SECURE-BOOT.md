# Wasp Secure Boot

**Status:** Planned — Not Implemented  
**Component:** Wasp Core Security

## 1. Purpose

Wasp Secure Boot will support verified boot chains on compatible UEFI systems, helping prevent unauthorized boot components from loading.

## 2. Compatibility

The system will target UEFI Secure Boot while preserving installation options for systems without Secure Boot support.

## 3. Boot Chain

The planned boot architecture will investigate:

- UEFI firmware verification.
- Signed bootloader binaries.
- Signed kernel images.
- Verified boot components where supported.
- Secure key enrollment and rotation.

## 4. systemd-boot

Because Wasp plans to use systemd-boot, its Secure Boot integration and signing requirements must be validated before release.

The project must not assume that every systemd-boot configuration automatically provides a complete verified boot chain.

## 5. Key Management

Wasp must document:

- Trusted key enrollment.
- Signing procedures.
- Key rotation.
- Recovery after key changes.
- Third-party driver and module signing implications.

## 6. Compatibility Trade-offs

Some proprietary drivers, custom kernels, and external modules may require additional signing procedures.

Users must receive clear explanations before changing Secure Boot settings.

## 7. Security Requirements

- Verify boot components where supported.
- Protect signing keys.
- Reject unauthorized signatures in enforced verification stages.
- Provide safe recovery procedures.
- Never claim verified boot protection when a component is not actually verified.

## 8. Integration

Wasp Secure Boot will integrate with the installer, systemd-boot, kernel packaging, Wasp Update Manager, and Wasp Recovery.