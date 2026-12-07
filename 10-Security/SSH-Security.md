# Linux SSH Security

## 📌 Overview

SSH stands for **Secure Shell**.

SSH is a network protocol that provides secure remote access to Linux systems.

It uses encryption to protect communication between a client and a server.

Default SSH port:

```text
22
```

## 🔍 Check SSH Service

On Ubuntu and Debian:

```bash
sudo systemctl status ssh
```

On many RHEL-based distributions:

```bash
sudo systemctl status sshd
```

Start SSH service:

```bash
sudo systemctl start ssh
```

Enable SSH at boot:

```bash
sudo systemctl enable ssh
```

Use `sshd` instead of `ssh` where that is the service name.

## 🔍 SSH Configuration

The main SSH server configuration file is:

```text
/etc/ssh/sshd_config
```

View configuration:

```bash
sudo cat /etc/ssh/sshd_config
```

Edit configuration:

```bash
sudo vim /etc/ssh/sshd_config
```

Validate configuration:

```bash
sudo sshd -t
```

If there is no output, the configuration syntax is valid.

Restart SSH after making changes:

```bash
sudo systemctl restart ssh
```

On systems using the `sshd` service:

```bash
sudo systemctl restart sshd
```

## 🔐 SSH Key Authentication

SSH key authentication allows users to connect to remote systems without entering their account password each time.

It uses two keys:

| Key | Purpose |
|---|---|
| Private key | Kept secret on the client |
| Public key | Installed on the remote server |

### Step 1: Generate SSH Key

```bash
ssh-keygen -t ed25519
```

### Step 2: Check Generated Keys

```bash
ls -l ~/.ssh/
```

Common files:

```text
id_ed25519
id_ed25519.pub
```

- `id_ed25519` = Private key
- `id_ed25519.pub` = Public key

Never share your private key.

### Step 3: Copy Public Key

```bash
ssh-copy-id user@server
```

This command installs your public key on the remote server.

### Step 4: Connect to Remote Server

```bash
ssh user@server
```

## 🔒 Basic SSH Hardening

SSH hardening helps protect Linux servers from unauthorized remote access.

Edit:

```bash
sudo vim /etc/ssh/sshd_config
```

Important settings:

### Disable Root Login

```text
PermitRootLogin no
```

This prevents direct root login through SSH.

### Disable Password Authentication

```text
PasswordAuthentication no
```

This disables SSH password authentication.

Only disable password authentication after confirming that key-based login works.

### Restrict Allowed Users

Example:

```text
AllowUsers admin
```

This restricts SSH access to the specified account.

### Change Default SSH Port (Optional)

Example:

```text
Port 2222
```

Changing the SSH port is not a replacement for proper authentication and access controls.

Before changing it, allow the new port through your firewall and any network security rules.

## 🔍 Validate SSH Configuration

After modifying the configuration:

```bash
sudo sshd -t
```

If validation succeeds, reload or restart the SSH service.

```bash
sudo systemctl reload ssh
```

On systems using `sshd`:

```bash
sudo systemctl reload sshd
```

Keep an existing administrative session open and test a second connection before closing it.

## 🔍 Check SSH Connections

View established TCP connections:

```bash
sudo ss -tnp | grep ':22'
```

View login history:

```bash
last
```

View SSH logs on Ubuntu:

```bash
sudo journalctl -u ssh
```

On RHEL-based systems:

```bash
sudo journalctl -u sshd
```

## 🧪 Practical Lab

### Step 1: Check SSH Service

```bash
sudo systemctl status ssh
```

### Step 2: Generate SSH Key

```bash
ssh-keygen -t ed25519
```

### Step 3: Copy Public Key

```bash
ssh-copy-id user@server
```

### Step 4: Test SSH Login

```bash
ssh user@server
```

### Step 5: Validate SSH Configuration

```bash
sudo sshd -t
```

### Step 6: Check SSH Logs

```bash
sudo journalctl -u ssh
```

Use `sshd` instead of `ssh` on distributions with that service name.

## ⚠️ SSH Security Best Practices

- Prefer SSH key-based authentication.
- Protect private SSH keys.
- Disable direct root login where appropriate.
- Restrict access to trusted users.
- Use a firewall to restrict SSH access.
- Keep OpenSSH updated.
- Monitor authentication logs.
- Validate configuration before restarting SSH.
- Keep an alternative administrative session available during remote changes.

## 🎤 Interview Questions

1. What is SSH?
2. What port does SSH use by default?
3. What is SSH key authentication?
4. Where is SSH server configuration stored?
5. Difference between private and public keys?
6. Why should root SSH login generally be disabled?
7. How do you validate SSH configuration?
8. How do you troubleshoot SSH login problems?
9. What is ssh-keygen?
10. What is the purpose of ssh-copy-id?
11. How do you check SSH service status?
12. How do you check SSH logs?

## ✅ Checklist

- [ ] Understand SSH
- [ ] Understand SSH client and server
- [ ] Generate SSH keys
- [ ] Understand private and public keys
- [ ] Use key-based authentication
- [ ] Understand sshd_config
- [ ] Validate SSH configuration
- [ ] Check SSH logs
- [ ] Understand SSH hardening
