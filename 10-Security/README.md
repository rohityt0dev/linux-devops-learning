# 🔐 10 - Linux Security

## 📌 Overview

Linux Security focuses on protecting Linux systems from unauthorized access, security vulnerabilities, and malicious activities.

This section covers essential Linux security concepts, commands, configurations, and practical exercises.

## 📚 Topics Covered

### 1. Linux File Permissions

Learn how Linux controls access to files and directories.

Topics:
- Read, Write, Execute (rwx)
- Owner, Group, Others
- Numeric permissions
- chmod command
- chown command
- chgrp command
- Directory permissions

Documentation: [file-permission.md](./file-permission.md)

### 2. Linux Firewall

Learn how to control incoming and outgoing network traffic.

Topics:
- Firewall fundamentals
- UFW
- firewalld
- Allow and deny ports
- Firewall rules
- Listening ports
- Firewall configuration

Documentation: [firewall.md](./firewall.md)

### 3. Linux Security Best Practices

Learn important practices for securing Linux systems.

Topics:
- System updates
- Strong authentication
- SSH protection
- Least privilege
- Sensitive file protection
- Service management
- Open port monitoring
- Log monitoring
- User and sudo access
- Backup and recovery
- Basic security audit

Documentation: [security-best-practices.md](./security-best-practices.md)

### 4. SELinux

Learn how Mandatory Access Control provides additional Linux security.

Topics:
- SELinux introduction
- Mandatory Access Control (MAC)
- Enforcing mode
- Permissive mode
- Disabled mode
- SELinux contexts
- getenforce
- sestatus
- AVC denials
- Basic troubleshooting

Documentation: [selinux.md](./selinux.md)

### 5. SSH Security

Learn how to secure remote access to Linux systems.

Topics:
- SSH fundamentals
- SSH service management
- SSH configuration
- Public and private keys
- SSH key authentication
- SSH hardening
- Root login restrictions
- Password authentication
- SSH logs
- Troubleshooting

Documentation: [ssh-security.md](./ssh-security.md)

---

## 🧪 Practical Labs

| Lab | Practical Task |
|---|---|
| Lab 1 | Change file permissions using chmod |
| Lab 2 | Change ownership using chown |
| Lab 3 | Configure UFW firewall |
| Lab 4 | Allow and deny network ports |
| Lab 5 | Perform a basic Linux security audit |
| Lab 6 | Check SELinux status and contexts |
| Lab 7 | Generate SSH keys |
| Lab 8 | Configure SSH key authentication |
| Lab 9 | Review SSH configuration |
| Lab 10 | Monitor system logs |

## 🛠️ Important Linux Security Commands

| Command | Purpose |
|---|---|
| `chmod` | Change file permissions |
| `chown` | Change ownership |
| `chgrp` | Change group ownership |
| `ls -l` | View file permissions |
| `ufw` | Manage UFW firewall |
| `firewall-cmd` | Manage firewalld |
| `ss -tulpn` | Check listening ports |
| `getenforce` | Check SELinux mode |
| `sestatus` | View SELinux status |
| `ls -Z` | View SELinux contexts |
| `ssh-keygen` | Generate SSH keys |
| `sshd -t` | Validate SSH configuration |
| `journalctl` | View system logs |
| `last` | View login history |
| `sudo -l` | Check sudo permissions |

## 🎤 Interview Preparation

After completing this section, you should be able to answer:

1. What are Linux file permissions?
2. Explain chmod 755 and chmod 644.
3. Difference between chmod and chown?
4. What is a Linux firewall?
5. Difference between UFW and firewalld?
6. How do you check listening ports?
7. What is SELinux?
8. Difference between DAC and MAC?
9. What are SELinux modes?
10. What is SSH?
11. Difference between public and private SSH keys?
12. How do you secure SSH access?
13. What is the principle of least privilege?
14. How do you investigate suspicious processes?
15. How do you perform a basic Linux security audit?

## ✅ Learning Checklist

- [ ] Linux File Permissions
- [ ] chmod
- [ ] chown
- [ ] chgrp
- [ ] Directory Permissions
- [ ] UFW Firewall
- [ ] firewalld
- [ ] Firewall Rules
- [ ] Linux Security Best Practices
- [ ] SELinux
- [ ] SELinux Contexts
- [ ] SSH Security
- [ ] SSH Key Authentication
- [ ] SSH Hardening
- [ ] System Logs
- [ ] User and Sudo Access
- [ ] Basic Security Audit

## 🎯 Learning Outcome

After completing this section, you should understand how to:

- Manage Linux file and directory permissions.
- Configure basic Linux firewall rules.
- Apply Linux security best practices.
- Understand SELinux security controls.
- Secure remote Linux access using SSH.
- Monitor system logs and investigate basic security issues.

---

**Previous Section:** [09 - Shell Scripting](../09-Shell-Scripting/README.md)

**Next Section:** Continue with advanced Linux administration and practical troubleshooting.
