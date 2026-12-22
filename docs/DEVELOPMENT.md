# Development Guide

## Development philosophy

CR4FTED OS is developed and tested in virtual machines first.

The host operating system should remain stable and separate from experimental distro changes. Do not use the main desktop as the test environment for unfinished system components.

## Virtual machine workflow

Use QEMU/KVM with virt-manager.

Recommended workflow:

1. Maintain a clean base development VM.
2. Clone it before starting a significant experiment.
3. Take snapshots before risky system changes.
4. Build the ISO in a dedicated build environment.
5. Boot the ISO in a separate test VM.
6. Test installation to a virtual disk.
7. Verify the installed system after reboot.
8. Record issues and reproduce them before fixing.

Use UEFI firmware when testing the intended UEFI installation path.

## Development stages

Keep work separated into small milestones:

- Build system
- Base operating system
- Desktop session
- Shell components
- Settings application
- Theme engine
- Installer
- Release testing

Avoid introducing several untested subsystems at once.

## Testing expectations

Before a feature is considered complete:

- It should work in a clean test VM.
- It should handle missing dependencies gracefully.
- It should not break unrelated desktop components.
- Its configuration and behavior should be documented.
- Its failure and recovery behavior should be understood.

## Git workflow

Use descriptive commits that explain one logical change.

Examples:

- `docs: add initial architecture`
- `build: add minimal live image configuration`
- `desktop: add initial Hyprland session`

Keep experimental work on separate branches when it could destabilize the main development branch.

## Current priority

The first technical goal is a minimal bootable ISO. Do not begin by implementing the complete shell or settings application.

A reliable foundation makes the later desktop work much easier to test.
