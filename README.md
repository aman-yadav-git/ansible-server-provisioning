
# RHEL Server Provisioning and Configuration Automation with Ansible

Automating RHEL 10 server provisioning and configuration using Ansible.

This project uses Ansible playbooks and roles to configure Linux servers, manage users, install packages, configure offline DNF repositories, apply security settings, and deploy an Nginx web server.

## Project Overview

The goal of this project is to automate common Linux system administration tasks across multiple RHEL servers using Ansible.

Instead of configuring each server manually, Ansible applies a consistent configuration remotely through SSH.

## Environment

| Component | Details |
|---|---|
| Operating System | Red Hat Enterprise Linux 10.0 |
| Automation Tool | Ansible Core 2.16.14 |
| Python | 3.12.9 |
| Virtualization | VMware |
| Configuration Format | YAML |
| Connection | SSH |
| Privilege Escalation | sudo |

## Lab Architecture

The lab contains three RHEL virtual machines.

| Hostname | IP Address | Role |
|---|---|---|
| ansible.com | 192.168.100.200 | Ansible Controller / Repository Host |
| node1.com | 192.168.100.201 | Web Server |
| node2.com | 192.168.100.202 | Managed Node |

**Architecture:**

- Ansible Controller manages the remote nodes.
- SSH key-based authentication is used for connectivity.
- Ansible executes tasks remotely.
- Privilege escalation is handled through sudo.
- The controller hosts the local RHEL BaseOS and AppStream repositories, served over HTTP to managed nodes.

## Project Structure

```text
ansible-server-provisioning/
│
├── ansible.cfg
├── site.yml
├── yum_repo.yml
│
├── inventory/
│   └── hosts.ini
│
└── roles/
    ├── common/
    │   └── tasks/
    │       └── main.yml
    │
    ├── users/
    │   └── tasks/
    │       └── main.yml
    │
    ├── security/
    │   └── tasks/
    │       └── main.yml
    │
    └── webserver/
        ├── tasks/
        │   └── main.yml
        │
        └── handlers/
            └── main.yml
```

## Automation Tasks

### 1. Offline DNF Repository Configuration

Location: `yum_repo.yml`

This playbook configures local RHEL repositories on managed nodes.

- Configures the `EX294_BASE` repository using RHEL BaseOS.
- Configures the `EX294_STREAM` repository using RHEL AppStream.
- Uses HTTP URLs served from the Ansible controller.
- Enables both repositories.
- Disables GPG checking for this lab environment.

Repository URLs:

```text
http://ansible.com/rhel/BaseOS
http://ansible.com/rhel/AppStream
```

### 2. Common Server Configuration

Location: `roles/common/tasks/main.yml`

- Installs common administration packages.
- Configures and enables the Chrony service.
- Maintains consistent package configuration across managed nodes.

### 3. User Management

Location: `roles/users/tasks/main.yml`

- Creates a deployment user.
- Configures the user's login shell.
- Creates the user's home directory.
- Adds the user to the wheel group.

### 4. Security Configuration

Location: `roles/security/tasks/main.yml`

- Installs and enables firewalld.
- Configures firewall rules.
- Allows SSH traffic.
- Configures SELinux in enforcing mode.

### 5. Nginx Web Server Deployment

Location: `roles/webserver/tasks/main.yml`

- Installs Nginx on the web server.
- Starts and enables the Nginx service.
- Configures the firewall to allow HTTP traffic.

### 6. Handlers

Location: `roles/webserver/handlers/main.yml`

- Restarts Nginx when notified by a task.

## Configuration Files

| File | Purpose |
|---|---|
| `ansible.cfg` | Ansible configuration |
| `inventory/hosts.ini` | Managed host inventory |
| `yum_repo.yml` | Configure BaseOS and AppStream repositories |
| `site.yml` | Main server provisioning playbook |
| `roles/common/` | Common server configuration |
| `roles/users/` | User management |
| `roles/security/` | Firewall and SELinux |
| `roles/webserver/` | Nginx deployment |

## Prerequisites

Before running the project, make sure you have:

- One Ansible controller and two managed RHEL 10 servers.
- Ansible installed on the controller.
- SSH connectivity between the controller and managed nodes.
- SSH key-based authentication configured.
- Sudo privileges for the Ansible user.
- RHEL BaseOS and AppStream repository content available on the controller.
- Repository content accessible from managed nodes over HTTP.

## Running the Project

### 1. Clone the Repository

```bash
git clone https://github.com/aman-yadav-git/ansible-server-provisioning.git

cd ansible-server-provisioning
```

### 2. Configure DNF Repositories

Run the repository playbook to configure BaseOS and AppStream repositories on managed nodes.

```bash
ansible-playbook yum_repo.yml
```

### 3. Check Ansible Connectivity

```bash
ansible all -m ping
```

### 4. Validate Playbook Syntax

```bash
ansible-playbook site.yml --syntax-check
```

### 5. Run Server Provisioning

```bash
ansible-playbook site.yml
```

## Verification

### Check Managed Nodes

```bash
ansible all -a "hostname"
```

### Check SELinux

```bash
ansible all -b -a "getenforce"
```

### Check firewalld

```bash
ansible all -b -a "systemctl is-active firewalld"
```

### Check Nginx on the Web Server

```bash
ansible webservers -b -a "systemctl status nginx"
```

### Test the Web Server

```bash
curl http://192.168.100.201
```

## Key Concepts Practiced

- Ansible inventory management
- YAML playbooks
- Ansible roles and handlers
- Offline DNF repository configuration
- SSH key-based authentication
- Privilege escalation with sudo
- Linux package management with DNF
- User and group management
- SELinux administration
- Firewall configuration with firewalld
- Nginx installation and service management
- Idempotent configuration management

## Learning Outcome

Through this project, I gained practical experience in automating RHEL server configuration using Ansible.

I worked with inventories, roles, playbooks, handlers, offline repository configuration, SSH connectivity, Linux security configuration, and service management across multiple virtual machines.

## Author

**Aman Yadav**

- GitHub: https://github.com/aman-yadav-git
- Project Repository: https://github.com/aman-yadav-git/ansible-server-provisioning

---

**Note:** This is a hands-on lab project built using RHEL 10 virtual machines and Ansible.

