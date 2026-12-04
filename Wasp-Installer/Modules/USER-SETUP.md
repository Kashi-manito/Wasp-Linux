# Wasp Installer User Setup

**Status:** Planned — Not Implemented

## 1. Purpose

User Setup will configure the initial user account and administrative access.

## 2. Account Creation

The installer will request:

- Username.
- Display name, optionally.
- Password.
- Password confirmation.

## 3. Administrative Access

The first user may receive administrative privileges through established Linux authorization mechanisms.

Administrative access must not mean running everyday applications as root.

## 4. Password Security

- Passwords must never be stored in plaintext.
- Password input must be protected from logging.
- The system must use supported Linux password-hashing mechanisms.
- Password confirmation must be validated.

## 5. Hostname

Users will be able to configure the system hostname.

The installer must validate the hostname format.

## 6. Additional Accounts

Support for creating additional users may be offered during installation or through the installed system's account manager.

## 7. Security

The installer must prevent empty or invalid credentials when a password is required.

## 8. Integration

User Setup will integrate with system account-management tools, polkit, and Wasp Control Center.