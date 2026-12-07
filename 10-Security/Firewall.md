# 🧱 Linux Firewall

## 📌 Overview

A **Linux Firewall** is a security mechanism that controls incoming and outgoing network traffic based on predefined rules.

It helps protect Linux systems by allowing authorized network connections and blocking unwanted traffic.

### Common Linux Firewall Tools

| Tool | Description |
|---|---|
| UFW | Uncomplicated Firewall, commonly used in Ubuntu |
| firewalld | Dynamic firewall management tool, commonly used in RHEL, CentOS, and Fedora |
| nftables | Modern Linux packet filtering framework |
| iptables | Traditional Linux firewall management tool |

---

## 🔥 1. UFW (Uncomplicated Firewall)

UFW is a beginner-friendly firewall management tool commonly available on Ubuntu and Debian-based systems.

### Check Firewall Status

```bash
sudo ufw status
```

Detailed status:

```bash
sudo ufw status verbose
```

### Enable Firewall

```bash
sudo ufw enable
```

### Disable Firewall

```bash
sudo ufw disable
```

### Allow Specific Ports

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

### Deny a Port

Block Telnet:

```bash
sudo ufw deny 23/tcp
```

### Delete a Firewall Rule

```bash
sudo ufw delete allow 80/tcp
```

### List Numbered Rules

```bash
sudo ufw status numbered
```

### Delete a Rule Using Its Number

```bash
sudo ufw delete 2
```

---

## 🔥 2. firewalld

`firewalld` is a firewall management service used in Red Hat-based Linux distributions.

It supports dynamic firewall rules and network zones.

### Check Firewall Status

```bash
sudo firewall-cmd --state
```

### Start Firewall Service

```bash
sudo systemctl start firewalld
```

### Enable Firewall at Boot

```bash
sudo systemctl enable firewalld
```

### Check Active Rules

```bash
sudo firewall-cmd --list-all
```

### Allow SSH Service

```bash
sudo firewall-cmd --permanent --add-service=ssh
```

### Allow HTTP Service

```bash
sudo firewall-cmd --permanent --add-service=http
```

### Allow HTTPS Service

```bash
sudo firewall-cmd --permanent --add-service=https
```

### Reload Firewall

```bash
sudo