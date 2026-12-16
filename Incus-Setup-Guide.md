# Incus VPS Container Setup and Management Guide

Create isolated Ubuntu environments on a shared Contabo VPS, allowing each user to install and manage their own applications, Nginx and databases without host sudo access.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Step 1: Install Incus](#step-1-install-incus)
- [Step 2: Initialize Incus](#step-2-initialize-incus)
- [Step 3: Create a container](#step-3-create-a-container)
- [Step 4: Configure networking](#step-4-configure-networking)
- [Step 5: Create a user and install SSH](#step-5-create-a-user-and-install-ssh)
- [Step 6: Protect host services](#step-6-protect-host-services)
- [Step 7: Configure Contabo firewall](#step-7-configure-contabo-firewall)
- [Step 8: Configure SSH forwarding](#step-8-configure-ssh-forwarding)
- [Step 9: Connect and verify](#step-9-connect-and-verify)
- [Step 10: Secure SSH and network access](#step-10-secure-ssh-and-network-access)
- [Storage monitoring](#storage-monitoring)
- [Resource management](#resource-management)
- [Container management](#container-management)
- [Application deployment](#application-deployment)
- [Troubleshooting](#troubleshooting)
- [Summary](#summary)

## Prerequisites

- Ubuntu 24.04 LTS VPS with root or sudo access; tested setup: 4 vCPUs, approximately 8 GiB RAM, 96 GB disk.
- Contabo control panel access and an existing SSH connection to the host.
- Existing UFW firewall; preserve existing SSH and application rules. Do not enable or reset a firewall blindly on a remote production host.
- At least 25 GiB of host storage available for the example pool, plus sufficient host operating headroom.

**Naming convention:** Replace `developer1` with your chosen container name and `devuser` with your chosen Linux username. They may be identical. Replace `YOUR_VPS_IP` with the host public IP. Choose a unique external SSH port for every container (2222 is the example). Commands use Bash on the host unless marked otherwise.

```sh
ssh root@YOUR_VPS_IP
```

Set reusable variables in the host shell (repeat after reconnecting):

```sh
CONTAINER=developer1
USERNAME=devuser
SSH_PORT=2222
BRIDGE=incusbr0
```

Check available resources:

```sh
cat /etc/os-release
nproc
free -h
df -h /
systemd-detect-virt
ss -tulpn
ufw status
```

Incus containers share the host kernel. Unprivileged containers provide isolation but are not equivalent to separate virtual machines. No host Linux account is required for the guest user.

## Step 1: Install Incus

```sh
apt update
apt install -y incus btrfs-progs
incus version
```

If a kernel update is pending, schedule any host reboot separately. It is not required merely to initialize Incus. For an existing PM2 deployment, `pm2 save` saves the process list but does not itself configure startup on reboot.

## Step 2: Initialize Incus

Run once on a new Incus host:

```sh
incus admin init
```

Use the following answers (prompt wording may vary by version):

| Question | Answer |
|---|---|
| Would you like to use Incus clustering? | no |
| Do you want to configure a new storage pool? | yes |
| Name of the new storage pool | default |
| Name of the storage backend | btrfs |
| Create a new BTRFS pool? | yes |
| Use an existing empty block device? | no |
| Size in GiB of the new loop device | 25 |
| Create a new local network bridge? | yes |
| Name of the new bridge | incusbr0 |
| IPv4 address | auto |
| IPv6 address | none |
| Make the Incus server available over the network? | no |
| Update stale cached images automatically? | yes |
| Print a YAML initialization preseed? | no |

The 25 GiB loop-backed Btrfs pool is shared by containers and images. It is not 25 GiB per user. Do not rerun initialization for each new user.

```sh
incus storage list
incus network list
incus profile show default
incus network show "$BRIDGE"
```

## Step 3: Create a container

```sh
incus launch images:ubuntu/24.04 "$CONTAINER" \
  -c limits.cpu=2 \
  -c limits.memory=2GiB \
  -c limits.memory.swap=false \
  -c security.privileged=false \
  -c boot.autostart=true \
  -d root,size=20GiB
incus list
```

| Setting | Value |
|---|---|
| OS | Ubuntu 24.04 |
| CPU | 2 logical CPUs available |
| RAM limit | 2 GiB |
| Swap | Disabled for container |
| Root disk quota | 20 GiB |
| Privileged | No |
| Autostart | Enabled |

Limits are not dedicated physical reservations. The shared pool and host resources must have sufficient capacity.

## Step 4: Configure networking

The tested bridge used `10.24.250.1/24`. Your automatically generated subnet may differ. Obtain the actual values:

```sh
incus network show "$BRIDGE"
CIDR=$(incus network get "$BRIDGE" ipv4.address)
GATEWAY=${CIDR%/*}
SUBNET=$(python3 -c 'import ipaddress,sys; print(ipaddress.ip_interface(sys.argv[1]).network)' "$CIDR")
WAN_IF=$(ip route show default | awk 'NR==1 {print $5}')
printf '%s\n' "$GATEWAY" "$SUBNET" "$WAN_IF"
```

Enable DHCP and NAT (these were checked during troubleshooting):

```sh
incus network set "$BRIDGE" ipv4.dhcp=true
incus network set "$BRIDGE" ipv4.nat=true
```

On the tested UFW-enabled host, DHCP and DNS were initially blocked. Allow these bridge services and outbound forwarding:

```sh
ufw allow in on "$BRIDGE" to any port 67 proto udp
ufw allow in on "$BRIDGE" to "$GATEWAY" port 53 proto udp
ufw allow in on "$BRIDGE" to "$GATEWAY" port 53 proto tcp
ufw route allow in on "$BRIDGE" out on "$WAN_IF" from "$SUBNET"
incus restart "$CONTAINER"
sleep 10
incus list
incus exec "$CONTAINER" -- ip -br addr
incus exec "$CONTAINER" -- ping -c 3 1.1.1.1
incus exec "$CONTAINER" -- getent hosts archive.ubuntu.com
```

The Contabo external firewall does not control internal bridge DHCP. The forwarding rule above is broad; further isolation is discussed in Step 10.

## Step 5: Create a user and install SSH

Run from the host:

```sh
incus exec "$CONTAINER" -- apt update
incus exec "$CONTAINER" -- apt install -y openssh-server sudo
incus exec "$CONTAINER" -- adduser "$USERNAME"
incus exec "$CONTAINER" -- usermod -aG sudo "$USERNAME"
incus exec "$CONTAINER" -- systemctl enable --now ssh
incus exec "$CONTAINER" -- systemctl is-active ssh
incus exec "$CONTAINER" -- id "$USERNAME"
```

Choose a strong unique password when prompted. Optional personal information may be left blank. Confirm with `y`. Expected: SSH `active` and user membership in `sudo`.

To enter the container directly from the host:

```sh
incus exec "$CONTAINER" -- bash
```

Use `exit` to return to the host. Do not accidentally run host firewall commands inside the container.

## Step 6: Protect host services

On the tested dedicated Incus bridge, a deny rule was inserted above existing public service rules. DHCP/DNS exceptions must precede it. The original attempt to insert duplicate allow rules was skipped by UFW; deleting and reinserting them fixed the ordering.

Run once for this bridge, after Step 4, from the host:

```sh
ufw insert 1 deny in on "$BRIDGE" to any
ufw delete allow in on "$BRIDGE" to any port 67 proto udp
ufw delete allow in on "$BRIDGE" to "$GATEWAY" port 53 proto udp
ufw delete allow in on "$BRIDGE" to "$GATEWAY" port 53 proto tcp
ufw insert 1 allow in on "$BRIDGE" to any port 67 proto udp
ufw insert 1 allow in on "$BRIDGE" to "$GATEWAY" port 53 proto udp
ufw insert 1 allow in on "$BRIDGE" to "$GATEWAY" port 53 proto tcp
ufw status numbered
```

Confirm DNS and DHCP allows appear above the bridge deny. This affects all containers on this bridge. Keep your existing host SSH session open. Do not repeat the bridge-wide setup for each new user.

## Step 7: Configure Contabo firewall

Open https://my.contabo.com/ and select the firewall assigned to your VPS. Add a rule:

| Field | Value |
|---|---|
| Display name | Developer 1 SSH (choose your own) |
| Direction (if shown) | Incoming |
| Type of Traffic | Custom |
| Protocol | TCP |
| Port(s) | 2222 |
| Source(s) | Trusted client public IPv4 with /32; or 0.0.0.0/0 if necessary |
| Action (if shown) | Allow / Accept |

Click Add Rule and wait for Active status. Preserve existing rules. The container's private IP is not the client's public source IP. Prefer a restricted source and SSH keys; opening to all IPv4 addresses exposes SSH to internet scanning.

## Step 8: Configure SSH forwarding

Check that the chosen port is unused on the host:

```sh
ss -lntp
```

```sh
incus config device add "$CONTAINER" ssh proxy \
  listen=tcp:0.0.0.0:$SSH_PORT \
  connect=tcp:127.0.0.1:22
ufw allow "$SSH_PORT"/tcp
```

For a restricted client, use `ufw allow from CLIENT_PUBLIC_IP to any port 2222 proto tcp` instead of the broad allow. Replace the IP and port. The original setup used a broad allow for testing.

Host port 22 remains unchanged; host port 2222 forwards to the container SSH service.

## Step 9: Connect and verify

From a separate local Windows CMD/PowerShell or Linux terminal (replace placeholders):

```sh
ssh devuser@YOUR_VPS_IP -p 2222
```

Before accepting a first-time host fingerprint, compare it with the host-side command:

```sh
incus exec "$CONTAINER" -- ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Inside the SSH session:

```sh
pwd
whoami
hostname
sudo -i
whoami
hostname
```

Expected: home `/home/devuser`, then `root` and the container hostname after sudo.

Test host service access from inside the container (replace gateway with the actual bridge address):

```sh
GATEWAY=10.24.250.1
for port in 22 80 443 8085; do
  timeout 3 bash -c "echo > /dev/tcp/$GATEWAY/$port" 2>/dev/null \
    && echo "Port $port: ACCESSIBLE" \
    || echo "Port $port: BLOCKED"
done
apt update
```

The original setup reported all four ports blocked and successful package updates. A failed connection alone does not prove firewall enforcement; a service may simply be unavailable. Run internet tests inside the container, not local Windows CMD.

## Step 10: Secure SSH and network access

**Recommended follow-up, not completed in the original setup.** Do this before handing over access.

On the user's local machine, generate an SSH key if needed:

```sh
ssh-keygen -t ed25519
```

Copy only the public key to the container user's `~/.ssh/authorized_keys` (never share the private key). On Linux with ssh-copy-id:

```sh
ssh-copy-id -p 2222 devuser@YOUR_VPS_IP
```

Alternatively paste the public key inside the user's container session:

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Test key login in a new terminal before disabling passwords. From inside the container, as sudo:

```sh
printf 'PermitRootLogin no\nPasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/00-local-hardening.conf
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication'
```

Keep a working session open and test again. The user's sudo password remains usable locally.

The bridge input deny is not complete tenant isolation. Review Docker forwarding rules, access to other containers, host public IP and private networks. For multiple untrusted users, prefer separate bridges and explicitly scoped egress policies or separate VMs. Test actual private destinations before handover; do not assume the four port tests cover them. Do not grant host Incus administration access to guest users.

## Storage monitoring

Run from the main VPS, without logging in as the guest:

```sh
incus exec "$CONTAINER" -- df -h /
incus storage volume info default "container/$CONTAINER"
incus config show "$CONTAINER" --expanded
incus storage info default
df -h /
```

- `df -h /` inside the container: filesystem-reported size, used, available and percentage; Btrfs reporting may reflect shared pool space rather than the exact quota.
- Volume info: Incus-reported volume usage, where supported.
- Expanded config: configured root disk quota (`size: 20GiB`).
- Storage info: entire shared pool usage.
- Host df: physical host filesystem headroom.

The difference between 25 GiB pool and 20 GiB quota is not guaranteed free space; images, snapshots, metadata and other volumes also consume space.

Live monitoring:

```sh
watch -n 2 "incus exec $CONTAINER -- df -h /"
```

Press Ctrl+C to stop. Find large directories (may take time):

```sh
incus exec "$CONTAINER" -- du -xhd1 / 2>/dev/null | sort -h
```

## Resource management

```sh
incus info "$CONTAINER"
incus exec "$CONTAINER" -- free -h
incus exec "$CONTAINER" -- nproc
incus config show "$CONTAINER" --expanded
```

Optional changes (check host/pool capacity first):

```sh
incus config set "$CONTAINER" limits.cpu=2
incus config set "$CONTAINER" limits.memory=3GiB
incus config device set "$CONTAINER" root size=22GiB
```

These are examples, not changes performed in the original setup. Avoid shrinking below actual usage. The 25 GiB pool is too small for multiple 20 GiB quotas if users fill them; plan additional capacity before adding users.

## Container management

```sh
incus list
incus info "$CONTAINER"
incus start "$CONTAINER"
incus stop "$CONTAINER"
incus restart "$CONTAINER"
incus exec "$CONTAINER" -- bash
incus config device show "$CONTAINER"
```

Reset guest password from host if needed:

```sh
incus exec "$CONTAINER" -- passwd "$USERNAME"
```

Optional snapshot and backup (check free storage first):

```sh
incus snapshot create "$CONTAINER" before-change
incus export "$CONTAINER" "/root/${CONTAINER}-backup.tar.gz"
```

Copy backups off the VPS. For databases, take application-consistent backups as well. Snapshots alone are not off-host backups.

To remove a container permanently, first back up its data and remove its external firewall rule:

```sh
incus stop "$CONTAINER"
incus delete "$CONTAINER"
ufw delete allow "$SSH_PORT"/tcp
```

Deletion destroys the container data. If a restricted UFW rule was used, delete that exact rule instead. Do not delete the shared bridge or pool while other containers use it.

## Application deployment

Users can install their own Nginx, Node.js, PM2, MySQL or PostgreSQL inside their containers using sudo. For example, inside the container:

```sh
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

For public websites, point domain DNS to the host public IP. The host administrator must configure a reverse proxy to the container's private IP and application port. Reserve a stable container IP before relying on it for production routing. Example host Nginx site (replace domain and IP):

```nginx
server {
    listen 80;
    server_name app.example.com;
    location / {
        proxy_pass http://10.24.250.183:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site using the host's existing Nginx configuration conventions, test with `nginx -t`, reload, and configure TLS. This is an optional deployment example, not a site deployed during the container setup. Users do not need host Nginx write access. Do not expose database ports publicly by default.

## Troubleshooting

| Symptom | Action |
|---|---|
| No container IPv4 | Check bridge profile, DHCP, UFW UDP 67, restart container |
| IP but no DNS | Check UFW TCP/UDP 53 to bridge gateway and rule order |
| DNS works but no internet | Check NAT, WAN interface and UFW routed rule |
| UFW skips inserting existing rule | Delete exact duplicate allow and reinsert above deny (Step 6) |
| SSH service missing | Install openssh-server inside container |
| External SSH timeout | Check Contabo rule Active, host UFW, proxy device and SSH service |
| Windows known_hosts permission denied | Local Windows file permission issue; repair ownership/write permissions without disabling host verification |
| Connection reset after installation | Reconnect to host and verify installation/service status; do not reinstall blindly |
| curl returns HTTP 403 | Server responded; use apt update inside container for package connectivity test |
| Disk full despite quota | Check shared Btrfs pool and host disk, images and snapshots |

## Summary

1. Install and initialize Incus once with Btrfs and a 25 GiB pool.
2. Launch an unprivileged Ubuntu container with 2 CPUs, 2 GiB RAM and 20 GiB quota.
3. Configure DHCP, DNS, NAT and UFW forwarding.
4. Create guest user, grant container sudo and enable SSH.
5. Protect host services, preserving bridge DHCP and DNS exceptions.
6. Add Contabo inbound TCP rule and host SSH proxy/UFW rule.
7. Verify external SSH, sudo, blocked host ports and package connectivity.
8. Complete SSH key hardening and broader network isolation before handing over access.
9. Monitor container usage, shared pool capacity and host resources.

Original setup verified SSH login, container sudo, four blocked host ports and working package updates. Full tenant isolation and key-only SSH were not verified. Optional management and deployment examples have not been executed as part of that setup.
