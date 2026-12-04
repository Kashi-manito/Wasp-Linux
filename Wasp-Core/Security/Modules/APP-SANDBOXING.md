# Wasp Application Sandboxing

**Status:** Planned — Not Implemented  
**Component:** Wasp Core Security

## 1. Purpose

Wasp Application Sandboxing will isolate applications to reduce the impact of malicious behavior, vulnerabilities, and unauthorized access.

## 2. Supported Technologies

The system will prioritize established Linux isolation technologies:

- Flatpak sandboxing.
- Linux namespaces.
- seccomp filtering.
- Linux capabilities.
- Filesystem access restrictions.
- AppArmor or another selected Linux security framework, subject to compatibility testing.

## 3. Application Isolation

Where supported, applications will receive restricted access to:

- User files and directories.
- Cameras and microphones.
- Audio devices.
- Network connections.
- Removable storage.
- System services.
- Hardware devices.

## 4. Permission Management

Users will be able to review and modify application permissions through Wasp Control Center.

Permissions must follow the principle of least privilege.

## 5. Application Profiles

The system may provide:

- Standard application profile.
- Restricted application profile.
- Network-restricted profile.
- Custom profile.

## 6. Compatibility

Sandboxing must not unnecessarily break legitimate applications. When an application requires additional permissions, the system should explain the requirement and request user authorization.

## 7. Security Requirements

- Prevent unauthorized privilege escalation.
- Restrict access to sensitive resources.
- Validate permission changes.
- Keep isolation mechanisms independent from application interfaces.
- Preserve system-level security boundaries.

## 8. Performance

Sandboxing should have minimal overhead and use native kernel facilities whenever possible.

## 9. Integration

Wasp Sandboxing will integrate with Wasp App Manager, Wasp Store, Flatpak, Wasp Security Manager, and the Linux kernel.