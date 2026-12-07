# Linux Firewall

## 📌 Overview

A Linux Firewall is a security mechanism that controls incoming and outgoing network traffic based on predefined rules.

It helps protect Linux systems by allowing authorized connections and blocking unwanted traffic.

## 🔍 Common Linux Firewall Tools

| Tool | Description |
|---|---|
| UFW | Beginner-friendly firewall tool, commonly used on Ubuntu |
| firewalld | Dynamic firewall management tool, commonly used on RHEL-based distributions |
| nftables | Modern Linux packet filtering framework |
| iptables | Traditional Linux firewall management tool |

## 🔥 1. UFW (Uncomplicated Firewall)

UFW is a beginner-friendly firewall management tool commonly used on Ubuntu and Debian-based systems.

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

**Important:** Before enabling UFW on a remote server, allow SSH from your trusted IP address to avoid losing remote access.

```bash
sudo ufw allow 22/tcp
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

Delete a rule using its number:

```bash
sudo ufw delete 2
```

## 🔥 2. firewalld

`firewalld` is a firewall management service commonly used in Red Hat-based Linux distributions.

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

### Allow a Specific Port

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
```

### Reload Firewall

```bash
sudo firewall-cmd --reload
```

Permanent changes take effect in the active configuration after reloading.

### Remove a Service Rule

```bash
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

### Check Available Services

```bash
sudo firewall-cmd --get-services
```

## 🔥 3. Check Listening Ports

Use `ss` to check listening network ports:

```bash
sudo ss -tulpn
```

Options:

| Option | Meaning |
|---|---|
| -t | TCP sockets |
| -u | UDP sockets |
| -l | Listening sockets |
| -p | Show process information |
| -n | Show numeric addresses and ports |

## 🧪 Practical Lab: UFW

**Note:** Perform this lab on an Ubuntu system with UFW installed. Avoid enabling the firewall remotely unless SSH access has been allowed.

### Step 1: Check Status

```bash
sudo ufw status
```

### Step 2: Allow SSH

```bash
sudo ufw allow 22/tcp
```

### Step 3: Allow HTTP

```bash
sudo ufw allow 80/tcp
```

### Step 4: Enable Firewall

```bash
sudo ufw enable
```

### Step 5: Verify Rules

```bash
sudo ufw status verbose
```

### Step 6: Remove HTTP Rule

```bash
sudo ufw delete allow 80/tcp
```

### Step 7: Verify Again

```bash
sudo ufw status
```

## ⚠️ Important Points

- Allow only required ports.
- Avoid exposing unnecessary services.
- Review firewall rules regularly.
- Keep SSH access available when managing remote servers.
- Use the firewall tool appropriate for your Linux distribution.

## 🎤 Interview Questions

1. What is a Linux firewall?
2. What is UFW?
3. What is firewalld?
4. Difference between UFW and firewalld?
5. How do you check firewall status?
6. How do you allow port 80?
7. How do you remove a firewall rule?
8. What is the purpose of port 22?
9. How do you check listening ports?
10. What is the difference between nftables and iptables?

## ✅ Checklist

- [ ] Understand Linux firewall concepts
- [ ] Understand UFW
- [ ] Understand firewalld
- [ ] Check firewall status
- [ ] Allow and deny ports
- [ ] Add and remove firewall rules
- [ ] Check listening ports
- [ ] Perform practical firewall configuration
