# WASP LINUX
## Master Technical Plan

**Version:** 1.0  
**Date:** December 2026  
**Status:** Planned  
**Architecture:** x86-64

---

# 1. Project Overview

Wasp Linux is a custom Linux distribution designed with a focus on:

- Performance.
- Lightweight operation.
- Gaming.
- Older hardware compatibility.
- Customization.
- Security.
- Ease of use.

The minimum target is 4 GB of RAM, with support for x86-64 systems.

The project will provide two editions.

### Wasp Performance

Designed for older and resource-constrained computers.

- Lower RAM consumption.
- Reduced background processes.
- Lightweight desktop configuration.
- System responsiveness.
- Efficient hardware utilization.

### Wasp Gaming

Designed for gaming and more capable hardware.

- Gaming-oriented configurations.
- Appropriate GPU drivers.
- Gaming tools and utilities.
- Graphics performance optimizations.
- Compatibility technologies.

Both editions will share the same core architecture and repositories whenever possible.

# 2. System Foundation

- Linux From Scratch (LFS)-inspired build strategy.
- Package manager: Pacman.
- Init system: systemd.
- Boot manager: systemd-boot.
- Filesystems: EXT4 and Btrfs.
- Architecture: x86-64.
- Source-based component compilation.
- Official Linux kernel with Wasp-maintained patches and configurations.

The system will prioritize stable components and carefully tested updates.

# 3. Kernel and Performance

Wasp Core will provide:

- Edition-specific kernel configurations.
- Upstream Linux scheduler with tested optimizations.
- Adaptive RAM management.
- Intelligent ZRAM/Zswap selection.
- Adaptive CPU management.
- NVIDIA, AMD, and Intel GPU detection.
- SSD, HDD, SATA, and NVMe optimizations.
- Intelligent service initialization.
- Thermal monitoring.
- Network optimization.

Hardware and firmware thermal protections must never be disabled.

# 4. Power Management

A hybrid architecture combining native Linux power-management mechanisms with Wasp-specific interfaces.

Main application: Wasp Battery.

Features:
- Performance, Balanced, and Power Saving profiles.
- Battery monitoring.
- Battery health monitoring when supported.
- Battery life estimation.
- Laptop optimization.
- Display brightness management.
- KDE Power Management integration.

# 5. Wasp Desktop

Desktop environment based on KDE Plasma.

Main components:
- Wayland as the default session.
- XWayland for legacy X11 applications.
- SDDM as the display manager.
- PipeWire for audio.
- NetworkManager for networking.

### Visual Identity

Official colors:
- Yellow.
- Gold.
- Black.
- White.

Logo concept: a stylized yellow-and-black wasp with white wings and a prominent integrated letter W.

### Customization

- Dark and Light themes.
- Traditional bottom panel.
- Optional dock.
- Transparency effects.
- Widgets.
- Desktop effects.
- Custom theme editor.
- Minimalist, Modern, and Cinematic visual modes.

Official desktop components:
- Wasp Boot.
- Wasp Login.
- Wasp Lock.
- Wasp Notifications.
- Wasp Control Center.

# 6. Official Applications

| Application | Technology or Foundation |
|---|---|
| Wasp Files | Dolphin |
| Wasp Terminal | Konsole |
| Wasp Monitor | Custom application |
| Wasp Download | Custom application |
| Wasp Store | KDE Discover foundation |
| Wasp App Manager | Custom application |
| Wasp Recovery | Custom application |
| Wasp Print | CUPS + SANE |
| Wasp Bluetooth | BlueZ + BlueDevil |
| Wasp Camera | V4L2 + PipeWire |
| Wasp Audio | PipeWire |
| Wasp Network | NetworkManager |
| Wasp Devices | Linux device subsystems |
| Wasp Cooling | Native Linux hardware monitoring |

### Additional Applications

- Firefox with Wasp Secure configuration.
- uBlock Origin.
- Haruna media player.
- LibreOffice.
- Spectacle.
- Kooha.
- OBS Studio.
- Micro text editor.
- Spotify as an optional Flatpak application.

Wasp Terminal will use Fish as its default shell.

# 7. Package Management

Wasp Linux will support:

- Pacman.
- Flatpak.
- AppImage.

The official application store will be called Wasp Store.

Wasp App Manager will provide:

- Application installation and removal.
- Software updates.
- Permission management.
- Installation history.
- Dependency management.
- Support for all three package formats.

# 8. Repository Architecture

The repository architecture will combine purpose-based organization with release channels.

### Official Repositories

- Wasp Core: fundamental system components.
- Wasp Apps: applications.
- Wasp Drivers: drivers and firmware.

### Release Channels

- Stable.
- Testing.

