# CR4FTED OS Roadmap

This roadmap describes the intended order of development. Milestones are goals, not claims that the work is complete.

## 1. Foundation

- [ ] Confirm the initial Debian Stable release and repository strategy.
- [ ] Set up a reproducible Debian Live Build environment.
- [ ] Establish package lists, filesystem overlays, and build scripts.
- [ ] Produce a minimal bootable live ISO.
- [ ] Boot the ISO in QEMU/KVM and document the test process.

**Milestone:** A repeatable live ISO that boots to a basic usable system.

## 2. Installable base system

- [ ] Validate the installer choice and integration.
- [ ] Install the live system to a virtual disk.
- [ ] Verify booting the installed system.
- [ ] Configure users, networking, audio, and essential utilities.
- [ ] Add basic recovery and troubleshooting documentation.

**Milestone:** A usable base installation in a VM.

## 3. Desktop foundation

- [ ] Integrate Hyprland and required Wayland components.
- [ ] Configure login/session startup.
- [ ] Integrate audio, networking, Bluetooth, and display handling.
- [ ] Establish default applications and sensible system defaults.
- [ ] Verify the desktop on fresh VM installs.

**Milestone:** A functional desktop with no custom shell features required yet.

## 4. CR4FTED desktop experience

- [ ] Develop the Quickshell-based desktop shell.
- [ ] Implement core components such as panel, launcher, notifications, and control center.
- [ ] Build the graphical settings application.
- [ ] Define stable interfaces between the UI and system services.
- [ ] Add keyboard shortcuts and accessibility-minded defaults.

**Milestone:** A cohesive desktop that can be configured graphically.

## 5. Appearance and personalization

- [ ] Establish the visual design system and branding.
- [ ] Develop the adaptive theme engine.
- [ ] Add wallpaper and palette controls.
- [ ] Support static themes and manual accent overrides.
- [ ] Integrate supported application theme outputs.

**Milestone:** Consistent, user-controllable appearance across supported components.

## 6. Packaging and maintenance

- [ ] Package CR4FTED components cleanly.
- [ ] Establish versioning and release practices.
- [ ] Set up an APT repository if needed.
- [ ] Add automated build and smoke tests.
- [ ] Document upgrades, rollback, and support expectations.

**Milestone:** Repeatable builds and a maintainable update path.

## 7. Optional experiments

These features must not be required for normal desktop operation.

- [ ] Explore optional RGB synchronization as a separate experimental integration.
- [ ] Investigate additional hardware integrations.
- [ ] Evaluate other optional desktop extensions.

**Principle:** Experimental integrations must be disabled by default and must not break core desktop functionality when unavailable or failing.
