# 🛡️ Pi-hole Deployment on Proxmox VE

This guide documents how I deploy **Pi-hole** on my Lenovo ThinkCentre Proxmox host to provide network-wide ad blocking and local DNS resolution.

## 📋 Prerequisites
- Proxmox VE installed and accessible via Web UI.
- A static IP address reserved on the router for the Pi-hole container/VM.

## 🚀 Deployment Options

### Option A: Lightweight Debian LXC Container (Recommended on Proxmox)
1. Download a **Debian 12** CT template in Proxmox (`local -> CT Templates`).
2. Create an unprivileged LXC container:
   - **CPU:** 1 Core
   - **RAM:** 512 MB
   - **Disk:** 4 GB
   - **Network:** Static IPv4 (e.g., `192.168.1.50/24`) + Gateway IP
3. Start the container, open the console, and update packages:
   ```bash
   apt update && apt upgrade -y && apt install curl -y
   ```
4. Run the official Pi-hole automated installer:
   ```bash
   curl -sSL https://pi-hole.net | bash
   ```

### Option B: Docker Compose (Inside a Docker VM/LXC)
```yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"
    environment:
      TZ: 'Europe/Rome'
      WEBPASSWORD: 'change_this_password'
    volumes:
      - './etc-pihole:/etc/pihole'
      - './etc-dnsmasq.d:/etc/dnsmasq.d'
    restart: unless-stopped
```

## 🌐 Post-Installation
1. Access the admin panel at `http://<PIHOLE_IP>/admin`.
2. Point the router's DHCP DNS server setting to `<PIHOLE_IP>` so all devices on the LAN use it automatically.
