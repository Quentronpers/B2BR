*This project has been created as part of the 42 curriculum by qdecross.*

# Born2BeRoot

## Description

**Born2BeRoot** is an introductory project to virtualization and system administration. The goal is to create a virtual machine (VM) by following strict instructions to simulate a secure and stable server environment.

This project covers the foundations of Linux administration, specifically:
* Disk partitioning using **LVM** (Logical Volume Manager).
* Implementing strict password policies and **Sudo** configuration.
* Configuring essential services (SSH) and firewalls (UFW).
* Automating tasks via **Bash** scripts and **Cron**.

The resulting environment is a minimalist server with no graphical interface (CLI only), ready for auditing.

---

## Project Description & Technical Choices

This section details the operating system choice and architectural decisions made to meet the project requirements.

### 1. Operating System Choice: Debian

I selected **Debian (Stable)** for this project.

* **Why?** Debian is renowned for its extreme stability and security, making it a preferred choice for servers. Unlike "Rolling Release" distributions, Debian Stable ensures that updates do not break existing configurations. Additionally, its package manager (`apt`) is one of the most widely documented and used tools in the Linux world.

### 2. Technical Comparisons

Before configuring the server, several technologies were compared:

#### Debian vs Rocky Linux
| Feature | Debian | Rocky Linux |
| :--- | :--- | :--- |
| **Family** | Debian / Ubuntu | Red Hat Enterprise Linux (RHEL) |
| **Package Manager** | `apt` / `.deb` | `dnf` or `yum` / `.rpm` |
| **Philosophy** | Community-driven, free, stability first. | Enterprise-oriented, binary clone of RHEL. |
| **Default Security** | AppArmor (usually). | SELinux. |

#### AppArmor vs SELinux
| Feature | AppArmor | SELinux |
| :--- | :--- | :--- |
| **Approach** | Path-based. | Label-based (inodes). |
| **Configuration** | Simpler, human-readable profiles. | Highly granular, but complex configuration. |
| **B2BR Choice** | **AppArmor** (Standard on Debian). | |

#### UFW vs Firewalld
| Feature | UFW (Uncomplicated Firewall) | Firewalld |
| :--- | :--- | :--- |
| **Base** | Simplified interface for `iptables`/`nftables`. | Dynamic firewall manager. |
| **Usage** | Simple command line, static rules. | Based on "zones" and services. |
| **B2BR Choice** | **UFW** (Chosen for simplicity and robustness). | |

#### VirtualBox vs UTM
| Feature | VirtualBox | UTM |
| :--- | :--- | :--- |
| **Architecture** | Optimized for x86/x64. | Interface for QEMU (Supports ARM/Apple Silicon). |
| **Performance** | Industry standard on PC. | Essential for Mac M1/M2/M3 chips. |

### 3. Setup & Design Choices

The installation adheres to the following directives:

* **Encrypted LVM Partitioning:** The disk is encrypted (LUKS) to ensure data security. The partitioning distinctly separates `/`, `/home`, `/var`, `/var/log`, `/srv`, `/tmp`, and `swap` to prevent system crashes caused by full logs.
* **SSH Security:** The SSH service runs on port **4242**. Root login via SSH is disabled.
* **Sudo Policy:** Strict configuration limits login attempts, mandates logs in `/var/log/sudo/`, and enforces TTY usage.
* **Password Policy:** Validated by the `libpam-pwquality` PAM module (minimum length, uppercase, lowercase, digits, no repetition, 30-day expiration).

---

## Instructions

How to launch and verify the virtual machine.

### Prerequisites
* **VirtualBox** (or UTM on Apple Silicon).
* The disk file (`.vdi` or exported format) corresponding to the submitted `shasum`.

### Installation & Launch
1.  Open your virtualization software.
2.  Create a new VM (Type: Linux, Version: Debian 64-bit).
3.  Do not create a new hard disk; **use the existing disk file**.
4.  Start the VM.

### Connection
Upon booting, the VM will request the disk decryption passphrase.
Once the system is running:

* **Login:** `[user]`
* **SSH Connection (from host):**
    ```bash
    ssh [user]@127.0.0.1 -p 4242
    ```
    *(Note: Ensure that port forwarding Host 4242 -> Guest 4242 is configured in the VM settings).*

---

## Resources & AI Usage

### Documentation
* [Debian Administrator's Handbook](https://debian-handbook.info/)
* [UFW Documentation](https://help.ubuntu.com/community/UFW)
* [Man pages](https://man7.org/linux/man-pages/) (sudo, sshd_config, lvm)

### AI Usage
In compliance with project guidelines, Artificial Intelligence was used as a learning assistant for the following tasks:

1.  **Theoretical Comprehension:** Clarifying the differences between Rocky Linux and Debian, as well as explaining the internal mechanics of LVM and the distinctions between AppArmor and SELinux.
2.  **Script Debugging:** Assisting in optimizing `awk` and `grep` commands within the `monitoring.sh` script to accurately extract system information (CPU load, disk usage).
3.  **Drafting:** Helping to structure and format this README file to ensure clarity and adherence to professional Markdown standards.

*The AI served strictly as a learning tool; all configuration and code were manually verified and understood.*