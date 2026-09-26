# SSH & OS Hardening with Ansible 🔐

![Ansible](https://img.shields.io/badge/Ansible-Automation-EE0000?logo=ansible\&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Hardening-FCC624?logo=linux\&logoColor=black)
![Security](https://img.shields.io/badge/Security-Hardening-2ea44f)
![License](https://img.shields.io/badge/License-GPL--2.0-blue)

Opinionated Ansible playbooks for **Linux operating system and SSH hardening**, built on top of the [DevSec Hardening Collection](https://github.com/dev-sec/ansible-collection-hardening).

The goal of this project is to provide a practical, repeatable, and customizable baseline for securing Linux servers without having to manually apply the same security configuration to every machine.

> **This project is intended as a practical hardening baseline, not a guarantee of complete system security.**
>
> Always test the configuration against your own environment before applying it to production systems.

---

## ✨ What is this?

Hardening a Linux server usually involves many small configuration changes:

* SSH configuration
* Authentication policies
* Kernel parameters
* Network settings
* System permissions
* Unnecessary services
* Audit configuration
* Security-related filesystem settings
* Password and account policies

Doing these manually across multiple servers quickly becomes inconsistent and difficult to maintain.

This repository turns those configurations into **Infrastructure as Code** using Ansible.

Instead of manually hardening every server:

```text
Server 1 → manual configuration
Server 2 → slightly different configuration
Server 3 → forgot a few settings
Server 4 → configuration drift
```

you can define your desired security baseline once and apply it consistently:

```text
                 ┌─────────────────────┐
                 │      Ansible        │
                 │  Hardening Playbook  │
                 └──────────┬──────────┘
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
         Linux Host     Linux Host     Linux Host
             │              │              │
             └──────────────┼──────────────┘
                            ▼
                  Consistent Security
                     Configuration
```

---

## 🧩 Based on DevSec Hardening

This project uses the [DevSec Hardening Collection](https://github.com/dev-sec/ansible-collection-hardening) as its foundation.

The upstream project provides mature Ansible roles for security hardening, including:

* SSH hardening
* OS hardening
* Security-related system configuration
* Platform-specific hardening

This repository adds a layer of **custom configuration, inventory structure, playbooks, and opinionated defaults** on top of those roles.

In other words:

```text
DevSec Hardening Collection
            │
            ▼
    Custom configuration
            │
            ▼
    Ansible Playbooks
            │
            ▼
       Your Servers
```

---

## 📁 Repository Structure

```text
.
├── inventory/
│   └── ...
│
├── playbooks/
│   └── ...
│
├── roles/
│   └── ...
│
├── requirements.txt
├── ansible.cfg
├── LICENSE
└── README.md
```

### `inventory/`

Contains Ansible inventories and host/group definitions.

This allows hardening to be applied to different groups of servers without changing the playbooks themselves.

Example:

```text
inventory/
├── production/
│   └── hosts.yml
└── development/
    └── hosts.yml
```

### `playbooks/`

Contains the entry-point playbooks used to apply the hardening configuration.

For example:

```bash
ansible-playbook playbooks/ssh-hardening.yml
```

### `roles/`

Contains project-specific Ansible roles and customizations.

The intention is to keep environment-specific logic separate from the upstream DevSec roles.

### `requirements.txt`

Defines the Ansible dependencies required by the project.

Install them with:

```bash
ansible-galaxy install -r requirements.txt
```

---

## 🚀 Getting Started

### 1. Install Ansible

Install Ansible on your control machine.

For example on Debian/Ubuntu:

```bash
sudo apt update
sudo apt install ansible
```

Verify:

```bash
ansible --version
```

---

### 2. Clone the repository

```bash
git clone https://github.com/alisharify7/ssh-and-os-hardening-ansible.git

cd ssh-and-os-hardening-ansible
```

---

### 3. Install Ansible dependencies

```bash
ansible-galaxy install -r requirements.txt
```

---

### 4. Configure your inventory

Add your target servers to the appropriate inventory.

A simple inventory might look like:

```yaml
all:
  hosts:
    server01:
      ansible_host: 192.168.1.10
    server02:
      ansible_host: 192.168.1.11

  children:
    linux:
      hosts:
        server01:
        server02:
```

Make sure your Ansible control machine can connect to the servers:

```bash
ansible all -m ping
```

Expected result:

```text
server01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## 🔐 SSH Hardening

SSH is one of the most important components of a Linux server's security boundary.

Depending on the configured variables, the hardening configuration can enforce policies such as:

* Disable or restrict root login
* Prefer public-key authentication
* Disable insecure authentication methods
* Limit authentication attempts
* Configure SSH session limits
* Configure SSH cryptographic algorithms
* Configure SSH listening addresses and ports
* Configure SSH keepalive behavior
* Restrict SSH forwarding/tunneling
* Harden SSH client configuration

The exact configuration should always be reviewed before applying it to production.

---

## 🛡️ OS Hardening

The OS hardening layer focuses on reducing the attack surface of the underlying Linux system.

Depending on the enabled configuration, this can include areas such as:

* Kernel security parameters
* System account policies
* Filesystem permissions
* System services
* Network security configuration
* Password policies
* Audit-related configuration
* Security-related sysctl settings

The DevSec Hardening project is continuously updated as operating systems and security recommendations evolve, so keeping the underlying collection updated is important.

---

## ▶️ Running the Playbooks

Before applying any changes, inspect the playbook:

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/hardening.yml \
  --check
```

For a specific server:

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/hardening.yml \
  --limit server01
```

For a specific group:

```bash
ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/hardening.yml \
  --limit linux
```

---

## ⚠️ Important: Avoid Locking Yourself Out

Hardening SSH can **lock you out of the server** if the configuration is incorrect.

Before applying SSH hardening:

### 1. Make sure key-based authentication works

Test a second SSH session:

```bash
ssh user@server
```

### 2. Keep your existing SSH session open

Do not close your current administrative session until you have confirmed that the new configuration works.

### 3. Test against one server first

Use:

```bash
--limit server01
```

instead of immediately running the playbook against your entire infrastructure.

### 4. Have console/out-of-band access available

For production servers, make sure you have another way to access the machine if SSH becomes unavailable.

This is particularly important when changing:

```text
PasswordAuthentication
PermitRootLogin
AllowUsers
AllowGroups
Port
ListenAddress
Authentication methods
SSH cryptographic algorithms
```

SSH hardening guides similarly recommend testing on a single host and keeping an existing SSH session available before disabling authentication methods.

---

## 🧪 Recommended Workflow

A safer workflow is:

```text
             ┌─────────────────┐
             │ Modify Settings │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │ ansible --check │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │ Test One Server │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │ Verify SSH      │
             │ + System Access │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │ Roll Out Fleet  │
             └─────────────────┘
```

---

## 🔧 Customization

One of the main reasons for maintaining this repository instead of directly using the upstream collection is to keep environment-specific security decisions in one place.

Typical configuration areas include:

```yaml
# SSH
ssh_server_enabled: true
ssh_permit_root_login: false

# Authentication
ssh_password_authentication: false

# Network
ssh_server_ports:
  - 22
```

The exact variables depend on the DevSec Hardening role version being used.

For the complete list of supported variables, refer to the upstream collection documentation.

---

## 🔄 Idempotency

The playbooks are designed to be **idempotent**.

Running the same playbook multiple times should not continuously modify the system when the desired configuration has already been applied.

```bash
ansible-playbook -i inventory/hosts.yml playbooks/hardening.yml
```

Run it again:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/hardening.yml
```

The second run should report significantly fewer changes when the system is already in the desired state.

---

## 🎯 Use Cases

This project is useful for:

* New Linux server provisioning
* Production server baselines
* DevOps environments
* Infrastructure automation
* Security-conscious homelabs
* Reproducible serve
