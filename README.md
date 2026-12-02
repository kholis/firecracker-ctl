# Firecracker microVM Manager (`fc-ctl`)

A lightweight Bash CLI to manage the full lifecycle (`create`, `start`, `stop`, `restart`, `delete`, `list`, `ssh`, `console`) of Linux Firecracker microVMs.

By default, state and images are stored in `~/firecracker` (override with `FIRECRACKER_HOME`).

## Features

- **Multi-distro rootfs builder**: Uses Docker images exported to `ext4` with `systemd` (or `openrc` for Alpine), `sshd`, `ttyS0` serial autologin, and static networking preconfigured.
- **Default VM spec**: `1` vCPU, `1024` MiB RAM, `10G` sparse `ext4` disk (overrideable per VM).
- **Conflict-free `192.168.x.0/24` networking**:
  - Automatically selects an unused `192.168.<X>.0/24` subnet (`150`–`250`) by checking `ip -br a`, `ip route`, and existing VM configs.
  - Leaves `10.0.0.0/8` and `172.16.0.0/12` untouched for corporate VPN routes.
  - Configures host TAP (`fc-vm<X>`) and `iptables` NAT/MASQUERADE automatically on `start`, and cleans up the TAP device on `stop`.

## Prerequisites

- Linux host with `/dev/kvm` access
- `docker`, `curl`, `tar`, `mkfs.ext4`, `ip`, `iptables`, `sudo`

## Directory Layout

```text
~/firecracker/             # or $FIRECRACKER_HOME
├── bin/firecracker        # Firecracker binary (v1.15.0)
├── kernels/vmlinux-6.1.155
└── vms/<vm-name>/
    ├── metadata.env       # Distro, spec, IP/MAC/TAP metadata
    ├── vm-config.json     # Firecracker configuration
    ├── rootfs.ext4        # Guest root filesystem
    ├── console.log        # Serial console output (background mode)
    ├── firecracker.pid    # Running PID
    └── firecracker.sock   # Firecracker API socket
```

## Quick Start

### 1. Initialize Firecracker & Kernel

```bash
./fc-ctl setup
```

*(Note: `fc-ctl create` also runs `setup` automatically if the binary or kernel is missing.)*

#### Optional: Build a VPN-Enabled Kernel (`PPP`, `IPsec/ESP`, `TUN`, `WireGuard`)

The default Firecracker CI kernel (`vmlinux-6.1.155`) is stripped of `PPP` and `IPsec/ESP` support. To build `vmlinux-6.1-vpn` with those features compiled in (and automatically used for new VMs):

```bash
./fc-ctl build-kernel --update-vms
```

### 2. Create VMs

```bash
# Debian 13 (Trixie) with default spec: 1 vCPU, 1024 MiB RAM, 10G disk
./fc-ctl create deb13 --distro debian

# RHEL-compatible (Rocky Linux 8)
./fc-ctl create rhel8 --distro rhel

# Ubuntu 24.04 with custom resources
./fc-ctl create ubu24 --distro ubuntu --vcpus 2 --mem 2048 --disk 20G

# Force a specific 192.168.<octet>.0/24 subnet
./fc-ctl create alpine1 --distro alpine --octet 200
```

#### Supported `--distro` Aliases

| Alias | Docker Image |
| --- | --- |
| `debian`, `debian13`, `trixie` | `debian:trixie` |
| `debian12`, `bookworm` | `debian:bookworm` |
| `ubuntu`, `ubuntu2404`, `noble` | `ubuntu:24.04` |
| `ubuntu2204`, `jammy` | `ubuntu:22.04` |
| `rhel`, `rhel8`, `rocky`, `rocky8` | `rockylinux:8` |
| `rhel9`, `rocky9` | `rockylinux/rockylinux:9` |
| `alma`, `almalinux` | `almalinux:9` |
| `ubi9` | `redhat/ubi9:latest` |
| `fedora` | `fedora:41` |
| `alpine` | `alpine:latest` |
| `<custom-image:tag>` | Any Debian/Ubuntu/RHEL/Alpine-based image |

### 3. Start, Access, and Inspect VMs

```bash
# Start in background (writes serial output to console.log)
./fc-ctl start deb13

# Or start attached to interactive serial console (type 'poweroff' inside guest to exit)
./fc-ctl start deb13 --attach

# List all VMs, state, specs, and IPs
./fc-ctl list

# SSH into a running VM (default credentials: root / root)
./fc-ctl ssh deb13
./fc-ctl ssh deb13 "uname -a"

# Follow serial console log (Ctrl+C to exit tail)
./fc-ctl console deb13
```

### 4. Stop, Restart, and Delete VMs

```bash
# Graceful shutdown via Firecracker SendCtrlAltDel (falls back to SIGTERM/SIGKILL)
./fc-ctl stop deb13

# Force kill immediately
./fc-ctl stop deb13 --force

# Restart
./fc-ctl restart deb13

# Delete VM and its disk image (use -y to skip confirmation)
./fc-ctl delete deb13 -y
```

## Environment Overrides

- `FIRECRACKER_HOME`: Base directory for binaries, kernels, and VMs (default: `~/firecracker`)
- `FIRECRACKER_KERNEL`: Override kernel image path (default: `vmlinux-6.1-vpn` if built, otherwise `vmlinux-6.1.155`)
- `FC_VER`: Firecracker release version for `setup` (default: `v1.15.0`)
