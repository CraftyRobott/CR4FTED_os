# ISO Build

This directory will contain scripts and supporting files used to build CR4FTED OS installation media.

The initial build system is planned around Debian Live Build.

Planned responsibilities:

- Configure a reproducible live-build profile.
- Apply package lists and filesystem overlays from `config/`.
- Run required build hooks.
- Generate the live ISO.
- Generate checksums and build metadata.

Build scripts will be added after the target Debian release and live-build configuration have been tested.

Do not commit generated ISO images or temporary build output to the source repository.
