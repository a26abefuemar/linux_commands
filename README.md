# 🛠️ Ubuntu Linux Commands cheatsheet (Including some from Windows PowerShell)

## 📋 Table of Contents

- [1. User & Group Administration](#1-user--group-administration)
- [2. Network Configuration & Netplan](#2-network-configuration--netplan)
- [3. NetworkManager (`nmcli`) Management](#3-networkmanager-nmcli-management)
- [4. Name Resolution, DNS & Hosts File](#4-name-resolution-dns--hosts-file)
- [5. Service Diagnostics & Logs](#5-service-diagnostics--logs)

## 1. User & Group Administration

| Command | Description / Function |
| :--- | :--- |
| `sudo groupadd <group>` | Creates a new local user group. |
| `sudo useradd -m -s /bin/bash <user>` | Creates a user non-interactively with a `/home` directory (`-m`) and default shell `/bin/bash` (`-s`). |
| `sudo passwd <user>` | Sets or updates the password for a user. |
| `sudo usermod -aG <group> <user>` | Appends (`-aG`) a user to a supplementary group without removing them from existing groups. |
| `sudo usermod -g <group> <user>` | Sets the user's **primary group** (the group must exist prior to assignment). |
| `sudo gpasswd -d <user> <group>` | Removes a user from a supplementary group. |
| `id <user>` | Displays UID, primary GID, and all supplementary groups associated with a user. |
| `sudo chage -l <user>` | Lists password expiration dates and aging details for a user. |
| `sudo chage -M 90 -m 1 -W 7 <user>` | Sets password aging rules: **Max days (90)**, **Min days (1)**, and **Warning days (7)** before expiration. |
| `sudo passwd -l <user>` | Locks a user's password to prevent login authentication. |
| `sudo userdel -r <user>` | Deletes a user account along with their home directory and files (`-r`). |

---

## 2. Network Configuration & Netplan

| Command / Location | Description / Function |
| :--- | :--- |
| `/etc/netplan/*.yaml` | File path location for Netplan network configuration files. |
| `ip -br addr` | Displays network interfaces, UP/DOWN status, and IP addresses in a brief single-line format. |
| `ip a` / `ip addr` | Displays full details for all interfaces (IPv4/IPv6, MAC addresses, subnets). |
| `ip link` | Displays interface names and physical layer states. |
| `ip route` | Shows the IPv4 routing table and default gateway path (`default`). |
| `sudo netplan generate` | Parses YAML files, validates syntax, and reports configuration errors. |
| `sudo netplan try` | Applies Netplan changes **temporarily** with an interactive countdown to prevent lockout. |
| `sudo netplan apply` | Applies Netplan changes **permanently** without verification prompt. |

---

## 3. NetworkManager (`nmcli`) Management

| Command | Description / Function |
| :--- | :--- |
| `nmcli device status` | Displays the status of network devices managed by NetworkManager. |
| `nmcli connection show` | Lists active and saved network connection profiles. |
| `sudo nmcli con mod "<profile>" ipv4.method manual ipv4.addresses "<IP/prefix>"` | Configures static IPv4 address settings for a specific profile. |
| `nmcli -f ipv4 con show "<profile>"` | Shows filtered IPv4 parameters for a connection profile. |
| `sudo nmcli con up "<profile>"` | Activates and applies a NetworkManager connection profile. |
| `nmcli -f GENERAL,IP4 con show "<profile>"` | Displays combined general and IPv4 status for a profile. |

---

## 4. Name Resolution, DNS & Hosts File

| Command / File Path | Description / Function |
| :--- | :--- |
| `/etc/hosts` | Local mapping file between IP addresses and domain names in Ubuntu Linux. |
| `C:\Windows\System32\drivers\etc\hosts` | Local hostname resolution file location in Windows. |
| `ping <domain>` | Tests connectivity and validates system-level name resolution (checks `/etc/hosts` first). |
| `getent ahostsv4 <domain>` | Queries NSS system resolution to check if `/etc/hosts` mapping is being applied. |
| `resolvectl status` | Displays active DNS servers and domain settings per network link (`systemd-resolved`). |
| `resolvectl query <domain>` | Resolves a domain name directly through `systemd-resolved`. |
| `resolvectl statistics` | Displays DNS lookup statistics for `systemd-resolved`. |
| `sudo resolvectl flush-caches` | Clears the local DNS cache maintained by `systemd-resolved`. |
| `dig <domain> A` | Performs direct DNS server queries for A records, bypassing local system files like `/etc/hosts`. |
| `nslookup <domain>` | Direct DNS lookup tool to query configured DNS servers. |
| `grep "^hosts:" /etc/nsswitch.conf` | Inspects the order of precedence for name resolution sources in Linux. |

---

## 5. Service Diagnostics & Logs

| Command | Description / Function |
| :--- | :--- |
| `systemctl status NetworkManager` | Checks if the NetworkManager daemon service is running. |
| `ps -ef \| grep -E "resolved"` | Checks if `systemd-resolved` processes are active in memory. |
| `sudo journalctl -u systemd-resolved -n 20 --no-pager` | Views the 20 most recent log entries for the `systemd-resolved` service. |
| `sudo systemctl restart systemd-resolved` | Restarts the DNS resolution daemon. |
| `hostnamectl status` | Displays the system's static hostname and system details. |

