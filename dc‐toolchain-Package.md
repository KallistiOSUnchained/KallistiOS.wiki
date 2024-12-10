The `dc-toolchain` Docker image provides a pre-configured environment for **Sega Dreamcast** development, including all necessary toolchains to build software for the console.

## Included Toolchains

The image includes the following toolchains, tailored for Dreamcast development:

- **SH-ELF Toolchain**: Targets the main CPU (Hitachi SH-4).
  Location: `/opt/toolchains/dc/sh-elf`
- **ARM-EABI Toolchain**: Targets the audio processing chip (ARM7-based).
  Location: `/opt/toolchains/dc/arm-eabi`
- **Host Toolchain**: Used for compiling various tools required during the build process.

---

## Usage

This image is compatible with [KallistiOS (KOS)](https://github.com/KallistiOSUnchained/KallistiOS), the open-source development library for Sega Dreamcast. You can use it to compile KOS and related tools effortlessly.

### Example: Compiling KallistiOS
Run the following command to compile KallistiOS with the Docker image:
```bash
docker run --rm \
  -v $(path/to/kos):/opt/toolchains/dc/kos \
  -w /opt/toolchains/dc/kos \
  ghcr.io/kallistiosunchained/dc-toolchain:$(toolchain-tag) \
  /bin/bash -c "source environ.sh.master && make"
```

**Explanation of Flags and Arguments**:
- `--rm`: Automatically remove the container after the command completes.
- `-v $(path/to/kos):/opt/toolchains/dc/kos`: Mount your KallistiOS source directory (`path/to/kos`) into the container.
- `-w /opt/toolchains/dc/kos`: Set the working directory inside the container to `/opt/toolchains/dc/kos`.
- `ghcr.io/kallistiosunchained/dc-toolchain:$(toolchain-tag)`: Specify the Docker image and tag to use. Replace `$(toolchain-tag)` with the appropriate version (e.g., `latest`, `13.3-legacy`).
- `/bin/bash -c "source environ.sh.master && make"`: Source the KOS environment script and build everything.

---

## toolchain-tag

The following tags are available for this Docker image:

- `latest`: Latest stable version (14.2-stable).
- `13.3-legacy`: Legacy version.
- `14.2-stable`: Recommended version for most users.
- `15.0-dev`: Development version with the latest features (may include breaking changes).

---
