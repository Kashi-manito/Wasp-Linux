# Wasp Package Signing

**Status:** Planned — Not Implemented

## 1. Purpose

Package Signing will protect official Wasp packages and repository metadata through cryptographic signatures.

## 2. Signing Requirements

Every package distributed through official Wasp repositories must be cryptographically signed.

Repository metadata must also be protected according to the selected Pacman repository-signing model.

## 3. Key Management

Signing keys must:

- Be generated using established cryptographic tools.
- Be stored in restricted environments.
- Never be embedded in public source repositories.
- Have documented rotation and revocation procedures.
- Be backed up securely.

## 4. Build Separation

Compilation environments must not automatically receive unrestricted access to production signing keys.

Signing should occur in a controlled release process after build validation.

## 5. Verification

Official package installation must reject invalid or untrusted signatures according to the mandatory security policy.

## 6. Recovery

The project must document procedures for compromised keys, key rotation, revocation, and repository recovery.

## 7. Integration

Package Signing will integrate with Package Builder, Repository Publisher, Pacman, and Wasp Security Manager.