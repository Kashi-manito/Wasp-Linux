# Wasp Build System (WBS) — Architecture

**Status:** Planned  
**Version:** 1.0  
**Language:** Rust  
**Project:** Wasp Linux

## 1. Overview

The Wasp Build System (WBS) is the official build orchestration system of Wasp Linux.

Its purpose is to automate source compilation, dependency management, package creation, build caching, and reproducible builds.

WBS will be modular, resource-aware, secure, and independently usable on compatible Linux distributions.

## 2. Core Architecture

WBS will use a modular architecture coordinated by a central Rust core.

The main components will include:

- Build Engine
- Dependency Manager
- Resource Scheduler
- Build Cache
- Package Generator
- Security Manager
- Logging System
- API Service
- Plugin Manager

Each component must have clearly defined responsibilities and interfaces.

## 3. Build Engine

Responsibilities:
- Download and validate source code.
- Apply build configurations and patches.
- Compile software from source.
- Execute build instructions.
- Track build stages and results.
- Handle compilation failures safely.

## 4. Dependency Manager

Responsibilities:
- Resolve package dependencies.
- Detect dependency conflicts.
- Validate required versions.
- Build dependencies in the correct order.
- Prevent inconsistent package generation.

## 5. Resource Scheduler

The scheduler will dynamically control parallel compilation.

It will consider:
- Available CPU cores.
- Available RAM.
- Current system load.
- User-defined resource limits.
- Build priority.

The goal is to maintain efficient compilation without exhausting system resources, especially on computers with 4 GB of RAM.

## 6. Build Cache

WBS will use an advanced build cache.

It must:
- Reuse valid build artifacts.
- Detect source changes.
- Detect configuration changes.
- Detect dependency and toolchain changes.
- Invalidate incompatible or outdated artifacts.
- Avoid unnecessary recompilation.

## 7. Reproducible Builds

WBS will support reproducible builds through controlled sources, versions, toolchains, dependencies, and configurations.

Users and build profiles may configure reproducibility requirements.

Disabling reproducibility must never disable package signing or integrity verification.

## 8. Package Generation

WBS will generate packages compatible with Pacman.

The package generation process must include:
- Package metadata.
- Dependency information.
- Version information.
- Integrity validation.
- Cryptographic signatures.
- Repository compatibility.

## 9. Security

WBS will provide configurable security profiles.

The advanced protection profile will be the default.

Security mechanisms will include:
- Build process isolation.
- Sandboxing.
- Permission controls.
- Source validation.
- Dependency validation.
- Secure plugin execution.

Essential security safeguards must not be silently disabled.

## 10. Interfaces

WBS will provide:

- A command-line interface (CLI).
- A graphical user interface (GUI).
- A local API.

The API architecture will combine REST and gRPC.

REST will support simple integrations, while gRPC will support high-performance internal communication.

## 11. Database and Cache Storage

WBS will use SQLite as its default local database.

PostgreSQL may be used for development environments and shared infrastructure.

Build artifacts will be stored separately from database records.

## 12. Plugin System

WBS will support official integrated modules and external plugins.

The plugin architecture will combine:

- Native Rust plugins for trusted, high-performance integrations.
- WebAssembly (WASM) plugins for portable and sandboxed extensions.

An official Rust SDK and WASM development tools will be provided.

## 13. Logging and Diagnostics

WBS will support three logging levels:

- Basic
- Detailed
- Debug

Logs will include relevant build stages, dependencies, execution times, warnings, and errors.

## 14. Testing and Quality Assurance

WBS must include:
- Unit tests.
- Integration tests.
- Compilation tests.
- Compatibility tests.
- Automated CI validation.

Code changes must pass the required tests before being accepted into official releases.

## 15. Versioning and Distribution

WBS will use Semantic Versioning:

MAJOR.MINOR.PATCH

Supported release channels:
- Stable
- Testing
- Development

WBS will be integrated into Wasp Linux and independently installable on compatible Linux distributions.

## 16. License

WBS will be released under the GNU General Public License version 3.0 (GPL-3.0).

## 17. Development Status

This document describes the planned WBS architecture.

WBS has not been implemented yet.