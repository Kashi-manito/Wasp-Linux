# Wasp Automated Testing

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

Automated Testing defines how WQA executes repeatable tests with minimal manual intervention.

## 2. Automation Targets

Suitable automation targets include:

- Unit tests.
- Integration tests.
- Package validation.
- Metadata checks.
- Configuration validation.
- Installer workflows.
- Upgrade tests.
- Repository integrity checks.
- Selected system tests.

## 3. Test Runner

The WQA test runner should support:

- Test discovery.
- Test selection.
- Controlled execution.
- Timeouts.
- Resource limits.
- Log collection.
- Result reporting.
- Test retries when appropriate.

Retries must not conceal recurring failures.

## 4. Environment Isolation

Automated tests should use disposable virtual machines, containers, or dedicated hardware environments as appropriate.

Tests that require real kernel, firmware, or hardware behavior must use suitable physical test systems.

## 5. Deterministic Execution

Test inputs, software versions, configuration, and relevant environmental variables should be recorded.

Tests should avoid relying on uncontrolled external services.

## 6. Failure Handling

The runner must distinguish:

- Passed tests.
- Failed tests.
- Skipped tests.
- Blocked tests.
- Infrastructure failures.
- Inconclusive results.

Infrastructure failures must not be reported as successful tests.

## 7. Security

Test credentials and signing keys must be protected.

Automated tests must not execute untrusted code with unrestricted access to production systems.

## 8. Integration

The test runner must integrate with WBS and the Continuous Integration system.

## 9. Project Status

Automated testing is planned and has not yet been implemented.