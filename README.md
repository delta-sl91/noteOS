# noteOS

**Let's focus on your ideas.**

noteOS is a Debian-based operating system focused on productivity, accessibility, education and distraction-free writing.

Its goal is to provide a simple environment for writing, reading, organizing ideas and studying, without unnecessary distractions.

## Current Status

noteOS is currently in early development.

The first release is based on Debian 13 (Trixie) and XFCE, with a lightweight selection of preinstalled applications and a few initial visual customizations.

The visual identity, desktop environment and other features are still being developed.

## Features

- Debian 13 (Trixie)
- XFCE desktop environment
- Lightweight application selection
- Accessibility tools
- Brazilian Portuguese and English language support

## Download

The first experimental release is available:

**[noteOS 0.1 - Initial Development](https://github.com/delta-sl91/noteOS/releases/tag/v0.1)**

Download the ISO and run it in a virtual machine to test the Live environment.

## Building

### Requirements

#### Build environment
- Debian 13 (Trixie)
- live-build
- An internet connection
- Sufficient disk space

#### Virtual machine (for testing)
- VirtualBox or another virtualization platform
- **1 GB RAM:** Absolute minimum, with very limited usage. Only one application at a time is recommended.
- **2 GB RAM:** Minimum for general use.
- **4 GB RAM:** Recommended for a smoother experience.
- 2 CPU cores recommended
- At least 20 GB of virtual disk space
- Virtual optical drive with the noteOS ISO attached

### Build instructions

Clone the repository:

```bash
git clone https://github.com/delta-sl91/noteOS.git
cd noteOS/distro
```

Install live-build:

```bash
sudo apt update
sudo apt install live-build
```

Build the ISO:

```bash
sudo lb build
```

The generated ISO will be located in the `distro` directory.

## Development

noteOS is an experimental open-source project. Contributions, ideas and improvements are welcome.

Features and visual elements may change between releases.

## License

See the LICENSE file for licensing information.

---

**Let's focus on your ideas.**
