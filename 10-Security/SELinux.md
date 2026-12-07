# Linux SELinux

## 📌 Overview

SELinux stands for **Security-Enhanced Linux**.

SELinux provides an additional security layer using Mandatory Access Control (MAC).

Traditional Linux permissions use:

- Owner
- Group
- Others

SELinux adds security policies on top of these permissions to control access to files, processes, and system resources.

## 🔍 Check SELinux Status

Check current SELinux mode:

```bash
getenforce
```

Check detailed status:

```bash
sestatus
```

Possible modes:

- Enforcing
- Permissive
- Disabled

## 🔐 SELinux Modes

### 1. Enforcing

SELinux policies are enforced.

Unauthorized actions are blocked and logged.

### 2. Permissive

SELinux policies are not enforced, but policy violations are logged.

This mode is useful for troubleshooting.

### 3. Disabled

SELinux is disabled.

SELinux security policies are not active.

## 🔧 Change Mode Temporarily

Set permissive mode:

```bash
sudo setenforce 0
```

Set enforcing mode:

```bash
sudo setenforce 1
```

Check current mode:

```bash
getenforce
```

These changes are temporary and generally do not persist after reboot.

## 🔍 SELinux Context

SELinux uses security contexts to determine whether access is allowed.

View file contexts:

```bash
ls -Z
```

Example:

```text
system_u:object_r:httpd_sys_content_t:s0
```

Common context components:

| Component | Meaning |
|---|---|
| user | SELinux user |
| role | SELinux role |
| type | SELinux type |
| level | Security level |

The SELinux type is particularly important in many standard SELinux policies.

## 🔎 Search SELinux Denials

SELinux denials can help identify why an application cannot access a resource.

Search recent AVC denials:

```bash
sudo ausearch -m AVC -ts recent
```

Check audit service logs:

```bash
sudo journalctl -u auditd
```

Availability of audit tools and logs depends on the distribution and configuration.

## 🧪 Practical Lab

### Step 1: Check SELinux Mode

```bash
getenforce
```

### Step 2: Check Detailed Status

```bash
sestatus
```

### Step 3: View File Contexts

```bash
ls -Z
```

### Step 4: Check Recent AVC Denials

```bash
sudo ausearch -m AVC -ts recent
```

### Step 5: Return to Enforcing Mode

If SELinux is currently in permissive mode and you are authorized to change it:

```bash
sudo setenforce 1
```

Verify:

```bash
getenforce
```

## ⚠️ Important Points

Do not disable SELinux simply because an application is having problems.

Investigate the issue step by step:

```text
Application
     |
     v
Linux Permissions
     |
     v
SELinux Context
     |
     v
SELinux Policy
     |
     v
Audit Logs
```

SELinux should remain enabled and enforcing where supported and appropriate.

## 🎤 Interview Questions

1. What is SELinux?
2. What does MAC mean?
3. What are the three SELinux modes?
4. Difference between enforcing and permissive?
5. How do you check SELinux status?
6. What does getenforce do?
7. What does sestatus do?
8. What does ls -Z show?
9. What is an AVC denial?
10. Why should SELinux not be disabled immediately?

## ✅ Checklist

- [ ] Understand SELinux
- [ ] Understand Mandatory Access Control
- [ ] Know three SELinux modes
- [ ] Use getenforce
- [ ] Use sestatus
- [ ] Understand SELinux contexts
- [ ] Check AVC denials
- [ ] Understand basic SELinux troubleshooting

## 🚀 Next Topic

**SSH Security**
