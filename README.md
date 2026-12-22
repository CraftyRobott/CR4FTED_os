# CR4FTED OS

**A Linux distribution built with intention.**

CR4FTED OS is an independent Linux distribution focused on a cohesive, customizable desktop experience, thoughtful defaults, and a stable foundation.

The project is in its early planning and prototyping stage. Its architecture and package choices will be validated through testing.

## Goals

- Build a complete, installable Linux distribution.
- Prioritize stability and maintainability.
- Provide a polished Wayland desktop using Hyprland and Quickshell.
- Develop a first-class graphical system settings application.
- Create an adaptive, desktop-independent theme engine.
- Keep desktop components modular.
- Keep experimental hardware integrations optional.
- Develop and test in virtual machines before physical hardware.

## Current technical direction

| Component | Planned technology |
|---|---|
| Base system | Debian Stable |
| Compositor | Hyprland |
| Desktop shell | Quickshell |
| Settings application | Custom GUI |
| Audio | PipeWire |
| Networking | NetworkManager |
| Display manager | SDDM |
| ISO building | Debian Live Build |
| Installer | Calamares |
| Development | QEMU/KVM |

These are provisional choices. Compatibility and package availability must be verified before implementation.

## Development status

**Pre-alpha — planning and foundation.**

There is currently no installable CR4FTED OS release.

See [ROADMAP.md](ROADMAP.md) for development milestones.

## Repository structure

- `build/` — ISO build configuration and scripts.
- `config/` — system configuration and build hooks.
- `desktop/` — shell, settings, and theme engine.
- `packages/` — CR4FTED OS-specific packages.
- `installer/` — installer configuration.
- `artwork/` — branding and visual assets.
- `scripts/` — development utilities.
- `docs/` — project documentation.

## License

A license has not yet been selected.
