# Wasp Performance Testing

**Project:** Wasp Linux  
**Status:** Planned  
**Implementation:** Not started

## 1. Purpose

Performance testing measures system responsiveness, resource consumption, stability, and workload behavior across Wasp editions.

## 2. Performance Metrics

Relevant measurements include:

- Idle RAM consumption.
- CPU utilization.
- Boot time.
- Application startup time.
- Storage throughput and latency.
- Network throughput and latency.
- Desktop responsiveness.
- Background service overhead.
- Gaming performance where applicable.

## 3. Test Conditions

Every benchmark must record:

- Hardware configuration.
- Firmware settings where relevant.
- Kernel version.
- Driver versions.
- Wasp edition.
- Software versions.
- Power profile.
- Test procedure.
- Measurement conditions.

Comparisons must use equivalent conditions.

## 4. Performance Edition

Wasp Performance must emphasize:

- Low idle resource consumption.
- Efficient background services.
- Responsive desktop behavior.
- Reliable operation on modest hardware.
- Appropriate memory management.

## 5. Gaming Edition

Wasp Gaming must evaluate:

- Graphics driver behavior.
- Game startup and stability.
- Frame-time consistency.
- Input responsiveness.
- Gaming-related background overhead.
- Supported compatibility layers.

## 6. Memory Testing

RAM, ZRAM, and optional Zswap behavior must be evaluated under idle and workload conditions.

The test process must identify the active memory-compression strategy and detect conflicting configurations.

## 7. Regression Detection

Relevant benchmarks should be repeated after changes to the kernel, drivers, desktop, services, or performance profiles.

Small measurement differences must not automatically be treated as regressions without considering test variability.

## 8. Safety

Performance optimizations must never disable thermal protections or introduce unsafe hardware settings.

## 9. Project Status

Performance testing infrastructure is planned and has not yet been implemented.