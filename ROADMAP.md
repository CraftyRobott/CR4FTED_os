# CR4FTED OS Roadmap

This roadmap describes the intended development sequence. Features may change as prototypes reveal technical constraints.

## Phase 1 — Foundation

- [ ] Confirm base distribution and release strategy.
- [ ] Establish a reproducible VM development environment.
- [ ] Create the initial Debian Live Build configuration.
- [ ] Produce a bootable prototype ISO.
- [ ] Boot successfully into a basic graphical session.

**Milestone:** A minimal CR4FTED OS ISO that boots reliably in a VM.

## Phase 2 — Functional desktop

- [ ] Configure Hyprland.
- [ ] Integrate Quickshell.
- [ ] Configure SDDM.
- [ ] Set up PipeWire audio.
- [ ] Set up NetworkManager.
- [ ] Include essential utilities and applications.
- [ ] Verify display, keyboard, mouse, and multi-monitor behavior.

**Milestone:** A usable desktop with working everyday functionality.

## Phase 3 — CR4FTED desktop experience

- [ ] Build the panel and system tray.
- [ ] Build an application launcher.
- [ ] Add notifications.
- [ ] Add a control center.
- [ ] Add lock screen and session controls.
- [ ] Establish consistent desktop behavior and shortcuts.

**Milestone:** A cohesive desktop rather than a collection of separate applications.

## Phase 4 — Graphical settings

- [ ] Appearance and themes.
- [ ] Display configuration.
- [ ] Audio devices and volume.
- [ ] Network configuration.
- [ ] Keyboard, mouse, and shortcuts.
- [ ] Desktop behavior.
- [ ] System information and maintenance.

**Milestone:** Everyday configuration can be performed without manually editing config files.

## Phase 5 — Visual identity

- [ ] Finalize branding and logo.
- [ ] Create wallpapers and visual assets.
- [ ] Develop the adaptive theme engine.
- [ ] Integrate themes with supported desktop applications.
- [ ] Style the login screen, installer, and boot experience.

**Milestone:** A recognizable and consistent CR4FTED OS identity.

## Phase 6 — Installation and release

- [ ] Integrate and configure the installer.
- [ ] Test installation to virtual disks.
- [ ] Test upgrades and recovery paths.
- [ ] Document hardware compatibility.
- [ ] Establish update and package maintenance procedures.
- [ ] Publish an initial alpha release.

**Milestone:** An installable alpha suitable for broader testing.

## Later / experimental features

- Optional RGB synchronization.
- Additional desktop integrations.
- More theme personalities and customization.
- Hardware-specific optimizations.

Experimental features must not compromise the reliability of the core system.
