# Wasp Release Channels

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

This document defines the release channels used to distribute Wasp Linux packages and system updates.

## 2. Development Channel

Development is intended for active development and early integration.

Characteristics:

- Frequent changes.
- Experimental features.
- Incomplete compatibility guarantees.
- Higher probability of regressions.
- Intended for development and controlled testing.

Development must not be presented as a recommended channel for ordinary users.

## 3. Testing Channel

Testing receives packages that have passed initial validation but require broader testing.

Its objectives include:

- Detecting regressions.
- Validating hardware compatibility.
- Testing package interactions.
- Evaluating upgrade behavior.
- Gathering structured feedback.

Testing packages may still contain defects.

## 4. Stable Channel

Stable is intended for regular users.

Packages must pass the applicable validation and approval requirements before promotion.

Stable prioritizes:

- Reliability.
- Security.
- Compatibility.
- Predictable maintenance.
- Controlled changes.

## 5. Promotion Rules

The normal promotion path is:

Development → Testing → Stable

A package must not bypass required validation merely to accelerate publication.

Emergency security procedures may use an expedited path, provided integrity, testing, approval, and traceability requirements remain satisfied.

## 6. Channel Selection

Users may select an available channel through supported Wasp management tools.

The interface must clearly explain the risks of Development and Testing.

Changing channels must verify package compatibility and dependency consistency.

## 7. Channel Isolation

Repository metadata must clearly identify each channel.

Packages from different channels must not be mixed silently in a way that produces an inconsistent system.

## 8. Default Configuration

Stable must be the default channel for normal installations.

The installer and update manager must clearly communicate the selected channel.

## 9. Project Status

The channel architecture is planned and has not yet been implemented.