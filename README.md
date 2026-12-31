# Home NAS Server

A lightweight home NAS (Network Attached Storage) built using **Linux Mint 27 Xfce Edition**. The goal is to provide centralized network storage with Windows and Linux file-sharing support.

## Hardware Specifications

| Component | Specification |
|---|---|
| Processor | Intel Core i3 (7th Generation) |
| RAM | 4 GB |
| Storage | 128 GB SSD |
| Operating System | Linux Mint 27 Xfce Edition |
| Network | Wi-Fi |

## Why Linux Mint Xfce?

Linux Mint Xfce was selected because the hardware is relatively old and has limited resources.

- Lightweight desktop environment.
- Lower resource consumption.
- Suitable for systems with 4 GB RAM.
- Provides a graphical interface for local administration.
- Supports SSH for remote administration.

## Installation Preparation

### Creating a Bootable USB

Used **Rufus 4.16.2445** on Windows to create a bootable Linux Mint installation USB.

| Setting | Configuration |
|---|---|
| Tool | Rufus |
| Boot image | Linux Mint 27 Xfce 64-bit ISO |
| USB Drive | 8 GB |
| Partition Scheme | GPT |
| Target System | UEFI (non-CSM) |
| File System | FAT32 |
| Persistence | Disabled |
| Writing Mode | ISO Image Mode |

## Disk Partitioning

Used GParted to prepare the 128 GB SSD with a GPT partition table.

The disk was divided into two main Linux partitions, along with an EFI boot partition.

| Partition | Mount Point | Filesystem | Allocation | Purpose |
|---|---|---|---|---|
| EFI System | `/boot/efi` | FAT32 | 512 MB | UEFI boot |
| Root | `/` | ext4 | 30 GB | Operating system and applications |
| NAS Storage | `/srv/nas` | ext4 | Remaining space | NAS data and shared files |

### Directory Structure

```text
/
├── boot/
│   └── efi/
│
└── srv/
    └── nas/
        ├── shared/
        ├── documents/
        ├── media/
        └── backups/
```

**Partitioning strategy:**

- Keep the operating system separate from NAS data.
- Allocate 30 GB to the root filesystem.
- Use the remaining SSD capacity for NAS storage.
- Keep NAS data organized under `/srv/nas`.

## Planned NAS Services

| Service | Purpose | Status |
|---|---|---|
| Samba | Windows file sharing | Planned |
| Samba / SMB | Linux file sharing | Planned |
| OpenSSH | Remote administration | Planned |
| UFW | Firewall | Planned |
| Smartmontools | SSD health monitoring | Planned |

## Network Configuration

- Network connectivity: Wi-Fi
- Hostname: `home-nas`
- Linux username: `nasadmin`
- Network access: Local network

## Administration

The NAS will support both:

- Local administration through the Xfce graphical desktop.
- Remote administration through SSH.

## Future Improvements

- [ ] Configure Samba file sharing.
- [ ] Configure shared folder permissions.
- [ ] Enable and configure SSH.
- [ ] Configure UFW firewall.
- [ ] Configure static DHCP reservation on the router.
- [ ] Optimize Wi-Fi connectivity.
- [ ] Configure SSD health monitoring.
- [ ] Implement an external backup strategy.
- [ ] Document NAS maintenance procedures.

## Project Goals

1. Build a lightweight and reliable home NAS.
2. Enable centralized file sharing between Windows and Linux devices.
3. Keep operating system and NAS data on separate partitions.
4. Minimize resource consumption on older hardware.
5. Maintain the ability to administer the NAS locally and remotely.

---

**Operating System:** Linux Mint 27 Xfce  
**Project:** Home NAS Server  
**Storage:** 128 GB SSD  
**Architecture:** 64-bit
