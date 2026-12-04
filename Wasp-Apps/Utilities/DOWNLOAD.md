# Wasp Download

**Status:** Planned  
**Project:** Wasp Linux  
**Component:** Wasp Apps

## 1. Overview

Wasp Download will provide centralized download management.

## 2. Features

- Multiple simultaneous downloads
- Pause and resume
- Download queues
- Speed limits
- Progress monitoring
- Download history
- Destination folder selection
- Retry after connection failures

## 3. Reliability

The application should resume interrupted downloads when the remote server supports the required mechanisms.

It must verify completed downloads when checksums or trusted signatures are available.

## 4. Integration

- Wasp Notifications
- Wasp Files
- Wasp Network
- Web browsers through compatible integrations

## 5. User Controls

Users will be able to configure:

- Maximum simultaneous downloads
- Download speed limits
- Queue behavior
- Default download directory
- Notifications

## 6. Security

Downloaded files must not be executed automatically.

The application should display warnings for potentially dangerous file types and support integrity verification.

## 7. Development Status

This application is planned and has not been implemented.