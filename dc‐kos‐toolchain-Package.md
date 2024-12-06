
# dc-kos-toolchain

The `dc-kos-toolchain` Docker image is a comprehensive development environment for **Sega Dreamcast**, pre-configured with toolchains and KallistiOS (KOS) to streamline Dreamcast software development.

## Included Components

The image includes:
- **SH-ELF Toolchain**: Targets the Dreamcast's main CPU (Hitachi SH-4).
  Location: `/opt/toolchains/dc/sh-elf`
- **ARM-EABI Toolchain**: Targets the audio chip (ARM7-based).
  Location: `/opt/toolchains/dc/arm-eabi`
- **Host Toolchain**: Used for compiling various development tools.
- **KallistiOS**: Pre-installed open-source Dreamcast development library.
  Location: `/opt/toolchains/dc/kos`
- **kos-ports**: Pre-installed kos-ports libraries.
  Location: `/opt/toolchains/dc/kos/kos-ports`
---

## Usage

The `dc-kos-toolchain` image simplifies building Dreamcast applications with KallistiOS. The following example demonstrates how to use the image:

### Example: Building a Dreamcast Application
To compile your Dreamcast application using KOS:
```bash
docker run --rm \
  -v $(path/to/your-project):/opt/toolchains/dc/your-project \
  -w /opt/toolchains/dc/your-project \
  ghcr.io/kallistiosunchained/dc-kos-toolchain:$(toolchain-tag) \
  make
```

**Explanation of Flags and Arguments**:
- `--rm`: Automatically removes the container after the command completes.
- `-v $(path/to/...):...`: Mounts your project directory into the container.
- `-w ...`: Sets the working directory inside the container.
- `ghcr.io/kallistiosunchained/dc-kos-toolchain:$(toolchain-tag)`: Specifies the Docker image and tag to use. Replace `$(toolchain-tag)` with the appropriate version (e.g., `latest`, `13.3-legacy`).
- `make`: Builds the specified project.

---

## toolchain-tag

The following tags are available for this Docker image:

- `latest`: Points to the latest stable release of KOS and toolchains.
- `13.3-legacy`: Legacy version for older toolchains and compatibility.
- `14.2-stable`: Recommended version for most users.
- `15.0-dev`: Development version with the latest features (may include breaking changes).

---
