<div align="center">

# ⚙️ Ansible — Complete Guide

### 🤖 Servers Ko Automate Karo — Bina Code Likhe!

<br>

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![AWS](https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-Agentless-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

> 💡 **Ansible = 100 servers pe ek saath kaam karo — sirf YAML likho, SSH se sab automate ho jaata hai. Koi agent install nahi!**

</div>

---

## 📌 Table of Contents

| # | Topic |
|---|-------|
| 01 | [🤔 Ansible Kya Hai?](#-ansible-kya-hai) |
| 02 | [🏗️ Ansible Architecture](#️-ansible-architecture) |
| 03 | [⚙️ Installation](#️-installation) |
| 04 | [📋 Inventory](#-inventory) |
| 05 | [🔧 Ad-Hoc Commands](#-ad-hoc-commands) |
| 06 | [📝 Playbooks](#-playbooks) |
| 07 | [🎭 Roles](#-roles) |
| 08 | [📦 Variables & Facts](#-variables--facts) |
| 09 | [🔄 Handlers](#-handlers) |
| 10 | [🔁 Loops & Conditions](#-loops--conditions) |
| 11 | [🔒 Ansible Vault](#-ansible-vault) |
| 12 | [🌐 Real World Examples](#-real-world-examples) |
| 13 | [❌ Common Errors & Fixes](#-common-errors--fixes) |
| 14 | [📋 Cheat Sheet](#-cheat-sheet) |

---

## 🤔 Ansible Kya Hai?

```
╔══════════════════════════════════════════════════════════════╗
║               ANSIBLE SIMPLE SAMAJHO                        ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   😫 BINA ANSIBLE (Manual):                                  ║
║   Server 1 pe SSH karo → nginx install karo                 ║
║   Server 2 pe SSH karo → nginx install karo                 ║
║   Server 3 pe SSH karo → nginx install karo                 ║
║   100 servers? 😭 Bahut time + Galti ho sakti hai!          ║
║                                                              ║
║   😎 ANSIBLE KE SAATH:                                       ║
║   Ek YAML file likho → ansible-playbook chalao              ║
║   100 servers pe ek saath! ⚡ 5 minute me done! ✅          ║
║                                                              ║
║   ══════════════════════════════════════════════════════    ║
║                                                              ║
║   🔑 AGENTLESS = Servers pe kuch install nahi karna         ║
║   Sirf SSH chahiye — bas!                                   ║
║   🐍 Python pe based hai                                    ║
║   📝 YAML me likho — easy to read                           ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

**Ansible Kyun Use Karte Hain?**

| 🎯 Feature | 💬 Detail |
|-----------|-----------|
| 🤖 **Agentless** | Servers pe kuch install nahi |
| 📝 **Simple YAML** | Code likhna nahi aata — phir bhi use karo |
| ⚡ **Fast** | 100 servers pe parallel kaam |
| 🔄 **Idempotent** | Baar baar chalao — same result |
| 🌍 **Multi-Platform** | Linux, Windows, Cloud sab |
| 🔒 **Secure** | SSH se kaam karta hai |

---

## 🏗️ Ansible Architecture

```
╔══════════════════════════════════════════════════════════════════╗
║                  ANSIBLE ARCHITECTURE                           ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║   👤 YOU (Control Node)                                          ║
║   ┌──────────────────────────────────────────────────────────┐  ║
║   │  📝 Playbook (YAML)    📋 Inventory    🔌 Modules        │  ║
║   │  ansible-playbook chalao                                 │  ║
║   └──────────────────────────┬───────────────────────────────┘  ║
║                              │  SSH (Port 22)                   ║
║              ┌───────────────┼───────────────┐                  ║
║              │               │               │                  ║
║         ┌────▼────┐     ┌────▼────┐     ┌────▼────┐            ║
║         │🖥️ Server│     │🖥️ Server│     │🖥️ Server│            ║
║         │   #1    │     │   #2    │     │   #3    │            ║
║         │ Ubuntu  │     │ CentOS  │     │ Amazon  │            ║
║         │         │     │         │     │ Linux   │            ║
║         │ ✅ Done │     │ ✅ Done │     │ ✅ Done │            ║
║         └─────────┘     └─────────┘     └─────────┘            ║
║                                                                  ║
║   ✅ NO AGENT on Managed Nodes — Sirf SSH!                      ║
║   ✅ Python sirf Control Node pe zaroori                        ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## ⚙️ Installation

### 🐧 Linux (Ubuntu — Control Node)

```bash
# ── METHOD 1: apt se install ─────────────────────────
sudo apt update
sudo apt install ansible -y

# ── METHOD 2: pip se (latest version) ────────────────
sudo apt install python3-pip -y
pip3 install ansible

# ── METHOD 3: PPA (Ubuntu) ───────────────────────────
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible -y

# ✅ Version check karo
ansible --version
# ansible [core 2.16.x]

# ✅ Test karo
ansible localhost -m ping
# localhost | SUCCESS => { "ping": "pong" }
```

### 📁 Project Structure

```
╔══════════════════════════════════════════════════════════════╗
║            ANSIBLE PROJECT STRUCTURE                        ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   my-ansible-project/                                        ║
║   ├── ansible.cfg          ← Ansible configuration          ║
║   ├── inventory/                                             ║
║   │   ├── hosts            ← Servers list                   ║
║   │   └── group_vars/      ← Group variables                ║
║   │       ├── all.yml                                        ║
║   │       └── webservers.yml                                 ║
║   ├── playbooks/                                             ║
║   │   ├── site.yml         ← Main playbook                  ║
║   │   ├── webserver.yml                                      ║
║   │   └── database.yml                                       ║
║   ├── roles/                                                 ║
║   │   ├── nginx/           ← Nginx role                     ║
║   │   ├── mysql/           ← MySQL role                     ║
║   │   └── common/          ← Common setup role              ║
║   └── vars/                                                  ║
║       └── secrets.yml      ← Vault encrypted secrets        ║
╚══════════════════════════════════════════════════════════════╝
```

```ini
# ── ansible.cfg ──────────────────────────────────────
[defaults]
inventory       = ./inventory/hosts
remote_user     = ubuntu
private_key_file= ~/.ssh/MyKey.pem
host_key_checking = False
retry_files_enabled = False

[privilege_escalation]
become          = True
become_method   = sudo
become_user     = root
```

---

## 📋 Inventory

```
╔══════════════════════════════════════════════════════════════╗
║              INVENTORY KYA HOTA HAI?                        ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   Inventory = Servers ki list                                ║
║   Kaun kaun se servers hain — yahan define karo             ║
║                                                              ║
║   GROUPS me servers organize karo:                          ║
║   [webservers]  → Web servers                               ║
║   [databases]   → Database servers                          ║
║   [all]         → Saare servers                             ║
╚══════════════════════════════════════════════════════════════╝
```

```ini
# ── inventory/hosts ──────────────────────────────────

# Single server
web1 ansible_host=13.235.10.25 ansible_user=ubuntu

# ── GROUPS ───────────────────────────────────────────

[webservers]
web1 ansible_host=13.235.10.25
web2 ansible_host=13.235.10.26
web3 ansible_host=13.235.10.27

[databases]
db1 ansible_host=10.0.2.10
db2 ansible_host=10.0.2.11

[loadbalancers]
lb1 ansible_host=13.235.10.100

# ── GROUP OF GROUPS ──────────────────────────────────
[production:children]
webservers
databases
loadbalancers

# ── GROUP VARIABLES ──────────────────────────────────
[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/MyKey.pem
http_port=80

[databases:vars]
ansible_user=ec2-user
db_port=3306
```

```yaml
# ── inventory/hosts.yml (YAML format) ────────────────

all:
  children:
    webservers:
      hosts:
        web1:
          ansible_host: 13.235.10.25
        web2:
          ansible_host: 13.235.10.26
      vars:
        ansible_user: ubuntu
        http_port: 80

    databases:
      hosts:
        db1:
          ansible_host: 10.0.2.10
      vars:
        ansible_user: ec2-user
```

```bash
# Inventory check karo
ansible-inventory --list
ansible-inventory --graph

# Ping all hosts
ansible all -m ping

# Specific group ping
ansible webservers -m ping
```

---

## 🔧 Ad-Hoc Commands

```
╔══════════════════════════════════════════════════════════════╗
║           AD-HOC COMMANDS — QUICK TASKS                     ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   Ad-Hoc = Playbook likhne ki zarurat nahi                  ║
║   Ek baar ka kaam → Direct command!                         ║
║                                                              ║
║   ansible <hosts> -m <module> -a "<arguments>"              ║
╚══════════════════════════════════════════════════════════════╝
```

```bash
# ════════════════════════════════════════════
# 🔍 TESTING & INFO
# ════════════════════════════════════════════

# Ping test
ansible all -m ping
ansible webservers -m ping

# Server info dekho
ansible all -m setup
ansible web1 -m setup -a "filter=ansible_os_family"

# Command chalao
ansible all -m command -a "uptime"
ansible all -m command -a "df -h"
ansible all -m shell -a "free -m | grep Mem"


# ════════════════════════════════════════════
# 📦 PACKAGE MANAGEMENT
# ════════════════════════════════════════════

# Package install karo
ansible webservers -m apt -a "name=nginx state=present" --become
ansible webservers -m apt -a "name=git state=latest" --become

# Package remove karo
ansible webservers -m apt -a "name=apache2 state=absent" --become

# System update karo
ansible all -m apt -a "upgrade=dist update_cache=yes" --become


# ════════════════════════════════════════════
# 📄 FILE OPERATIONS
# ════════════════════════════════════════════

# File copy karo
ansible all -m copy -a "src=./config.txt dest=/etc/config.txt" --become

# File delete karo
ansible all -m file -a "path=/tmp/old.txt state=absent"

# Directory banao
ansible all -m file -a "path=/var/myapp state=directory mode=0755" --become


# ════════════════════════════════════════════
# 🔄 SERVICES
# ════════════════════════════════════════════

# Service start/stop/restart
ansible webservers -m service -a "name=nginx state=started" --become
ansible webservers -m service -a "name=nginx state=stopped" --become
ansible webservers -m service -a "name=nginx state=restarted" --become

# Service enable karo (boot pe auto start)
ansible webservers -m service -a "name=nginx enabled=yes" --become
```

---

## 📝 Playbooks

```
╔══════════════════════════════════════════════════════════════╗
║              PLAYBOOK STRUCTURE SAMJHO                      ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   PLAYBOOK                                                   ║
║   └── PLAY (Kahan kya karna hai)                            ║
║       ├── hosts: webservers                                 ║
║       ├── become: true (sudo)                               ║
║       └── TASKS (Ek ek kaam)                                ║
║           ├── Task 1: nginx install karo                    ║
║           ├── Task 2: config copy karo                      ║
║           └── Task 3: service start karo                    ║
╚══════════════════════════════════════════════════════════════╝
```

### 🌐 Web Server Setup Playbook

```yaml
# ── playbooks/webserver.yml ──────────────────────────
---
- name: 🌐 Web Server Setup
  hosts: webservers
  become: true
  vars:
    http_port: 80
    app_dir: /var/www/html

  tasks:

    - name: System update karo
      apt:
        update_cache: yes
        upgrade: dist

    - name: Nginx install karo
      apt:
        name: nginx
        state: present

    - name: Nginx start aur enable karo
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Custom index.html copy karo
      copy:
        content: |
          <!DOCTYPE html>
          <html>
          <body style="background:#1a1a2e; color:white; text-align:center; padding:50px">
            <h1>🚀 Ansible se Deploy Hua!</h1>
            <p>Server: {{ inventory_hostname }}</p>
            <p>IP: {{ ansible_host }}</p>
          </body>
          </html>
        dest: "{{ app_dir }}/index.html"
        mode: '0644'

    - name: Firewall me port 80 open karo
      ufw:
        rule: allow
        port: "{{ http_port }}"
        proto: tcp

    - name: Website check karo
      uri:
        url: "http://{{ ansible_host }}"
        status_code: 200
      register: result

    - name: Result print karo
      debug:
        msg: "✅ Website live hai: {{ result.status }}"
```

```bash
# Playbook chalao
ansible-playbook playbooks/webserver.yml

# Dry run (actually kuch mat karo)
ansible-playbook playbooks/webserver.yml --check

# Verbose output
ansible-playbook playbooks/webserver.yml -v
ansible-playbook playbooks/webserver.yml -vvv

# Specific host pe chalao
ansible-playbook playbooks/webserver.yml --limit web1

# Specific tag wale tasks chalao
ansible-playbook playbooks/webserver.yml --tags "install"

# Syntax check karo
ansible-playbook playbooks/webserver.yml --syntax-check
```

---

## 🎭 Roles

```
╔══════════════════════════════════════════════════════════════╗
║                 ROLES KYA HAIN?                             ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   Role = Reusable Ansible Code (Module jaisa)               ║
║                                                              ║
║   roles/nginx/                                               ║
║   ├── tasks/                                                 ║
║   │   └── main.yml      ← Main tasks                        ║
║   ├── handlers/                                              ║
║   │   └── main.yml      ← Handlers                          ║
║   ├── templates/                                             ║
║   │   └── nginx.conf.j2 ← Jinja2 templates                  ║
║   ├── files/                                                 ║
║   │   └── index.html    ← Static files                      ║
║   ├── vars/                                                  ║
║   │   └── main.yml      ← Role variables                    ║
║   └── defaults/                                              ║
║       └── main.yml      ← Default values                    ║
╚══════════════════════════════════════════════════════════════╝
```

```bash
# Role create karo (folder structure auto banta hai)
ansible-galaxy init roles/nginx
ansible-galaxy init roles/mysql
ansible-galaxy init roles/common
```

```yaml
# ── roles/nginx/tasks/main.yml ───────────────────────
---
- name: Nginx install karo
  apt:
    name: nginx
    state: present
  tags: install

- name: Nginx config copy karo
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
  notify: Restart Nginx
  tags: config

- name: Nginx start karo
  service:
    name: nginx
    state: started
    enabled: yes
  tags: service
```

```yaml
# ── roles/nginx/handlers/main.yml ────────────────────
---
- name: Restart Nginx
  service:
    name: nginx
    state: restarted

- name: Reload Nginx
  service:
    name: nginx
    state: reloaded
```

```jinja2
{# ── roles/nginx/templates/nginx.conf.j2 ────────────#}
worker_processes {{ ansible_processor_vcpus }};

events {
    worker_connections 1024;
}

http {
    server {
        listen {{ nginx_port | default(80) }};
        server_name {{ ansible_hostname }};

        root /var/www/html;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

```yaml
# ── site.yml (Roles use karo) ────────────────────────
---
- name: 🌐 Web Servers Setup
  hosts: webservers
  become: true
  roles:
    - common
    - nginx

- name: 🗄️ Database Servers Setup
  hosts: databases
  become: true
  roles:
    - common
    - mysql
```

```bash
# Ansible Galaxy se community roles install karo
ansible-galaxy install geerlingguy.nginx
ansible-galaxy install geerlingguy.mysql

# requirements.yml se install karo
ansible-galaxy install -r requirements.yml
```

---

## 📦 Variables & Facts

```yaml
# ── Variables ke types ───────────────────────────────

# 1. Playbook me variables
vars:
  app_name: myapp
  http_port: 80
  db_name: production

# 2. vars_files se load karo
vars_files:
  - vars/common.yml
  - vars/secrets.yml

# 3. group_vars (group ke liye)
# inventory/group_vars/webservers.yml
nginx_version: "1.24"
app_port: 3000

# 4. host_vars (specific host ke liye)
# inventory/host_vars/web1.yml
server_name: web1.example.com

# 5. Extra vars (command line se)
# ansible-playbook site.yml -e "env=prod version=2.0"
```

```yaml
# ── Facts use karo (server ki info) ──────────────────
---
- name: Server Facts Example
  hosts: all
  tasks:

    - name: OS info print karo
      debug:
        msg: |
          OS     : {{ ansible_distribution }}
          Version: {{ ansible_distribution_version }}
          Kernel : {{ ansible_kernel }}
          CPU    : {{ ansible_processor_vcpus }} vCPUs
          RAM    : {{ ansible_memtotal_mb }} MB
          IP     : {{ ansible_default_ipv4.address }}

    - name: Ubuntu pe kaam karo
      apt:
        name: nginx
        state: present
      when: ansible_distribution == "Ubuntu"

    - name: CentOS pe kaam karo
      yum:
        name: nginx
        state: present
      when: ansible_distribution == "CentOS"
```

---

## 🔄 Handlers

```yaml
# ── Handlers = Sirf jab zarurat ho tab chalte hain ───
---
- name: Nginx Setup
  hosts: webservers
  become: true

  tasks:

    - name: Nginx config update karo
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify:                        # ← Handler trigger hoga
        - Validate Nginx Config
        - Restart Nginx

    - name: SSL cert copy karo
      copy:
        src: ssl.crt
        dest: /etc/ssl/
      notify: Reload Nginx            # ← Sirf reload

  handlers:

    - name: Validate Nginx Config
      command: nginx -t

    - name: Restart Nginx
      service:
        name: nginx
        state: restarted

    - name: Reload Nginx
      service:
        name: nginx
        state: reloaded
```

---

## 🔁 Loops & Conditions

```yaml
# ── LOOPS ────────────────────────────────────────────
---
- name: Loops Example
  hosts: all
  become: true

  tasks:

    # Multiple packages install karo
    - name: Packages install karo
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - nginx
        - git
        - curl
        - vim
        - htop

    # Multiple users banao
    - name: Users banao
      user:
        name: "{{ item.name }}"
        groups: "{{ item.group }}"
        state: present
      loop:
        - { name: rahul,  group: developers }
        - { name: priya,  group: devops }
        - { name: vikram, group: admins }

    # Multiple files banao
    - name: Directories banao
      file:
        path: "{{ item }}"
        state: directory
        mode: '0755'
      loop:
        - /var/www/html
        - /var/log/myapp
        - /etc/myapp


# ── CONDITIONS (when) ────────────────────────────────

    # OS ke hisaab se package manager use karo
    - name: Ubuntu pe nginx install
      apt:
        name: nginx
        state: present
      when:
        - ansible_distribution == "Ubuntu"
        - ansible_distribution_major_version | int >= 20

    - name: CentOS pe nginx install
      yum:
        name: nginx
        state: present
      when: ansible_os_family == "RedHat"

    # Variable ke hisaab se
    - name: Production pe extra config
      copy:
        src: prod.conf
        dest: /etc/myapp/
      when: environment == "production"
```

---

## 🔒 Ansible Vault

```
╔══════════════════════════════════════════════════════════════╗
║              ANSIBLE VAULT KYA HAI?                         ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   Vault = Passwords & Secrets ko encrypt karo!              ║
║                                                              ║
║   BINA VAULT:                                                ║
║   vars/secrets.yml me plain text password ❌ Risky!          ║
║                                                              ║
║   VAULT KE SAATH:                                            ║
║   Encrypted file → Git me safe rakho ✅                      ║
║   Sirf vault password se open hoga 🔒                       ║
╚══════════════════════════════════════════════════════════════╝
```

```bash
# 🔒 Vault file banao (encrypted)
ansible-vault create vars/secrets.yml

# File edit karo
ansible-vault edit vars/secrets.yml

# File encrypt karo (existing)
ansible-vault encrypt vars/secrets.yml

# File decrypt karo
ansible-vault decrypt vars/secrets.yml

# Encrypted file dekho
ansible-vault view vars/secrets.yml

# Playbook vault ke saath chalao
ansible-playbook site.yml --ask-vault-pass

# Vault password file se
ansible-playbook site.yml --vault-password-file ~/.vault_pass
```

```yaml
# ── vars/secrets.yml (encrypted content) ─────────────
# ansible-vault create karke yeh likho:
---
db_password: "SuperSecret@123"
api_key: "sk-xxxxxxxxxxxxxxxx"
aws_secret: "wJalrXUtnFEMI/K7MDENG"

# Playbook me use karo:
# vars_files:
#   - vars/secrets.yml
# ...
# - name: DB setup karo
#   mysql_db:
#     password: "{{ db_password }}"
```

---

## 🌐 Real World Examples

### 🖥️ Complete LAMP Stack Setup

```yaml
# ── playbooks/lamp.yml ───────────────────────────────
---
- name: 🔥 LAMP Stack Setup
  hosts: webservers
  become: true
  vars:
    mysql_root_password: "{{ vault_mysql_root_pass }}"
    php_version: "8.1"

  tasks:

    # ── APACHE ──────────────────────────────────────
    - name: Apache install karo
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Apache start karo
      service:
        name: apache2
        state: started
        enabled: yes

    # ── PHP ──────────────────────────────────────────
    - name: PHP aur extensions install karo
      apt:
        name:
          - php{{ php_version }}
          - php{{ php_version }}-mysql
          - php{{ php_version }}-curl
          - php{{ php_version }}-json
          - libapache2-mod-php{{ php_version }}
        state: present

    # ── MYSQL ────────────────────────────────────────
    - name: MySQL install karo
      apt:
        name:
          - mysql-server
          - python3-mysqldb
        state: present

    - name: MySQL start karo
      service:
        name: mysql
        state: started
        enabled: yes

    - name: MySQL root password set karo
      mysql_user:
        name: root
        password: "{{ mysql_root_password }}"
        login_unix_socket: /var/run/mysqld/mysqld.sock

    # ── VERIFICATION ─────────────────────────────────
    - name: PHP info page banao
      copy:
        content: "<?php phpinfo(); ?>"
        dest: /var/www/html/info.php

    - name: Website test karo
      uri:
        url: "http://{{ ansible_host }}/info.php"
        status_code: 200

    - name: ✅ Setup complete!
      debug:
        msg: "LAMP Stack ready on {{ inventory_hostname }}!"
```

### 🔄 Rolling Update (Zero Downtime)

```yaml
# ── playbooks/rolling-update.yml ─────────────────────
---
- name: 🔄 Rolling Update — Zero Downtime
  hosts: webservers
  become: true
  serial: 1          # ← Ek ek server update karo

  tasks:

    - name: Server load balancer se hata do
      uri:
        url: "http://{{ lb_host }}/remove/{{ inventory_hostname }}"
        method: POST

    - name: 30 seconds wait karo
      pause:
        seconds: 30

    - name: App update karo
      git:
        repo: "https://github.com/myorg/myapp.git"
        dest: /var/www/html
        version: "{{ app_version }}"

    - name: Dependencies install karo
      npm:
        path: /var/www/html
        state: present

    - name: App restart karo
      service:
        name: myapp
        state: restarted

    - name: Health check karo
      uri:
        url: "http://{{ ansible_host }}/health"
        status_code: 200
      retries: 5
      delay: 10

    - name: Server load balancer me wapas add karo
      uri:
        url: "http://{{ lb_host }}/add/{{ inventory_hostname }}"
        method: POST
```

---

## ❌ Common Errors & Fixes

```
╔══════════════════════════════════════════════════════════════════╗
║             COMMON ANSIBLE ERRORS & SOLUTIONS                   ║
╠══════════════════════════════════════════════════════════════════╣
║  ❌ Error                        ║  ✅ Fix                       ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  SSH connection refused          ║  Port 22 open hai? Key sahi? ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Host key verification failed    ║  ansible.cfg me               ║
║                                  ║  host_key_checking = False    ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Permission denied (sudo)        ║  become: true add karo        ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Python not found                ║  ansible_python_interpreter=  ║
║                                  ║  /usr/bin/python3             ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Module not found                ║  pip install module ya        ║
║                                  ║  ansible-galaxy install karo  ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  YAML syntax error               ║  yamllint file.yml se check   ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Variable undefined              ║  vars section me define karo  ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Unreachable host                ║  ansible host -m ping se test ║
╠══════════════════════════════════╬═══════════════════════════════╣
║  Handler not triggered           ║  notify name exactly match    ║
║                                  ║  karna chahiye                ║
╚══════════════════════════════════╩═══════════════════════════════╝
```

---

## 📋 Cheat Sheet

```
╔════════════════════════════════════════════════════════════════════╗
║                  ANSIBLE QUICK CHEAT SHEET                       ║
╠════════════════════════════╦═══════════════════════════════════════╣
║  📋 INVENTORY              ║                                       ║
║  Inventory check           ║  ansible-inventory --list             ║
║  Inventory tree            ║  ansible-inventory --graph            ║
║  Ping all                  ║  ansible all -m ping                  ║
║  Ping group                ║  ansible webservers -m ping           ║
╠════════════════════════════╬═══════════════════════════════════════╣
║  ⚡ AD-HOC                 ║                                       ║
║  Command chalao            ║  ansible all -m command -a "uptime"   ║
║  Package install           ║  ansible all -m apt -a "name=nginx    ║
║                            ║    state=present" --become            ║
║  Service restart           ║  ansible all -m service -a            ║
║                            ║    "name=nginx state=restarted"       ║
║  File copy                 ║  ansible all -m copy -a               ║
║                            ║    "src=f.txt dest=/tmp/"             ║
╠════════════════════════════╬═══════════════════════════════════════╣
║  📝 PLAYBOOK               ║                                       ║
║  Run playbook              ║  ansible-playbook site.yml            ║
║  Dry run                   ║  ansible-playbook site.yml --check    ║
║  Verbose                   ║  ansible-playbook site.yml -v         ║
║  Limit host                ║  ansible-playbook site.yml            ║
║                            ║    --limit web1                       ║
║  Specific tags             ║  ansible-playbook site.yml            ║
║                            ║    --tags install                     ║
║  Syntax check              ║  ansible-playbook --syntax-check      ║
╠════════════════════════════╬═══════════════════════════════════════╣
║  🎭 ROLES                  ║                                       ║
║  Role create               ║  ansible-galaxy init roles/nginx      ║
║  Role install              ║  ansible-galaxy install geerlingguy.. ║
║  Roles list                ║  ansible-galaxy list                  ║
╠════════════════════════════╬═══════════════════════════════════════╣
║  🔒 VAULT                  ║                                       ║
║  File banao                ║  ansible-vault create secrets.yml     ║
║  File encrypt              ║  ansible-vault encrypt file.yml       ║
║  File edit                 ║  ansible-vault edit secrets.yml       ║
║  File view                 ║  ansible-vault view secrets.yml       ║
║  Playbook run              ║  ansible-playbook site.yml            ║
║  (with vault)              ║    --ask-vault-pass                   ║
╠════════════════════════════╬═══════════════════════════════════════╣
║  💡 KEY CONCEPTS           ║                                       ║
║  Agentless                 ║  Sirf SSH chahiye                     ║
║  Idempotent                ║  Baar baar chalao — same result       ║
║  Play                      ║  Hosts + Tasks ka group               ║
║  Task                      ║  Ek kaam                              ║
║  Module                    ║  Task ka tool (apt, copy, service)    ║
║  Handler                   ║  Sirf notify pe chalta hai            ║
║  Role                      ║  Reusable code blocks                 ║
║  Fact                      ║  Server ki auto-collected info        ║
╚════════════════════════════╩═══════════════════════════════════════╝
```
