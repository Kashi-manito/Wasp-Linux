# Wasp Installer Network Setup

**Status:** Planned — Not Implemented

## 1. Purpose

Network Setup will provide optional network configuration during installation.

## 2. Supported Connections

- Ethernet.
- Wi-Fi.
- Supported wireless adapters.

## 3. Configuration

Users should be able to:

- Connect to a wireless network.
- Configure supported network settings.
- Verify internet connectivity.
- Continue installation without internet when offline installation resources are available.

## 4. Authentication

Wi-Fi passwords and other network credentials must be handled securely.

Credentials must not be written to installation logs.

## 5. Package Downloads

When internet access is available, the installer may retrieve required packages from official Wasp repositories.

All downloaded packages must undergo signature and integrity verification.

## 6. Failure Handling

If a connection fails, the installer must provide useful diagnostics and allow the user to retry or continue offline when possible.

## 7. Security

Network configuration must use established Linux networking components.

## 8. Integration

The module will integrate with NetworkManager, Wasp Network Manager, and the package installation system.