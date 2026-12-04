# Wasp Toolchain Manager

**Status:** Planned — Not Implemented

## 1. Purpose

The Toolchain Manager will select and maintain the compilers, linkers, build utilities, and supporting tools used to build Wasp Linux.

## 2. Toolchain Components

The initial toolchain will investigate:

- GCC.
- GNU Binutils.
- GNU Make.
- CMake.
- Ninja.
- LLVM/Clang where required.
- Rust toolchain for Rust-based Wasp components.
- Standard build utilities.

## 3. LFS Foundation

Wasp Linux plans to use Linux From Scratch as its foundation.

The toolchain architecture must follow the required LFS construction sequence, including the temporary toolchain and final system toolchain stages.

## 4. Version Control

Tool versions must be explicitly recorded and controlled.

Unplanned toolchain upgrades must not silently alter official release builds.

## 5. Compatibility

Toolchains must be tested against target packages, architecture requirements, and supported kernel versions.

## 6. Security

Toolchain sources must be validated. Build tools must run with only the permissions required for their tasks.

## 7. Integration

The Toolchain Manager will integrate with Build Environment Manager, Source Management, and WBS.