# Linux File Permissions

## 📌 Overview

Linux permissions control who can:

- Read
- Write
- Execute

These permissions determine what users can do with files and directories.

## 🔍 View Permissions

```bash
ls -l
```

Example:

```text
-rwxr-xr-- 1 user group 1024 Dec 7 10:00 script.sh
```

Permission groups:

| Position | Meaning |
|---|---|
| Owner | File owner permissions |
| Group | Group permissions |
| Others | Permissions for everyone else |

Example:

```text
rwx | r-x | r--
```

## 🔤 Permission Values

| Permission | Symbol | Numeric value |
|---|---|---:|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No permission | - | 0 |

### Numeric Permission Example

- `rwx` = 4 + 2 + 1 = 7
- `r-x` = 4 + 0 + 1 = 5
- `r--` = 4 + 0 + 0 = 4

Therefore:

```text
754
```

means:

| User | Permission | Value |
|---|---|---:|
| Owner | rwx | 7 |
| Group | r-x | 5 |
| Others | r-- | 4 |

## 🔧 chmod

`chmod` changes file and directory permissions.

### Symbolic Method

Add execute permission for owner:

```bash
chmod u+x script.sh
```

Add write permission for group:

```bash
chmod g+w file.txt
```

Remove read permission from others:

```bash
chmod o-r file.txt
```

### Numeric Method

```bash
chmod 755 script.sh
chmod 644 file.txt
chmod 600 private.txt
```

## 👤 chown

`chown` changes file ownership.

Change owner:

```bash
sudo chown user file.txt
```

Change owner and group:

```bash
sudo chown user:group file.txt
```

Recursive ownership change:

```bash
sudo chown -R user:group directory/
```

Use recursive ownership changes carefully.

## 👥 chgrp

`chgrp` changes the group ownership of a file.

```bash
sudo chgrp developers file.txt
```

## 📂 Directory Permissions

Directory permissions work differently from file permissions.

| Permission | Meaning |
|---|---|
| r | List directory contents |
| w | Create, delete, and rename directory entries |
| x | Access or traverse the directory |

Without execute permission, a user generally cannot access files inside a directory through that directory.

## 🔐 Common Permissions

| Permission | Meaning | Common use |
|---|---|---|
| 600 | Owner read/write | Private files |
| 644 | Owner read/write, others read | Normal files |
| 700 | Owner full access | Private directories |
| 755 | Owner full access, others read/execute | Shared directories and executable files |

Avoid unnecessary permissions such as:

```bash
chmod 777 file.txt
```

This gives everyone read, write, and execute permissions.

## 🧪 Practical Lab

### Step 1: Create a File

```bash
touch test.txt
```

### Step 2: Set Private Permissions

```bash
chmod 600 test.txt
```

### Step 3: Check Permissions

```bash
ls -l test.txt
```

Expected permissions:

```text
-rw-------
```

### Step 4: Change Permissions

```bash
chmod 644 test.txt
```

### Step 5: Verify

```bash
ls -l test.txt
```

Expected permissions:

```text
-rw-r--r--
```

## 🎤 Interview Questions

1. What are Linux file permissions?
2. What does 755 mean?
3. What does 644 mean?
4. Difference between chmod and chown?
5. What does execute permission mean on a directory?
6. Why should chmod 777 generally be avoided?
7. What are owner, group, and others?
8. What is the difference between symbolic and numeric permissions?

## ✅ Checklist

- [ ] Understand rwx permissions
- [ ] Understand numeric permissions
- [ ] Use chmod
- [ ] Use chown
- [ ] Use chgrp
- [ ] Understand directory permissions
- [ ] Practice changing file permissions
