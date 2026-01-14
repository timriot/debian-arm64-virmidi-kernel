# Debian ARM64 Kernel with snd-virmidi

GitHub Actions workflow to build a Debian-compatible ARM64 kernel with `CONFIG_SND_VIRMIDI=m` enabled.

## Why?

Debian's stock ARM64 kernels have `CONFIG_SND_VIRMIDI=n` (disabled). This module is required for virtual MIDI ports in ALSA development environments.

## Usage

1. Go to **Actions** tab
2. Click **Build ARM64 Kernel with snd-virmidi**
3. Click **Run workflow**
4. Wait ~45-60 minutes
5. Download the `linux-arm64-virmidi-kernel` artifact

## Installation (Lima VM)

```bash
# Copy to VM
limactl cp linux-image-*.deb alsa-dev:/tmp/kernel.deb

# Install
limactl shell alsa-dev -- sudo dpkg -i /tmp/kernel.deb

# Reboot VM
limactl stop alsa-dev && limactl start alsa-dev

# Verify
limactl shell alsa-dev -- modprobe snd-virmidi midi_devs=4
limactl shell alsa-dev -- cat /proc/asound/cards
```

## How it works

1. Downloads Debian's actual kernel .deb package
2. Extracts the complete config from `/boot/config-*`
3. Enables `CONFIG_SND_VIRMIDI=m`
4. Builds kernel with matching vanilla source (6.1.148)
5. Produces installable .deb packages

## Kernel details

- **Base**: Debian Bookworm linux-image-6.1.0-39-arm64
- **Version**: 6.1.148-virmidi
- **Architecture**: arm64 (aarch64)
- **Module signing**: Disabled (unsigned modules load fine)
