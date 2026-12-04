# Wasp Cooling

**Status:** Planned  
**Project:** Wasp Linux  
**Component:** Wasp Core

## 1. Overview

Wasp Cooling will provide hardware monitoring and thermal management features.

It will use native Linux hardware monitoring interfaces and only expose controls supported by the hardware and firmware.

## 2. Features

### Temperature Monitoring
- CPU temperature
- GPU temperature
- SSD temperature
- Available motherboard sensors
- Historical temperature information

### Cooling Profiles
- Quiet
- Balanced
- Maximum Cooling

### Fan Management
- Fan speed monitoring
- Fan curves where supported
- Manual control where supported
- Automatic thermal profiles

### Hardware Safety
- Respect firmware thermal limits
- Preserve emergency thermal protection
- Avoid unsafe fan configurations
- Never disable hardware safety mechanisms

## 3. Integration

- Wasp Monitor
- Wasp Power
- Wasp Hardware Manager
- KDE Plasma

## 4. Compatibility

Fan control depends on hardware, firmware, kernel drivers, and available interfaces.

Unsupported devices will retain their normal firmware-controlled behavior.

## 5. Development Status

This component is planned and has not been implemented.