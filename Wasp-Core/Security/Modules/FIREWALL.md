# Wasp Firewall

**Status:** Planned — Not Implemented  
**Component:** Wasp Core Security  
**Primary Technology:** nftables

## 1. Purpose

Wasp Firewall will provide centralized firewall management through a user-friendly interface while using nftables as its underlying packet-filtering engine.

## 2. Architecture

- nftables will be the primary firewall framework.
- IPv4 and IPv6 traffic will be supported.
- Firewall rules will be persistent across reboots.
- systemd will manage the firewall service lifecycle.
- Wasp Security Manager will coordinate firewall configuration.
- The system will not use iptables as its primary firewall architecture.

## 3. Firewall Profiles

The interface will provide:

- **Standard:** Balanced protection for everyday use.
- **Strict:** More restrictive incoming and outgoing traffic policies.
- **Gaming:** Carefully managed rules intended to preserve game connectivity.
- **Custom:** User-defined rules and exceptions.

Profiles must never silently disable essential security protections.

## 4. Rule Management

Users will be able to:

- View active firewall rules.
- Allow or block applications and services.
- Manage incoming and outgoing connections.
- Configure network-specific policies.
- Review rule changes and their history.
- Restore the default firewall configuration.

## 5. Network Awareness

The firewall may recognize trusted, public, and restricted networks. Network changes must not automatically create unsafe permissions.

## 6. Security Requirements

- Default-deny policies for unsolicited incoming connections.
- Explicit validation of user-created rules.
- Protection against unauthorized rule modification.
- Persistent and auditable configuration.
- Safe recovery from invalid configurations.

## 7. Performance

The firewall must have low resource consumption and avoid unnecessary background processing.

## 8. Integration

Wasp Firewall will integrate with Wasp Network Manager, Wasp Security Manager, systemd, and native Linux networking components.

## 9. Development Notes

All firewall rules must be tested before release. The interface must not directly replace nftables or bypass its security mechanisms.s