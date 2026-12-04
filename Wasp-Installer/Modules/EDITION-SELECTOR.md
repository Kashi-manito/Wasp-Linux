# Wasp Installer Edition Selector

**Status:** Planned — Not Implemented

## 1. Purpose

The Edition Selector will allow users to choose which Wasp Linux edition to install.

## 2. Available Editions

### Wasp Performance

Designed for older and modest hardware.

Priorities:

- Lower background resource consumption.
- Efficient memory usage.
- Lightweight default services.
- Responsive desktop behavior.
- Conservative visual effects.

### Wasp Gaming

Designed for gaming-focused systems.

Priorities:

- Gaming tools and integrations.
- Appropriate GPU drivers.
- Gaming compatibility components.
- Performance-oriented profiles.
- Gaming-related utilities.

## 3. Shared Architecture

Both editions will use:

- The same Wasp Core architecture.
- Shared official repositories.
- Common security mechanisms.
- Common package-management infrastructure.
- Shared Wasp Desktop foundations.

## 4. Profiles

The edition selection will configure package groups and system profiles rather than create completely separate operating systems.

## 5. Hardware Awareness

The installer may provide recommendations based on detected hardware.

Recommendations must not silently override the user's selection.

## 6. Customization

Advanced users may review optional package groups before installation.

## 7. Integration

The module will integrate with Hardware Detection, Wasp Package Manager, and the repository system.