Wasp Performance and Wasp Gaming will use edition-specific package profiles.

### Package Security

All packages in official repositories must have cryptographic signatures.

The system must:
- Verify package signatures.
- Verify package integrity.
- Protect trusted keys.
- Reject packages with invalid signatures.
- Prevent unauthorized package modifications.

These protections are mandatory and cannot be silently disabled through customization profiles.

# 9. System Updates

Wasp will provide its own update manager integrated with Pacman.

Features:
- Automatic update checks.
- User notifications.
- User-controlled installation.
- Update history.
- Stable and Testing channel support.
- No unexpected system reboots.

# 10. Security and Recovery

### Firewall

nftables will be the primary firewall framework, supporting IPv4 and IPv6.

### Wasp Recovery

A graphical recovery environment providing:

- Btrfs snapshots.
- System restoration.
- Boot repair.
- Package recovery.
- Alternative backup and restoration mechanisms for EXT4.

# 11. Windows Compatibility

Wasp Linux aims to provide the highest practical compatibility with Windows applications and games.

The compatibility layer will use:

- Wine.
- Proton.
- DXVK.
- VKD3D-Proton.

Planned features:
- Automatic application detection.
- Suitable compatibility version selection.
- Dependency installation.
- Isolated application prefixes.
- Per-application configurations.
- Hardware-aware optimizations.
- Compatibility status indicators.

Universal compatibility cannot be guaranteed. Some applications and games may remain unsupported due to anti-cheat systems, DRM, proprietary drivers, or Windows-specific technologies.

Virtual machines may provide an alternative for certain applications.

# 12. Wasp Build System (WBS)

WBS will be the official build system responsible for source compilation, dependency management, package creation, and reproducible builds.

### Technology Stack

- Programming language: Rust.
- License: GPL-3.0.
- Interface: CLI + GUI.
- API: REST + gRPC.
- Default local database: SQLite.
- Optional shared infrastructure database: PostgreSQL.

### Architecture

A modular central core containing:

- Compilation module.
- Dependency module.
- Cache module.
- Security module.
- Package management module.
- API module.

### Features

- Intelligent parallel compilation.
- CPU and RAM resource management.
- Advanced build cache.
- Reproducible builds.
- Error reporting.
- Basic, Detailed, and Debug logging.
- Automated testing.
- Pacman integration.

### Plugin System

- Integrated official plugins.
- External plugins.
- Native Rust plugins.
- Isolated WASM plugins.
- Official SDK.
- Permission management and sandboxing.

### Graphical Interface

Simple mode by default and advanced mode providing:

- Graphs.
- Build process monitoring.
- Dependency visualization.
- Build statistics.
- Resource monitoring.

Interactive documentation will be integrated into the application.

# 13. Wasp VPN

Proposed proprietary VPN service based on WireGuard.

Initially planned server regions:
- Brazil.
- United States.
- Europe.

### Proposed Free Plan

- 50 GB monthly allowance.
- Manual renewal.
- Usage notifications.

### Proposed Paid Packages

- 25 GB: US$1.99.
- 50 GB: US$5.50.
- 100 GB: US$10.99.

Paid packages expire 30 days after purchase.

### Features

- Configurable Kill Switch.
- Manual server selection.
- Automatic suitable server selection.
- Dedicated application.
- KDE system tray integration.

**Important:** This service requires server infrastructure, funding, security audits, a privacy policy, billing infrastructure, and customer support. It is currently a proposal, not an operational service.

# 14. Customization and Branding

Wasp Linux will provide extensive customization without compromising system performance.

The official visual identity will use:

- Yellow.
- Gold.
- Black.
- White.

The official logo will feature the stylized Wasp design.

# 15. Development Strategy

Development is planned to begin around Christmas 2026.

### Proposed Development Phases

1. Development environment preparation.
2. Repository organization.
3. Wasp Core foundation.
4. Pacman integration.
5. Kernel configuration and integration.
6. Wasp Desktop development.
7. WBS development.
8. Official application development.
9. Security and recovery integration.
10. Gaming and compatibility integration.
11. Hardware testing.
12. ISO generation.

# 16. Project Principles

- Never sacrifice security for performance.
- Never promise universal compatibility.
- Never disable hardware thermal protections.
- Test updates before publication.
- Avoid unnecessary background services.
- Maintain comprehensive documentation.
- Prioritize stability.
- Clearly distinguish planned features from implemented features.

# 17. Current Project Status

**STATUS: PLANNING**

None of the features described in this document should be considered implemented merely because they are specified here.

This document will evolve as architectural decisions are finalized, development progresses, and testing is completed.

---

**WASP LINUX — Lightweight. Powerful. Yours.**