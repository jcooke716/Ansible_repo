# ansible_repo

Welcome to my Ansible Repository!

## Project overview

An Ansible lab for managing packages and a basic web page across a small Linux inventory. It groups hosts by responsibility and uses distribution facts to select tasks for Debian/Ubuntu and Red Hat systems.

## Operational problem

Repeated package installation, updates, and service setup become harder to keep consistent as hosts take on different jobs. These playbooks express those tasks as versioned configuration that can be targeted by inventory group.

## Inventory and playbooks

| Path | Purpose |
| --- | --- |
| [inventory](inventory) | Defines `web_servers`, `db_servers`, `file_servers`, and `workstations`. |
| [ansible.cfg](ansible.cfg) | Sets the inventory, SSH key, Python interpreter, and sudo privilege escalation defaults. |
| [site.yml](site.yml) | Includes update tasks, a workstation Terraform installation, Apache/PHP setup, a default web page, database packages, and Samba packages. |
| [install_apache.yml](install_apache.yml) | Installs Apache-related packages using OS-specific conditions. |
| [remove_apache.yml](remove_apache.yml) | Removes `httpd` and `php-fpm` through DNF. |
| [files/default_site.html](files/default_site.html) | Sample web page used by the copy task. |

Host groups are the targeting mechanism in this repository; these are playbooks rather than a collection of formal Ansible roles.

## Prepare and inspect

Adapt the inventory to resolvable lab hostnames. The current defaults expect `~/.ssh/ansible`, passwordless or otherwise configured sudo access, and `/usr/bin/python3.12` on managed hosts.

From the repository root:

```bash
ansible-inventory --graph
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-hosts
```

After checking connectivity and privileges, preview the focused installation playbook against an appropriate lab group:

```bash
ansible-playbook install_apache.yml --limit web_servers --check --diff
```

Check mode is a preview, not proof that every task will succeed when applied.

## Current implementation notes

- Review the Debian update parameters and task ordering in `site.yml` before applying the complete playbook.
- The web-page copy task precedes the Red Hat Apache installation task, so a new host may need its document root created first.
- The restart task assumes the service is named `httpd`; its condition must also match the host's operating system.
- The workstation download selects a specific Linux AMD64 Terraform archive.
- Database and file-server tasks install packages; database initialization and Samba shares are not configured here.
- The removal playbook uses DNF without an OS condition and should be limited to appropriate hosts.

## Portfolio focus

Linux configuration management, inventory targeting, fact-based conditionals, package and service modules, file deployment, and change-based task execution.
