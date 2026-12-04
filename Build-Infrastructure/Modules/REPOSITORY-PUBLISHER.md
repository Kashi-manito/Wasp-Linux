# Wasp Repository Publisher

**Status:** Planned — Not Implemented

## 1. Purpose

Repository Publisher will distribute validated and signed Wasp packages through official package repositories.

## 2. Repository Structure

The planned repository purposes are:

- Wasp Core.
- Wasp Apps.
- Wasp Drivers.

## 3. Release Channels

Each applicable repository will support:

- Stable.
- Testing.

Testing packages must not be automatically treated as Stable releases.

## 4. Edition Support

Wasp Performance and Wasp Gaming will share common packages whenever possible.

Edition-specific package groups and configurations will be handled through profiles and metadata rather than unnecessary duplication.

## 5. Publication Process

1. Receive validated packages.
2. Verify package metadata.
3. Verify package signatures.
4. Generate repository metadata.
5. Sign repository metadata as required.
6. Publish to the selected channel.
7. Verify repository availability.
8. Record publication information.

## 6. Rollback

The infrastructure should support restoring a previous repository state when a release causes serious problems.

Rollback procedures must preserve package integrity and metadata consistency.

## 7. Security

Only authorized release processes may publish to official repositories.

## 8. Integration

Repository Publisher will integrate with Pacman, Package Signing, Package Builder, and Wasp Update Manager.