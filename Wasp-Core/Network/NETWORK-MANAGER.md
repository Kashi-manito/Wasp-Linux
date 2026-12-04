# Wasp Network Manager

**Status:** Planned  
**Project:** Wasp Linux  
**Component:** Wasp Core

## 1. Overview

Wasp Network Manager will provide a unified interface for managing wired and wireless network connections.

It will use NetworkManager as its underlying network management service while providing Wasp-specific monitoring, configuration, diagnostics, and optimization features.

## 2. Core Architecture

- NetworkManager integration
- Wasp Network user interface
- Centralized network configuration
- Secure connection management
- Hardware-aware network profiles

Wasp Network will not replace NetworkManager or native Linux networking components.

## 3. Features

### Connection Management
- Wi-Fi network discovery and connection
- Ethernet connection management
- Saved network management
- Automatic connection preferences
- Connection status monitoring

### Network Monitoring
- Download and upload speed
- Latency monitoring
- Packet loss monitoring
- Connection stability
- Network interface information

### Diagnostics
- Connection troubleshooting
- DNS diagnostics
- Gateway connectivity tests
- Network interface diagnostics
- Clear error reporting

### Gaming and Download Optimization
- Connection stability profiles
- Latency monitoring
- Traffic prioritization where supported
- Download performance monitoring

Optimizations must not promise lower latency when the network or server is the limiting factor.

### VPN Integration
- Integration with compatible VPN services
- WireGuard support
- Connection status monitoring
- Optional kill switch integration

## 4. Profiles

- Performance
- Balanced
- Gaming
- Power Saving

Profiles must respect hardware capabilities and user configuration.

## 5. Security

- Secure storage of connection credentials
- Permission-controlled configuration
- Secure DNS options
- Integration with Wasp Security
- No unauthorized network configuration changes

## 6. Development Status

This component is planned and has not been implemented.