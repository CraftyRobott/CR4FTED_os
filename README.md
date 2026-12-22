# CR4FTED OS

**A Linux distribution built with intention.**

CR4FTED OS is a planned Linux distribution focused on a cohesive, customizable desktop experience, thoughtful design, and dependable day-to-day operation.

The project is being developed incrementally, with virtual machines used for building and testing before any bare-metal release is considered.

## Project goals

- A complete, installable Linux distribution rather than a collection of desktop dotfiles.
- A stable and maintainable base system.
- A cohesive Wayland desktop built around Hyprland and a custom Quickshell-based shell.
- A graphical settings application for common desktop and system preferences.
- A centralized theme engine that can coordinate the appearance of supported applications.
- Reproducible ISO builds and documented development workflows.
- Optional experimental integrations kept separate from essential desktop functionality.

## Current direction

These are working design choices, not promises that every component is already implemented:

| Area | Current direction |
| --- | --- |
| Base | Debian Stable |
| Compositor | Hyprland |
| Shell and desktop UI | Quickshell / QML |
| Settings | Custom graphical application |
| Audio | PipeWire and WirePlumber |
| Networking | NetworkManager |
| ISO tooling | Debian Live Build |
| Installer | Calamares (to be validated) |
| Development and testing | QEMU/KVM |

Package availability, versions, and compatibility will be checked before they are locked into a release.

## Project status

**Early planning and foundation.** No installable CR4FTED OS release is available yet.

See [ROADMAP.md](ROADMAP.md) for planned milestones and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the intended system design.

## Development principles

1. Prefer reliability and maintainability over chasing the newest version.
2. Keep desktop components modular, with clear responsibilities and interfaces.
3. Make important behavior configurable without requiring users to edit files by hand.
4. Keep optional and experimental features isolated from the base experience.
5. Build and test in virtual machines before considering physical hardware.
6. Document decisions and validate assumptions as the project develops.

## Contributing

The project is currently in its foundation stage. Design decisions and contribution guidelines will be documented as the architecture takes shape.
