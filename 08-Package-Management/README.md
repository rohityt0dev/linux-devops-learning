# 📦 Linux Package Management

Linux package management is the process of **installing, updating, upgrading, removing, and managing software packages** on a Linux system.

As a Linux or AWS Cloud Engineer, you will regularly install software such as:

- Nginx
- Apache
- Git
- Docker
- Python
- Java
- AWS CLI
- Monitoring agents
- Security tools
- Database clients
- Cloud utilities

Understanding package managers is therefore an essential Linux skill.

---

# 🎯 Learning Objectives

By completing this section, you will understand:

- What a Linux package is
- What a package manager does
- Package repositories
- Package dependencies
- Installing packages
- Removing packages
- Updating packages
- Searching for packages
- Finding installed packages
- Checking package information
- Managing package caches
- APT
- YUM
- DNF
- RPM
- Package management on AWS EC2

---

# 🧠 What Is a Linux Package?

A package is a collection of files required to install a software application.

A package can contain:

```text
Application files
Configuration files
Libraries
Documentation
Metadata
Dependencies
```

For example:

```text
nginx
├── nginx binary
├── configuration files
├── service files
├── documentation
└── dependencies
```

---

# 📦 What Is a Package Manager?

A package manager is software that manages packages on a Linux system.

It can:

```text
Install
Update
Upgrade
Remove
Search
Verify
Query
Resolve dependencies
```

---

# 🔗 Package Manager Architecture

A simplified package-management workflow:

```text
User
 │
 ▼
Package Manager
 │
 ▼
Repository
 │
 ▼
Package
 │
 ▼
Dependencies
 │
 ▼
Installation
```

For example:

```bash
sudo apt install nginx
```

The package manager:

1. Searches configured repositories
2. Finds the requested package
3. Resolves dependencies
4. Downloads packages
5. Installs files
6. Configures the software
7. Registers the service where appropriate

---

# 🏪 Package Repositories

A repository is a location containing packages and package metadata.

Examples:

```text
Ubuntu/Debian
→ APT repositories

RHEL/Fedora/Rocky/AlmaLinux
→ DNF/YUM repositories

RPM package format
→ Used by Red Hat-family distributions
```

---

# 📚 Package Management Files

Different package-management systems use different package formats and databases.

| Distribution Family | Package Format | Main Package Manager |
|---|---|---|
| Debian / Ubuntu | `.deb` | APT |
| RHEL / Rocky / AlmaLinux | `.rpm` | DNF |
| Fedora | `.rpm` | DNF |
| Amazon Linux | `.rpm` | DNF/YUM depending on version |
| RHEL older systems | `.rpm` | YUM |

Important:

> **RPM is a package format and low-level package management tool. APT, YUM, and DNF provide higher-level dependency-aware package management.**

---

# 🧩 Package Dependencies

Software often depends on other software libraries.

Example:

```text
Application
    │
    ├── Library A
    │
    ├── Library B
    │
    └── Library C
```

A package manager can resolve these dependencies automatically.

This is one of the major advantages of using:

```text
APT
DNF
YUM
```

instead of manually installing individual package files.

---

# 🐧 Linux Package Managers

This section covers:

```text
APT
YUM
DNF
RPM
```

---

# 1️⃣ APT

APT stands for:

> Advanced Package Tool

APT is commonly used on:

```text
Ubuntu
Debian
Linux Mint
```

Example:

```bash
sudo apt update
sudo apt install nginx
```

---

# 2️⃣ YUM

YUM stands for:

> Yellowdog Updater, Modified

YUM was traditionally used by:

```text
RHEL
CentOS
Amazon Linux
Fedora
```

Modern Red Hat-family distributions generally use DNF, while `yum` may remain available as a compatibility command.

Example:

```bash
sudo yum install nginx
```

---

# 3️⃣ DNF

DNF stands for:

> Dandified YUM

DNF is the modern package manager used by many RPM-based distributions.

Common examples:

```text
RHEL 8+
Fedora
Rocky Linux
AlmaLinux
Amazon Linux 2023
```

Example:

```bash
sudo dnf install nginx
```

---

# 4️⃣ RPM

RPM stands for:

> RPM Package Manager

RPM works directly with `.rpm` package files.

Examples:

```bash
rpm -qa
rpm -qi nginx
rpm -ql nginx
```
---

# 🆚 APT vs YUM vs DNF vs RPM

| Feature | APT | YUM | DNF | RPM |
|---|---|---|---|---|
| Package format | DEB | RPM | RPM | RPM |
| Distribution family | Debian | Red Hat | Red Hat | Red Hat |
| Dependency resolution | Yes | Yes | Yes | Limited compared with APT/DNF/YUM |
| Repository support | Yes | Yes | Yes | Can query/install local RPMs |
| Install package | `apt install` | `yum install` | `dnf install` | `rpm -i` |
| Remove package | `apt remove` | `yum remove` | `dnf remove` | `rpm -e` |
| Search packages | `apt search` | `yum search` | `dnf search` | Limited |
| Query installed packages | `dpkg -l` | `yum list installed` | `dnf list installed` | `rpm -qa` |

---
