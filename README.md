# Vora OS

Vora OS is an independent Linux desktop operating system in development. It builds on Debian Stable with a custom desktop experience intended for everyday use, from older hardware to modern workstations.

The aim is simple: a responsive desktop that feels good to use without sacrificing the flexibility of Linux and maintaining simplicity for new users!

## Status

**Private developer preview 0.1.0-dev1 (M0/M1), awaiting independent review.** The team has received the first source build and accompanying validation evidence. The preview targets disposable Debian 13 virtual machines only; it is not a public beta or a daily-use operating system.

The prototype includes:
- A custom native desktop shell with a searchable application launcher and three taskbar layouts.
- A notification service, inbox and Focus mode.
- Appearance, taskbar, notification and system-information settings.
- A tabbed native console, custom window decoration and a recovery experience.
- KWin-based Wayland sessions, with a separate safe-session fallback.

The supplied build report records eight automated test groups passing and successful checks in one emulated virtual machine. These results have not yet been independently reproduced by the project directors. Real graphics hardware, multi-display support and extended reliability testing remain unverified.

Screen locking, the file manager, application store, browser, network and sound controls, installer and update channel are later milestones. No public download or ISO is available.

## Direction

- A native desktop interface and shell built with Wayland and Qt/QML.
- A lightweight interface with consistent motion, keyboard navigation, and accessible controls.
- Integrated launcher, settings, workspaces, notifications, and file management.
- Straightforward installation of supported Linux application formats, with compatibility options for Windows software where feasible.
- Predictable updates and documented hardware compatibility.

These are project goals, not promises of features or performance in a released build.

## Development

See [Architecture](ARCHITECTURE.md) for the current prototype structure and [Contributing](CONTRIBUTING.md) for the development workflow. The first private source package includes build and review instructions. Publication of implementation files is pending agreement on licensing and independent review.

For security reports, see [Security](SECURITY.md).

## Licensing

The license for original Vora OS components is not finalized. The private preview source and packages are not being distributed publicly while the project owners decide. Third-party components retain their respective licenses and notices.
