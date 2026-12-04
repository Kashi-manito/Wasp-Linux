# Wasp Audio

**Status:** Planned  
**Project:** Wasp Linux  
**Component:** Wasp Core

## 1. Overview

Wasp Audio will provide a centralized audio management interface based on PipeWire.

It will simplify audio device management while preserving compatibility with standard Linux audio applications.

## 2. Architecture

- PipeWire as the audio engine
- WirePlumber for session and device management
- PipeWire PulseAudio compatibility
- Wasp Audio graphical interface

## 3. Features

### Device Management
- Audio output selection
- Microphone and input selection
- Headphone and speaker management
- Device connection status
- Default device configuration

### Audio Controls
- Master volume
- Per-application volume
- Microphone volume
- Audio profiles
- Equalizer where supported
- Input and output monitoring

### Gaming and Multimedia
- Gaming audio profiles
- Headphone profiles
- Low-latency configuration where supported
- Application-specific audio settings

### Bluetooth Audio
- Integration with BlueZ
- Bluetooth audio device selection
- Supported codec and profile information

## 4. Security

- Application audio permissions where supported
- Secure device access
- Integration with native Linux audio permissions

## 5. Development Status

This component is planned and has not been implemented.