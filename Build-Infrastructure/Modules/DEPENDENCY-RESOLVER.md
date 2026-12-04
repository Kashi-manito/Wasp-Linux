# Wasp Dependency Resolver

**Status:** Planned — Not Implemented

## 1. Purpose

The Dependency Resolver will identify and validate the dependencies required to build and install Wasp packages.

## 2. Dependency Types

The system will distinguish between:

- Build-time dependencies.
- Runtime dependencies.
- Optional dependencies.
- Development dependencies.
- Package conflicts.
- Version constraints.

## 3. Resolution

Dependencies must be resolved using explicit version constraints and trusted package metadata.

The resolver must detect:

- Missing dependencies.
- Circular dependencies.
- Conflicting package versions.
- Unsupported dependency combinations.
- Invalid dependency declarations.

## 4. Build Ordering

Packages must be built in a valid dependency order.

Independent packages may be built in parallel when resources allow.

## 5. Package Metadata

Dependency information must be included in generated package metadata for integration with Pacman.

## 6. Security

Dependency resolution must not silently substitute untrusted packages or sources.

## 7. Integration

The module will integrate with WBS, Package Builder, Pacman metadata, and official repositories.