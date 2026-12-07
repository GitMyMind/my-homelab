# 🏠 Home Lab Infrastructure & Documentation

Welcome to my personal home lab repository! I am building and documenting a home server environment from scratch on a **Lenovo ThinkCentre Mini PC** running **Proxmox VE**.

The purpose of this repository is to document my architecture, configurations, deployment steps, and lessons learned openly so other beginners entering the self-hosting and virtualization world have a clear, reproducible reference.

## 🖥️ Hardware & Core Stack
- **Server Hardware:** Lenovo ThinkCentre Mini PC
- **Hypervisor:** Proxmox VE
- **Virtualization Strategy:** Lightweight Linux Containers (LXC) & Virtual Machines (VMs)
- **Networking & DNS:** Pi-hole (Network-wide ad blocking & local DNS)

## 🚀 Deployed & Planned Services
- [x] **Proxmox VE** – Base hypervisor setup and storage/network configuration
- [ ] **Pi-hole** – Network-wide DNS sinkhole and ad blocker ([View Setup Guide](./services/pihole/README.md))
- [ ] **Nginx Proxy Manager** – Reverse proxy with local SSL certificates *(Planned)*
- [ ] **WireGuard / Tailscale** – Secure remote VPN access to the home network *(Planned)*
- [ ] **Homepage** – Unified dashboard for all self-hosted services *(Planned)*

## 📂 Repository Structure
```text
.
├── docs/               # Architecture diagrams, Proxmox notes, and troubleshooting logs
└── services/           # Step-by-step deployment guides and configuration templates
    └── pihole/         # Pi-hole LXC & Docker setup documentation
```

## 🎯 Learning Objectives
- Master virtualization, backups, and container management in Proxmox VE.
- Understand local networking, static IP allocation, DNS resolution, and reverse proxies.
- Build clean, reproducible documentation and infrastructure templates from day one.

## 🤝 Feedback & Contributions
I am learning in public! If you have suggestions, best practices, or spot anything that could be improved in my configurations, feel free to open an issue or submit a pull request.
