# Wasp Versioning Policy

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

This document defines how Wasp Linux versions are identified, compared, published, and maintained.

## 2. Version Format

Wasp Linux will use a structured version format:

`MAJOR.MINOR.PATCH`

Examples:

- `1.0.0`
- `1.1.0`
- `1.1.2`
- `2.0.0`

## 3. Version Meaning

### MAJOR

Incremented when a release introduces significant compatibility changes, major architectural changes, or substantial platform transitions.

### MINOR

Incremented when a release introduces new functionality while preserving the intended compatibility of the current major version.

### PATCH

Incremented for compatible bug fixes, security corrections, and maintenance changes.

## 4. Pre-release Identifiers

Development and testing builds may use pre-release identifiers:

- `1.2.0-dev.1`
- `1.2.0-alpha.1`
- `1.2.0-beta.1`
- `1.2.0-rc.1`

A release candidate must be validated before becoming a final Stable release.

## 5. Edition Identification

Performance and Gaming editions must share the same distribution version when they represent the same release cycle.

Edition identity must be recorded separately in image metadata and system identification.

Example:

- Wasp Linux 1.0.0 — Performance
- Wasp Linux 1.0.0 — Gaming

## 6. Package Versioning

Individual packages retain their upstream version information whenever possible.

Wasp-specific package revisions must be tracked separately from upstream versions.

Package metadata must identify:

- Package name
- Package version
- Package release revision
- Architecture
- Source reference
- Build configuration
- Dependencies
- Integrity information

## 7. Compatibility

Version changes must not silently break package dependencies or system upgrade paths.

Major transitions require documented migration procedures and explicit testing.

## 8. Release Metadata

Every official release must include machine-readable metadata identifying its version, channel, edition, architecture, build reference, and publication information.

## 9. Project Status

This policy is planned and has not yet been implemented.
