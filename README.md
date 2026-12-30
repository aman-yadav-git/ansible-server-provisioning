
# RHEL Server Provisioning and Configuration Automation with Ansible

Automating RHEL 10 server provisioning and configuration using Ansible.

This project uses Ansible playbooks and roles to configure Linux servers, manage users, install packages, apply basic security settings, and deploy an Nginx web server.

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
| ansible.com | 192.168.100.200 | Ansible Controller |
| node1.com | 192.168.100.201 | Web Server |
| node2.com | 192.168.100.202 | Managed Node |

**Architecture:**

- Ansible Controller manages the remote nodes.
- SSH key-based authentication is used for connectivity.
- Ansible executes tasks remotely.
- Privilege escalation is handled through sudo.

## Project Structure

```text
ansible-server-provisioning/
│
├── ansible.cfg
├── site.yml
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

### 1. Common Server Configuration

Location: `roles/common/tasks/main.yml`

- Install common administration packages.
- Configure and enable the Chrony service.
- Maintain consistent package configuration across managed nodes.

### 2. User Management

Location: `roles/users/tasks/main.yml`

- Create a deployment user.
- Configure the user's login shell.
- Create the user's home directory.
- Add the user to the wheel group.

### 3. Security Configuration

Location: `roles/security/tasks/main.yml`

- Install and enable firewalld.
- Configure firewall rules.
- Allow SSH traffic.
- Configure SELinux in enforcing mode.

### 4. Nginx Web Server Deployment

Location: `roles/webserver/tasks/main.yml`

- Install Nginx on the web server.
- Start and enable the Nginx service.
- Configure the firewall to allow HTTP traffic.

### 5. Handlers

Location: `roles/webserver/handlers/main.yml`

- Restart Nginx when notified by a task.

## Configuration Files

| File | Purpose |
|---|---|
| `ansible.cfg` | Ansible configuration |
| `inventory/hosts.ini` | Managed host inventory |
| `site.yml` | Main playbook |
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
- Working DNF repositories on the managed nodes.

## Running the Project

Clone the repository:

```bash
git clone https://github.com/aman-yadav-git/ansible-server-provisioning.git

cd ansible-server-provisioning
```

Check connectivity:

```bash
ansible all -m ping
```

Validate playbook syntax:

```bash
ansible-playbook site.yml --syntax-check
```

Run the playbook:

```bash
ansible-playbook site.yml
```

## Verification

Check the managed nodes:

```bash
ansible all -a "hostname"
```

Check SELinux:

```bash
ansible all -b -a "getenforce"
```

Check firewalld:

```bash
ansible all -b -a "systemctl is-active firewalld"
```

Check Nginx on the web server:

```bash
ansible webservers -b -a "systemctl status nginx"
```

Test the web server:

```bash
curl http://192.168.100.201
```

## Key Concepts Practiced

- Ansible inventory management
- YAML playbooks
- Ansible roles and handlers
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

I worked with inventories, roles, playbooks, handlers, SSH connectivity, Linux security configuration, and service management across multiple virtual machines.

## Author

**Aman Yadav**

- GitHub: https://github.com/aman-yadav-git
- Project: https://github.com/aman-yadav-git/ansible-server-provisioning

---

**Note:** This is a hands-on lab project built using RHEL 10 virtual machines and Ansible.

