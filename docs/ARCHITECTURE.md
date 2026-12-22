# CR4FTED OS Architecture

This document records the current intended architecture. It will evolve as components are prototyped and tested.

## High-level structure

CR4FTED OS is intended to be a Debian-based distribution with a curated desktop environment and its own integration, configuration, and release tooling.

The project should avoid forking large upstream projects when configuration, packaging, and integration are sufficient.

## Layers

### 1. Distribution and base system

Responsibilities:

- Base operating system and package sources.
- Kernel, firmware, drivers, and system utilities.
- User and group setup.
- Boot and service configuration.
- Security updates and system maintenance.

The initial direction is Debian Stable. The exact release, backports policy, and any additional repository must be validated against the desktop's requirements.

### 2. Desktop platform

Initial components under consideration:

- Hyprland for Wayland compositing and window management.
- SDDM or another validated display manager.
- PipeWire and WirePlumber for audio.
- NetworkManager for network connections.
- Supporting portals, notification infrastructure, and session utilities.

Keep these services independently usable; the custom shell should not become responsible for core operating-system functions.

### 3. CR4FTED shell

The shell is planned around Quickshell and QML.

Potential modules:

- Panel and workspace indicators.
- Application launcher.
- Notifications and on-screen display.
- Control center.
- Lock screen and session controls.
- Desktop widgets.

Modules should be separable where practical and communicate through documented interfaces.

### 4. Settings application

The settings application should expose common controls through a graphical interface while allowing advanced configuration when needed.

It should use appropriate system interfaces and services instead of directly rewriting unrelated configuration files. Examples include NetworkManager for networking and PipeWire tooling for audio.

The UI must distinguish user-level settings from operations requiring elevated privileges.

### 5. Theme engine

The theme engine should be independent of the shell.

Intended responsibilities:

- Read wallpaper and theme preferences.
- Generate or load a color palette.
- Support dark/light mode, contrast choices, and manual accent overrides.
- Render theme files for supported applications.
- Apply changes through supported reload mechanisms.

Static themes should remain available when automatic palette generation is disabled or unsuitable.

### 6. Packaging and installation

Debian Live Build is the initial ISO-building candidate.

The project will use package lists, filesystem overlays, hooks, and project packages to assemble the live environment. The installer choice (currently Calamares under consideration) must be validated with the selected Debian release and partitioning/boot requirements.

Installed systems and the live session should share the same desktop defaults where appropriate.

### 7. Optional integrations

Experimental integrations, including possible RGB synchronization, must be isolated from core services.

They should be opt-in, disabled by default, and unable to prevent the normal desktop or theme engine from working if an optional backend fails.

## Design principles

- **Modularity:** Components have clear boundaries and responsibilities.
- **Stability:** Prefer tested combinations over unnecessary version churn.
- **Reproducibility:** Build instructions and configuration live in version control.
- **User control:** Common tasks should not require editing configuration files.
- **Graceful failure:** Optional features must fail independently.
- **Upstream respect:** Prefer integrating and packaging upstream projects over maintaining unnecessary forks.

## Open decisions

- Exact Debian release and package source policy.
- Hyprland and Quickshell packaging/version strategy.
- Display manager and session integration.
- Installer support and configuration.
- Privilege boundary for system settings.
- Update and rollback strategy.
