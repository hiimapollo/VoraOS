# Architecture

This document describes the privately delivered 0.1.0-dev1 developer preview and the architecture direction. It is not a public release or independent acceptance of M1.

| Layer | Current prototype / direction |
| --- | --- |
| Base system | Debian 13 (Stable), Linux kernel, package management and core services |
| Display | Wayland with KWin for compositing, window management and input; no Plasma desktop |
| Desktop | Custom Vora shell, native C++ and Qt/QML components; custom window decoration |
| Session | SDDM login and separate systemd user services for the shell, notifications and recovery |
| Applications | Native Vora Settings and Vora Console; application indexing and launch integration |
| Fallback | Recovery session and a labwc-based safe session |
| Distribution | Source and Debian package build workflow for isolated developer VMs; no public ISO yet |

The shell and notification service run independently of application windows, with a recovery path after repeated shell crashes. A shared settings and visual-token layer supports the desktop's three taskbar layouts, appearance and accessibility preferences. KWin's compositor remains separate from the custom visible desktop.

The author-supplied evidence records a build and test in one emulated Debian 13 virtual machine, including eight passing automated groups. Independent reproduction and physical-hardware validation are outstanding. There is no screen lock in this preview; do not install it on a daily-use system.

## Priorities

- Keep the base predictable. Prefer supported upstream components where they meet the requirements.
- Measure performance under normal and heavy workloads rather than assuming it.
- Keep native UI separate from privileged operations and use appropriate authorization for system changes.
- Treat Linux package/AppImage handling and Windows compatibility as separate, tested paths.
- Preserve third-party license notices and resolve original-code licensing before public redistribution.

## Milestones

1. **M0/M1 private developer preview:** first source and test evidence delivered; independent acceptance pending.
2. Daily session essentials: screen lock, power, network and sound controls.
3. File management, application installation, compatibility and browser.
4. Hardware validation, installation images, updates and release readiness.

Each milestone requires documented tests and limitations before acceptance.