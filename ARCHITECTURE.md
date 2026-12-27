# Architecture

This document describes the proposed structure, not an implemented system. Decisions will be revisited as the first bootable development image and desktop prototype are validated.

| Layer | Direction |
| --- | --- |
| Base system | Debian Stable, Linux kernel, package management and core services |
| Display | Wayland, with compositor integration |
| Desktop | Native Qt/QML UI and shell; implementation languages selected per component |
| System integration | Session startup, settings, device support, notifications, updates and application installation |
| Distribution | Reproducible image builds, package manifests, and installation testing |

## Priorities

- Keep the base predictable. Prefer supported upstream components where they meet the requirements.
- Keep the desktop responsive during normal and heavy workloads; measure performance rather than assume it.
- Introduce compatibility paths explicitly. Native Linux packages and AppImages differ from Windows executables, which require suitable compatibility tooling.
- Separate UI from privileged operations and use appropriate authorization for system changes.
- Preserve third-party license notices and meet redistribution requirements before shipping a system image.

## Milestones

1. Development environment and repeatable base image.
2. Desktop shell prototype and native session startup.
3. Core settings, launcher, workspaces and notifications.
4. Application installation, compatibility testing, power and display integration.
5. Broader hardware testing, documentation and release readiness.

Each milestone should have documented tests and known limitations before being marked complete.
