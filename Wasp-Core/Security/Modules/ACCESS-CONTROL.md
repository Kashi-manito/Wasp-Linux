# Wasp Access Control

**Status:** Planned — Not Implemented  
**Component:** Wasp Core Security

## 1. Purpose

Wasp Access Control will manage user permissions, administrative privileges, and access to protected system resources.

## 2. User Privileges

The system will distinguish between:

- Standard users.
- Administrative users.
- System services.
- Restricted application processes.

Daily activities must not require administrator privileges unnecessarily.

## 3. Privilege Elevation

Administrative actions will use established Linux privilege-management mechanisms, such as polkit and sudo.

The system must:

- Request authorization when required.
- Explain why elevated privileges are needed.
- Avoid unnecessary persistent administrator sessions.
- Record relevant administrative actions.
- Reject unauthorized privilege requests.

## 4. File Permissions

Wasp will preserve native Linux ownership, groups, permissions, and access-control lists where supported.

The interface may simplify permission management without hiding important security information.

## 5. Service Permissions

System services must run with the minimum privileges necessary for their functions.

Where practical, systemd service hardening options will be used.

## 6. Security Requirements

- Enforce least privilege.
- Prevent unauthorized access to protected resources.
- Preserve root account protections.
- Validate permission changes.
- Avoid insecure default permissions.
- Never silently grant administrative privileges.

## 7. Integration

Wasp Access Control will integrate with polkit, sudo, systemd, Wasp Control Center, and Wasp Security Manager.