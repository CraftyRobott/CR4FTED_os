# CR4FTED OS Architecture

## 1. Design principles

CR4FTED OS should be modular, maintainable, and predictable.

The desktop should feel like one integrated environment, while its underlying components remain independently testable.

Core functionality must not depend on optional experimental features.

## 2. System foundation

The current proposal is Debian Stable.

Debian provides the foundation for package management, system services, security updates, and hardware support. The exact release and package sources must be validated against the desktop requirements.

The ISO is planned to use Debian Live Build.

## 3. Desktop stack

### Compositor — Hyprland

Responsible for Wayland compositing, windows, workspaces, display layout, and window-management behavior.

### Desktop shell — Quickshell

Responsible for the visual desktop interface:

- Panel and system tray.
- Application launcher.
- Notifications interface.
- Quick settings and control center.
- Desktop widgets and other shell surfaces.

### Settings application

A dedicated graphical application for normal system configuration.

Settings should be organized into understandable sections, including:

- Appearance
- Display
- Sound
- Network
- Input and shortcuts
- Desktop behavior
- System

The GUI should communicate with appropriate system services or narrowly scoped helper components. It should not directly rewrite arbitrary system configuration files.

Advanced configuration can remain available separately for users who want more control.

## 4. Theme engine

The theme engine should be independent of the shell.

Its responsibilities include:

- Generating palettes from wallpapers.
- Supporting dark and light modes.
- Supporting user-selected accent colors.
- Allowing generated palettes to be locked.
- Providing predefined theme personalities.
- Exporting theme values to supported applications.

Potential integration targets include Quickshell, Hyprland, GTK, Qt, Kitty, and notifications.

Applications that cannot update their appearance dynamically may require a restart.

## 5. Optional hardware integrations

Hardware integrations must be isolated from the core desktop.

RGB synchronization is an optional experimental feature. It should:

- Be disabled unless the user enables it.
- Avoid unnecessary hardware probing when disabled.
- Allow manual device selection.
- Use a supported backend such as OpenRGB where practical.
- Fail without affecting the desktop or theme engine.

## 6. System services

Prefer existing system services over custom replacements.

Initial candidates:

- NetworkManager for networking.
- PipeWire and WirePlumber for audio.
- systemd for service management.
- A suitable display and session management stack.

## 7. Installer and image

The planned image build uses Debian Live Build.

Calamares is the proposed graphical installer, subject to compatibility testing with the chosen base and image configuration.

## 8. Architectural rule

Keep the core system small enough to understand and maintain. New components should have a clear responsibility, documented interfaces, and a way to test them independently.
