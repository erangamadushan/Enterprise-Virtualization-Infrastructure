# Enterprise Virtualization & Remote Access Infrastructure

> A production-style virtualization infrastructure built using **Proxmox Virtual Environment (PVE)** to host Windows and Linux virtual machines with centralized backup, secure remote access, storage management, and disaster recovery.

![Platform](https://img.shields.io/badge/Platform-Proxmox%20VE-blue)
![Virtualization](https://img.shields.io/badge/Virtualization-KVM%2FQEMU-success)
![Backup](https://img.shields.io/badge/Backup-Proxmox%20Backup%20Server-red)
![Storage](https://img.shields.io/badge/Storage-TrueNAS-blue)
![Remote](https://img.shields.io/badge/Remote-TSplus-green)

---

# Project Overview

This project demonstrates the design, deployment, and administration of a production-style virtualization environment using **Proxmox Virtual Environment (PVE)**.

The infrastructure hosts multiple Windows and Linux virtual machines while providing secure remote access, centralized backup, disaster recovery, and storage management.

The environment was built to gain practical experience in virtualization, Windows Server administration, Linux administration, networking, storage systems, backup strategies, and enterprise infrastructure management.

---

# Objectives

- Deploy a production-style virtualization platform
- Host multiple Windows and Linux virtual machines
- Configure centralized backup and disaster recovery
- Implement secure remote access for users
- Learn enterprise networking concepts
- Practice Windows and Linux administration
- Configure centralized storage
- Improve troubleshooting and infrastructure management skills

---

# Infrastructure Architecture

```
                            Internet
                                │
                          No-IP DDNS
                                │
                    ────────────────────────
                    AWS EC2 Relay (Ubuntu)
                     frps (80, 443, 3389)
                    ────────────────────────
                                ▲
                     Outbound FRP Tunnel (:7000)
                        (Bypasses ISP CGNAT /
                         No Port Forwarding)
                                │
                    ────────────────────────
                    Proxmox VE Host
                    ────────────────────────
                                │
     ┌──────────────┬──────────────┬───────────────┐
     │              │              │               │
 Windows Server  Windows Server  Ubuntu Server  TrueNAS
 (frpc service)
     │
     ├────────── TSplus Remote Access (Web + RDP)
     │
     └────────── Windows Client Generator (.exe)

                │
      Proxmox Backup Server
                │
        BACKUP Datastore
```

---

# Virtual Machines

| Virtual Machine | Purpose |
|-----------------|----------|
| Windows Server 1 | TSplus Remote Desktop Server |
| Windows Server 2 | Application Server |
| Windows Server 3 | Testing Environment |
| Windows Server 4 | Development Environment |
| Ubuntu Server | Linux Administration & Services |
| TrueNAS | Network Attached Storage |
| Proxmox Backup Server | Backup & Disaster Recovery |

---

# Features

## Virtualization

- Installed and configured Proxmox VE
- Created and managed multiple virtual machines
- Configured CPU, memory, and storage allocation
- VM snapshots
- VM cloning
- Auto-start configuration
- QEMU Guest Agent integration
- Virtual hardware configuration
- ISO management

---

## Backup & Disaster Recovery

Implemented a dedicated **Proxmox Backup Server (PBS)**.

Features include:

- Snapshot-based VM backups
- Incremental backups
- Backup verification
- Scheduled backup jobs
- Backup datastore management
- VM restoration testing
- Disaster recovery planning

---

## Storage

Configured storage infrastructure using:

- Local-LVM
- ISO Storage
- Backup Storage
- TrueNAS Storage

Implemented:

- Virtual disk management
- Storage monitoring
- Backup datastore
- Capacity management

---

## Remote Access

Configured enterprise remote desktop infrastructure using **TSplus Remote Access**.

Features include:

- Multi-user Remote Desktop Sessions
- Published Applications
- Secure Gateway
- Remote user authentication
- Browser-based access

---

## Windows Client Generator

Used **TSplus Windows Client Generator** to simplify customer access.

Implemented:

- One-click Remote Desktop executable (.exe)
- Preconfigured connection settings
- Easy deployment for end users
- Simplified remote connectivity

---

## Networking

Configured networking using:

- Linux Bridge Networking
- Static IP Addressing
- CGNAT Traversal via Reverse Proxy Tunneling (`frp` on AWS EC2 Relay + Windows `frpc` service)
- AWS EC2 Security Groups (`22`, `80`, `443`, `3389`, `7000`)
- No-IP Dynamic DNS (pointed to AWS EC2 Relay IP for client-side VPN-free access)
- Internal LAN Communication
- Internet Connectivity

---

## CGNAT Bypass & Reverse Tunneling (`frp`)

To support end-user **TSplus Web (`80`/`443`)** and **Windows Client Generator `.exe` (`3389`)** behind an ISP without port forwarding (CGNAT), without requiring VPN software on client PCs:

- Deployed an **Ubuntu AWS EC2** relay running **`frps`** (`systemd` service, token-authenticated, port-restricted to `80`, `443`, `3389`)
- Configured **`frpc`** on **Windows Server 1** via Windows Task Scheduler (`SYSTEM`, auto-start on boot) establishing an outbound tunnel to the relay on port `7000`
- Pointed **No-IP DDNS** to the AWS relay public IP so clients connect seamlessly via browser or `.exe`

See [docs/cgnat-frp-relay.md](docs/cgnat-frp-relay.md) for the sanitized configuration guide.

---

## Dynamic DNS

Configured **No-IP Dynamic DNS** mapped to the public relay endpoint to provide a static hostname for TSplus Web and `.exe` clients.

Features:

- Static hostname for end-user `.exe` and web portal access
- Decoupled from ISP CGNAT / dynamic WAN IP changes
- Reliable remote connectivity without client-side VPN software

---

## Remote Administration

Infrastructure administration performed using:

| Tool | Purpose |
|------|----------|
| mRemoteNG | Centralized remote management |
| Microsoft RDP | Windows Server administration |
| SSH | Linux administration |
| Proxmox Web Interface | Hypervisor management |

---

# Technologies Used

## Virtualization

- Proxmox VE
- KVM/QEMU

## Backup

- Proxmox Backup Server
- Snapshot Backups
- Disaster Recovery

## Operating Systems

- Windows Server
- Ubuntu Server
- TrueNAS

## Remote Access

- TSplus Remote Access
- TSplus Windows Client Generator
- Microsoft Remote Desktop

## Networking

- AWS EC2 (Ubuntu Relay)
- `frp` (Fast Reverse Proxy — `frps` / `frpc`)
- No-IP Dynamic DNS
- Linux Bridge
- TCP/IP

## Administration

- mRemoteNG
- SSH
- RDP

---

# Skills Demonstrated

### Infrastructure

- Enterprise Virtualization
- Hypervisor Administration
- Virtual Machine Management
- Infrastructure Deployment

### Windows Administration

- Windows Server
- Remote Desktop Services
- TSplus Administration

### Linux Administration

- Ubuntu Server
- SSH Administration
- Package Management
- Service Management

### Networking

- Linux Bridge
- Static IP Configuration
- Dynamic DNS
- CGNAT Traversal & Reverse Proxy Tunneling (`frp`)
- Cloud Firewall / Security Groups
- TCP/IP Networking

### Storage

- TrueNAS
- Local-LVM
- Backup Storage
- Virtual Disk Management

### Backup & Recovery

- Proxmox Backup Server
- Snapshot Backups
- Restore Testing
- Backup Verification
- Disaster Recovery

### Remote Administration

- mRemoteNG
- RDP
- SSH
- Web-based Administration

### Troubleshooting

- VM Performance
- Storage Issues
- Backup Configuration
- Network Connectivity
- Remote Access Configuration

---

# Screenshots

## Proxmox Dashboard

```
screenshots/dashboard.png
```

---

## Virtual Machines

```
screenshots/virtual-machines.png
```

---

## Backup Server

```
screenshots/pbs-dashboard.png
```

---

## Backup Jobs

```
screenshots/backup-jobs.png
```

---

## TSplus Remote Access

```
screenshots/tsplus.png
```

---

## TrueNAS

```
screenshots/truenas.png
```

---

## Network Topology

```
screenshots/network-topology.png
```

---

# Project Structure

```
Enterprise-Virtualization-Infrastructure
│
├── README.md
│
├── diagrams
│   ├── architecture.png
│   └── network-topology.png
│
├── screenshots
│   ├── dashboard.png
│   ├── virtual-machines.png
│   ├── pbs-dashboard.png
│   ├── backup-jobs.png
│   ├── tsplus.png
│   ├── truenas.png
│   └── network-topology.png
│
└── docs
    ├── cgnat-frp-relay.md
    ├── installation.md
    ├── networking.md
    ├── backup.md
    ├── tsplus.md
    ├── noip-ddns.md
    ├── storage.md
    └── troubleshooting.md
```

---

# Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise virtualization using Proxmox VE
- Windows Server administration
- Linux server administration
- Storage management with TrueNAS
- Virtual networking
- Backup and disaster recovery
- Dynamic DNS configuration
- Remote desktop infrastructure
- Infrastructure monitoring
- Troubleshooting enterprise environments

---

# Future Improvements

- Multi-node Proxmox Cluster
- High Availability (HA)
- Ceph Storage
- ZFS Storage Pools
- VLAN Segmentation
- Reverse Proxy
- SSL Certificates
- Active Directory Domain Services
- Grafana Monitoring
- Zabbix Monitoring
- Docker
- Kubernetes
- VPN Access
- Automated Backup Policies

---

# Author

**Eranga Madushan**

System Administration • Infrastructure • Virtualization • Networking

---

# License

This project is shared for educational and portfolio purposes.
