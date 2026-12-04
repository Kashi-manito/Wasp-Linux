# Wasp Update Manager

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

The Wasp Update Manager will provide a centralized interface for checking, reviewing, and installing system and application updates.

## 2. Core Requirements

The manager must:

- Check configured repositories for updates.
- Display available package updates.
- Show relevant version and change information.
- Verify package signatures and repository trust.
- Resolve dependencies through Pacman.
- Respect the selected release channel.
- Record update history.
- Report failures clearly.

## 3. User Authorization

The default behavior is to notify users when updates are available and allow them to choose when installation occurs.

Updates must not be installed unexpectedly.

Automatic installation must require explicit user configuration.

Unexpected system reboots are prohibited.

## 4. Update Categories

The interface should distinguish:

- Security updates.
- Bug fixes.
- System component updates.
- Kernel updates.
- Driver and firmware updates.
- Desktop updates.
- Application updates.

Categories must reflect actual package metadata rather than unsupported assumptions.

## 5. Update Workflow

1. Check configured repositories.
2. Validate repository metadata.
3. Identify available updates.
4. Verify package signatures.
5. Resolve dependencies.
6. Present relevant changes to the user.
7. Obtain authorization.
8. Execute the transaction through Pacman.
9. Record results.
10. Report completion or recovery requirements.

## 6. Transaction Safety

The manager must use Pacman's supported transaction mechanisms.

It must not independently overwrite package-managed files or bypass dependency checks.

Interrupted transactions must be detected and handled through documented recovery procedures.

## 7. Update History

History should include:

- Date and time.
- Installed packages.
- Previous and new versions.
- Selected channel.
- Transaction result.
- Relevant errors.

## 8. Kernel Updates

Kernel updates must be handled carefully.

The system should preserve a usable boot option where supported and provide clear recovery guidance if a new kernel fails.

## 9. Integration

The Update Manager must integrate with Pacman, Wasp repositories, Wasp Core Manager, desktop notifications, and Wasp Recovery.

## 10. Project Status

The Update Manager is planned and has not yet been implemented.