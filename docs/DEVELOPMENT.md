# Development Guide

CR4FTED OS is developed and tested in virtual machines first. Do not use a primary workstation as the test target for experimental system changes.

## Suggested workflow

1. Make changes on a dedicated Git branch.
2. Build the ISO in a development environment.
3. Boot the ISO in a disposable test VM.
4. Test the live session.
5. Install to a fresh virtual disk.
6. Reboot and test the installed system.
7. Record failures and fixes before merging changes.

Keep a known-good VM snapshot so experiments can be discarded safely.

## QEMU/KVM

The existing development setup uses QEMU/KVM and libvirt with virt-manager.

A practical starting VM profile:

- 4–6 virtual CPUs.
- 8 GB RAM where available.
- 60–100 GB virtual disk for a build VM.
- UEFI firmware for testing modern boot paths.
- VirtIO disk and network devices.
- NAT networking unless a test requires otherwise.

These are starting values, not hard requirements. Adjust them to available host resources.

## Separate build and test environments

Where practical, use separate VMs:

- **Build VM:** contains ISO-building tools and a working copy of this repository.
- **Test VM:** boots generated ISOs and installs to disposable virtual disks.

Snapshots or linked clones make it easier to return to a clean state between tests.

## Hardware limitations

A virtual machine is excellent for validating boot, installer behavior, package integration, and basic desktop functionality. It does not perfectly reproduce a physical GPU, monitor, Wi-Fi adapter, RGB controller, or other hardware.

Record which tests were performed in a VM and which were performed on physical hardware.

## Git practices

- Commit focused, understandable changes.
- Use branches for larger experiments.
- Keep generated ISO files and build artifacts out of Git.
- Never commit passwords, private keys, tokens, personal data, or machine-specific secrets.
- Document major architectural decisions.

## Current status

The exact build commands and package requirements will be added after the Debian Live Build environment is established and validated.
