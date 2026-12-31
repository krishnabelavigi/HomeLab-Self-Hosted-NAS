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
# Linux Mint Bootable USB Creation

## Rufus Configuration

| Setting | Configuration |
|---|---|
| Tool | Rufus |
| Boot image | Linux Mint XFCE 64-bit ISO |
| USB Drive | 8 GB |
| Partition Scheme | **MBR** |
| Target System | **BIOS or UEFI** |
| File System | FAT32 (Default) |
| Persistence | Disabled |
| Writing Mode | ISO Image Mode |

## Purpose

Create a bootable Linux Mint XFCE USB drive using Rufus.

## Steps

1. Insert the 8 GB USB drive.
2. Open Rufus.
3. Select the USB drive.
4. Select the Linux Mint XFCE 64-bit ISO.
5. Configure the settings listed above.
6. Click **START**.
7. Select **ISO Image Mode** if prompted.
8. Confirm the USB formatting warning.
9. Wait until Rufus displays **READY**.

## Important Notes

- All existing data on the USB drive will be erased.
- Persistence is disabled.
- The USB is intended for booting Linux Mint in live mode.
- Boot compatibility depends on the laptop's firmware. If necessary, select the UEFI USB entry in the boot menu.

## Status

- [ ] USB drive selected
- [ ] ISO image selected
- [ ] Rufus settings configured
- [ ] Bootable USB created
- [ ] USB boot tested

## Disk Partitioning

Used GParted to prepare the 128 GB SSD with a GPT partition table.

The disk was divided into two main Linux partitions, along with an EFI boot partition.

| Partition | Mount Point | Filesystem | Allocation | Purpose |
|---|---|---|---|---|
| EFI System | `/boot/efi` | FAT32 | 512 MB | UEFI boot |
| Root | `/` | ext4 | 30 GB | Operating system and applications |
| NAS Storage | `/srv/nas` | ext4 | 88.7 GB | NAS data and shared files |

### Directory Structure

```text
/srv/nas/
├── public/
├── private/
├── media/
├── backups/
├── videos/
└── projects/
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

## NAS Configuration Steps

### 1. Update System Packages

```bash
sudo apt update && sudo apt upgrade -y
```
Update package lists and upgrade all installed packages.

### 2. Install Samba

```bash
sudo apt install samba -y
```
Install Samba for network file sharing.

### 3. Create NAS User Group

```bash
sudo groupadd nasusers
```
Create a Linux group named `nasusers` to manage NAS access.

```bash
sudo usermod -aG nasusers <user>
```
Add the specified Linux user to the `nasusers` group.

### 4. Create NAS Directory Structure

```bash
sudo mkdir -p /srv/nas/{public,private,media,backups,projects}
```
Create the NAS root directory and its subdirectories.

### 5. Configure Ownership and Permissions

```bash
sudo chown -R root:nasusers /srv/nas
```
Set `root` as the owner and `nasusers` as the group owner of the NAS directory and its contents.

```bash
sudo chmod -R 2775 /srv/nas
```
Grant read, write, and execute permissions to the owner and group, and read and execute permissions to others. The setgid bit ensures new files and directories inherit the parent directory's group.

### 6. Configure Samba

```bash
sudo nano /etc/samba/smb.conf
```
Open the Samba configuration file for editing.

Add the `[NAS]` and `[NAS-PUBLIC]` share configurations at the bottom of the file.

Refer to the configuration files available in the repository's `config` folder.

### 7. Configure Samba User Authentication

```bash
sudo smbpasswd -a <user>
```
Create a Samba password for the specified Linux user.

```bash
sudo smbpasswd -e <user>
```
Enable the specified Samba user account.

### 8. Restart Samba Service

```bash
sudo testparm
```
Validate the Samba configuration for syntax errors.

```bash
sudo systemctl restart smbd
```
Restart the Samba service to apply the configuration changes.

## Screenshots (NAS)

<img width="1366" height="768" alt="Screenshot_2026-12-31_18-00-17" src="https://github.com/user-attachments/assets/ce2d33b0-670f-4023-94c0-54b31356fe91" />



<img width="1366" height="768" alt="Screenshot_2026-12-31_18-00-44" src="https://github.com/user-attachments/assets/90f74e9d-1a5f-4140-9ccc-aa9db64e9937" />



<img width="1366" height="768" alt="Screenshot_2026-12-31_18-00-56" src="https://github.com/user-attachments/assets/a98da1fa-6ec8-493c-a905-0169968119de" />



<img width="1366" height="768" alt="Screenshot_2026-12-31_18-01-06" src="https://github.com/user-attachments/assets/47fe6d21-944a-4587-9e3b-ad50f4537d7a" />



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
