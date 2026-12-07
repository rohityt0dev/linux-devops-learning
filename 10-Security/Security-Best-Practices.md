# Linux Security Best Practices

## 📌 Overview

Linux security is a combination of different security practices that help protect a Linux system from unauthorized access, attacks, and data loss.

Important security areas:

- Authentication
- File Permissions
- Firewall
- System Updates
- Access Control
- Logging and Monitoring
- Backup and Recovery

## 1. Keep the System Updated

Regular updates help fix security vulnerabilities and software bugs.

### Debian / Ubuntu

```bash
sudo apt update
sudo apt upgrade
```

### RHEL-based Systems

```bash
sudo dnf upgrade
```

Install security updates regularly.

## 2. Use Strong Authentication

Use strong passwords where password authentication is required.

Prefer SSH key-based authentication for remote administrative access.

Check user accounts:

```bash
cat /etc/passwd
```

Check your current identity:

```bash
id
```

## 3. Protect SSH

SSH provides secure remote access to Linux systems.

Recommended practices:

- Prefer SSH key authentication.
- Disable direct root login where appropriate.
- Consider disabling password authentication after verifying key-based access.
- Restrict SSH access to trusted users or networks.

Validate SSH configuration:

```bash
sudo sshd -t
```

## 4. Follow the Principle of Least Privilege

Users should receive only the permissions they need to perform their tasks.

Avoid unnecessary use of:

```bash
sudo
```

Avoid unrestricted permissions:

```bash
chmod 777 file.txt
```

Use appropriate file permissions instead.

## 5. Protect Sensitive Files

Use restrictive permissions for sensitive files.

Examples:

```bash
chmod 600 private-file
chmod 700 private-directory
```

Check permissions:

```bash
ls -l
```

## 6. Remove Unnecessary Services

Running unnecessary services increases the system's attack surface.

List installed service unit files:

```bash
systemctl list-unit-files --type=service
```

List running services:

```bash
systemctl --type=service --state=running
```

Stop an unnecessary service:

```bash
sudo systemctl stop SERVICE
```

Disable it at boot when appropriate:

```bash
sudo systemctl disable SERVICE
```

Understand a service before disabling it.

## 7. Minimize Open Ports

Check listening ports:

```bash
sudo ss -tulpn
```

Review:

- Is this port required?
- Is this service necessary?
- Who should access it?

## 8. Configure a Firewall

Use the firewall appropriate for your Linux distribution.

Ubuntu:

```bash
sudo ufw status
```

RHEL-based systems:

```bash
sudo firewall-cmd --list-all
```

Allow only required services and ports.

## 9. Use SELinux When Available

SELinux provides additional access control through security policies.

Check SELinux mode:

```bash
getenforce
```

Avoid disabling security controls without understanding why they are blocking an operation.

## 10. Monitor System Logs

System logs help identify errors, warnings, and suspicious activity.

View system logs:

```bash
journalctl
```

Follow logs in real time:

```bash
journalctl -f
```

View SSH service logs:

```bash
sudo journalctl -u ssh
```

On some distributions, the service is named `sshd`:

```bash
sudo journalctl -u sshd
```

## 11. Check Login History

View successful login history:

```bash
last
```

View failed login attempts on systems that support `lastb`:

```bash
sudo lastb
```

## 12. Review User Accounts and Groups

List user accounts:

```bash
cat /etc/passwd
```

List groups:

```bash
cat /etc/group
```

Check current user and group information:

```bash
id
```

## 13. Review Sudo Access

Check your current sudo permissions:

```bash
sudo -l
```

Edit sudo configuration safely:

```bash
sudo visudo
```

Use `visudo` to validate sudoers syntax before saving changes.

## 14. Protect Secrets

Never store passwords, private keys, or sensitive credentials in:

- Public GitHub repositories
- Shell scripts
- World-readable files
- Unprotected directories

Check SSH directory permissions:

```bash
ls -la ~/.ssh/
```

Protect private SSH keys:

```bash
chmod 600 ~/.ssh/id_ed25519
```

## 15. Backup Important Data

Security also includes data recovery.

Important files should be backed up regularly.

Best practices:

- Keep regular backups.
- Store backups securely.
- Protect backup access.
- Test restoration regularly.

A backup that cannot be restored is not a reliable backup.

## 16. Check Suspicious Processes

List running processes:

```bash
ps aux
```

Interactive process monitoring:

```bash
top
```

Investigate unusual processes by checking:

- User
- Command
- Parent process
- Network connections

## 17. Check File Ownership

Find files owned by a specific user:

```bash
find /path -user username
```

Find files that are writable by others:

```bash
find /path -type f -perm -002
```

Use carefully on large filesystems.

## 18. Linux Security Checklist

Before considering a Linux system reasonably hardened:

- [ ] System updated
- [ ] Unnecessary services removed or disabled
- [ ] Firewall configured
- [ ] Unnecessary ports closed
- [ ] SSH secured
- [ ] Root access restricted where appropriate
- [ ] Strong authentication configured
- [ ] File permissions reviewed
- [ ] Sensitive files protected
- [ ] SELinux reviewed
- [ ] Logs monitored
- [ ] Backups tested
- [ ] User accounts reviewed
- [ ] Sudo access reviewed

## 🧪 Practical Security Audit

Perform a basic security review using these commands.

### System Information

```bash
hostname
uname -a
```

### Check Users

```bash
cat /etc/passwd
```

### Check Current User

```bash
id
```

### Check Listening Ports

```bash
sudo ss -tulpn
```

### Check Running Services

```bash
systemctl --type=service --state=running
```

### Check Firewall

Ubuntu:

```bash
sudo ufw status
```

RHEL-based:

```bash
sudo firewall-cmd --list-all
```

### Check SELinux

```bash
getenforce
```

### Check SSH Configuration

```bash
sudo sshd -t
```

### Check Warning Logs

```bash
journalctl -p warning -b
```

## 🎤 Interview Questions

1. What is Linux security?
2. What is the principle of least privilege?
3. Why should chmod 777 be avoided?
4. How do you secure SSH?
5. How do you check listening ports?
6. What is a firewall?
7. What is SELinux?
8. Difference between DAC and MAC?
9. How do you check running services?
10. How do you check system logs?
11. How do you check user accounts?
12. How do you review sudo access?
13. Why are backups part of security?
14. How would you investigate a suspicious process?
15. How would you perform a basic Linux security audit?

## 📋 Final Section Checklist

- [ ] SSH Security
- [ ] File Permissions
- [ ] Firewall
- [ ] SELinux
- [ ] Security Best Practices
- [ ] User Access
- [ ] Sudo Access
- [ ] Services
- [ ] Open Ports
- [ ] Logs
- [ ] Backups
- [ ] System Updates
- [ ] Least Privilege
- [ ] Basic Security Audit

## 🚀 Next Section

**SELinux**

Learn about Mandatory Access Control, SELinux contexts, modes, and troubleshooting.
