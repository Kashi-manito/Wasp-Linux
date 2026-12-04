# Wasp Store

**Status:** Planned  
**Project:** Wasp Linux  
**Component:** Wasp Apps

## 1. Overview

Wasp Store will be the official graphical application discovery and installation interface.

It will be based on KDE Discover and integrate with the Wasp package ecosystem.

## 2. Supported Formats

- Pacman packages
- Flatpak applications
- AppImage applications

Availability and installation behavior will depend on the configured repositories and supported integration tools.

## 3. Features

- Application discovery
- Search and categories
- Application descriptions
- Screenshots and icons
- Installation and removal
- Update management
- Installed application list
- Application ratings where a trusted data source exists

## 4. Package Sources

The Store will distinguish official Wasp repositories from third-party sources.

Official repository packages must have valid cryptographic signatures.

Third-party applications must display their source and trust status clearly.

## 5. Security

- Package signature verification
- Trusted repository configuration
- Clear permission information where available
- Confirmation before installation or removal
- No silent installation of untrusted software

## 6. Integration

- Wasp Package Manager
- Wasp Update Manager
- Pacman
- Flatpak
- AppImage support tools
- Wasp Notifications

## 7. Performance

The Store must load catalog information efficiently and avoid unnecessary background activity.

## 8. Development Status

This application is planned and has not been implemented.