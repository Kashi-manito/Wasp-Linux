# Wasp Quality Gates

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

Quality Gates define the mandatory conditions that must be satisfied before code changes, packages, installation images, or official releases can advance.

## 2. Gate Categories

### Source Gate

- Source references are recorded.
- Required formatting and static checks pass.
- Relevant code review requirements are satisfied.

### Build Gate

- Required builds complete successfully.
- Dependencies are valid.
- Build artifacts are traceable.
- Package metadata is valid.

### Security Gate

- Required integrity checks pass.
- Package signatures are valid.
- Essential security requirements are satisfied.
- Critical unresolved vulnerabilities block approval.

### Test Gate

- Mandatory unit tests pass.
- Required integration tests pass.
- Applicable system tests pass.
- Relevant regression tests pass.

### Compatibility Gate

- Required hardware configurations are validated.
- Edition-specific tests pass.
- Known limitations are documented.

### Release Gate

- Release metadata is complete.
- Required approval is recorded.
- Release notes are prepared.
- Official artifacts are verified.
- Repository publication is ready.

## 3. Gate Results

Each gate must produce a clear result:

- **Passed:** all required conditions satisfied.
- **Failed:** one or more required conditions not satisfied.
- **Blocked:** required validation could not be completed.
- **Waived:** an explicitly authorized exception was recorded where policy permits.

A waiver must never silently convert an unknown or failed security check into a successful result.

## 4. Stable Release Requirements

Stable publication requires all mandatory release gates to pass.

Critical unresolved defects, invalid signatures, failed essential tests, and incomplete release integrity checks must block publication.

## 5. Exception Management

Exceptions must identify:

- The requirement affected.
- The reason for the exception.
- The assessed risk.
- The approving authority.
- The expiration or review condition.
- Any mitigation measures.

Mandatory security and integrity requirements cannot be silently waived.

## 6. Audit Trail

Gate decisions and their supporting evidence must be retained for each official release.

## 7. Project Status

Quality Gates are planned and have not yet been implemented.