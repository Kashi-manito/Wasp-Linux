# Wasp Bug Tracking

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

Bug Tracking defines how defects affecting Wasp Linux are reported, classified, investigated, assigned, and resolved.

## 2. Required Report Information

A useful bug report should include:

- Short title.
- Detailed description.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Wasp version.
- Edition.
- Hardware information.
- Relevant software versions.
- Logs or diagnostic output when available.

Sensitive information must be removed before logs are shared publicly.

## 3. Severity Levels

### Critical

Causes severe system failure, major security impact, or loss of essential functionality.

### High

Breaks important functionality or affects a substantial group of users.

### Medium

Causes a limited functional problem with a reasonable workaround.

### Low

Minor defects, cosmetic issues, or low-impact inconsistencies.

Severity and priority must be evaluated separately.

## 4. Issue Lifecycle

A typical issue lifecycle:

1. Reported.
2. Awaiting triage.
3. Confirmed.
4. Assigned.
5. In Progress.
6. Fix Available.
7. Testing.
8. Resolved.
9. Closed.

Invalid, duplicate, and unreproducible reports must receive clear explanations.

## 5. Reproduction

Developers should attempt to reproduce confirmed defects in a controlled environment.

The original environment and relevant hardware details should be retained.

## 6. Regression Tests

When practical, confirmed defects must receive regression tests to prevent recurrence.

## 7. Release Integration

Release-blocking issues must be communicated to Wasp Release Engineering.

Unresolved critical issues must prevent affected Stable releases.

## 8. Privacy and Security

Reports must not expose passwords, private keys, personal documents, or unnecessary personal data.

Potential security vulnerabilities must follow the responsible security reporting process rather than being disclosed publicly before appropriate handling.

## 9. Project Status

Bug tracking procedures and infrastructure are planned and have not yet been implemented.