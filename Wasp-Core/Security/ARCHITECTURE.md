# Wasp Security — Security Architecture

**Status:** Planned  
**Version:** 1.0  
**Project:** Wasp Linux

## 1. Purpose

Wasp Security defines the security architecture of Wasp Linux.

Its goal is to protect system integrity, user data, installed packages, network connections, and system services while maintaining good performance.

Security must be enabled by default and designed to work across both Wasp editions.

## 2. Security Principles

Wasp Security will follow these principles:

- Secure by default.
- Least privilege.
- Defense in depth.
- Package integrity verification.
- Transparent security controls.
- Minimal attack surface.
- User control without disabling mandatory safeguards.

## 3. Package Security

All packages distributed through official Wasp repositories must have cryptographic signatures.

The package security system must:

- Verify package signatures.
- Validate trusted signing keys.
- Check package integrity.
- Reject invalid or untrusted signatures.
- Protect against unauthorized package modifications.
- Support secure key rotation.

Signature verification is mandatory and cannot be silently disabled through security profiles.

## 4. Repository Security

Official repositories must use secure communication and trusted package metadata.

Repository infrastructure must support:

- Authenticated package metadata.
- Cryptographic signatures.
- Integrity verification.
- Secure repository updates.
- Protection against unauthorized modifications.
- Controlled package promotion between Testing and Stable.

## 5. Firewall

Wasp Linux will use nftables as its primary firewall framework.

The firewall system must support:

- IPv4 and IPv6.
- Incoming and outgoing traffic rules.
- Application-aware configuration where supported.
- Persistent firewall rules.
- Network profile integration.
- Clear rule management through the Wasp interface.

The system must avoid conflicting firewall managers.

## 6. Security Profiles

Wasp Security will provide configurable protection profiles.

### Basic

A simplified interface for users who want straightforward security controls.

### Advanced

More detailed controls for experienced users.

### Custom

Allows users to configure supported security options individually.

Mandatory protections, including official package signature verification, must remain enabled in every profile.

## 7. Service and Permission Security

Wasp Security will coordinate with systemd and native Linux security mechanisms.

It must:

- Preserve essential system services.
- Avoid unnecessary privileged processes.
- Apply least-privilege principles.
- Restrict access to sensitive operations.
- Monitor relevant service failures.
- Avoid weakening system protections for performance gains.

## 8. Application Security

Wasp Linux will support application isolation where technically appropriate.

Planned capabilities include:

- Flatpak sandboxing.
- Permission management.
- Controlled access to user files.
- Network access controls where supported.
- Secure application installation.

## 9. Network Security

Network security will integrate with NetworkManager and nftables.

Planned capabilities include:

- Secure network configuration.
- Firewall profile management.
- Network diagnostics.
- VPN integration.
- Protection against unauthorized network access.

## 10. Security Updates

Wasp Security will integrate with the Wasp Update Manager.

It must:
- Identify security-related updates.
- Notify users about important security fixes.
- Respect Stable and Testing channels.
- Verify package signatures before installation.
- Maintain update history.

## 11. Logging and Auditing

The system will record relevant security events.

Logs may include:
- Package signature failures.
- Authentication failures.
- Firewall configuration changes.
- Privileged operations.
- Relevant service security events.

Access to sensitive logs must be controlled.

## 12. Performance and Compatibility

Security mechanisms must be designed to minimize unnecessary resource consumption.

Both Wasp Performance and Wasp Gaming must retain the mandatory security baseline.

Performance optimizations must never silently remove essential protections.

## 13. Development and Testing

Security components must undergo:

- Unit testing.
- Integration testing.
- Permission validation.
- Package verification testing.
- Firewall testing.
- Security review.
- Compatibility testing.

Critical security issues must be resolved before official release.

## 14. Development Status

This document describes the planned Wasp Security architecture.

No Wasp Security components have been implemented yet.