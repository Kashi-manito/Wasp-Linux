# Wasp Package Promotion Policy

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

This document defines how packages move between Wasp release channels.

## 2. Promotion Path

The normal path is:

Development → Testing → Stable

Each transition requires validation appropriate to the package and its system impact.

## 3. Package Eligibility

Before promotion, a package must have:

- Identifiable source code and version.
- Recorded build configuration.
- Resolved dependencies.
- Successful build validation.
- Valid package integrity information.
- Trusted package signature.
- Relevant test results.

## 4. Testing Promotion

A Development package may enter Testing after initial build and integrity checks pass.

Testing must evaluate package behavior, dependencies, compatibility, and relevant system interactions.

## 5. Stable Promotion

A Testing package may enter Stable only after applicable release requirements are satisfied.

Critical unresolved defects, failed mandatory tests, and invalid signatures block promotion.

## 6. Package Consistency

Promotion must preserve package identity and traceability.

If a package must be rebuilt or modified, the new artifact must receive a distinct build record and undergo the required validation again.

## 7. Emergency Promotion

Security fixes may use an expedited promotion process.

Expedited handling must not bypass signature verification, source traceability, or essential safety checks.

## 8. Repository Publication

Repository metadata must be updated consistently.

Publication must not expose partially synchronized repository states to users.

## 9. Project Status

This policy is planned and has not yet been implemented.