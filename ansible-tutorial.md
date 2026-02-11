# Ansible Tutorial: Complete Guide for DevOps Engineers
![alt text](images/cover.png)
## Table of Contents
1. [What is Ansible?](#what-is-ansible)
2. [Understanding Configuration Management](#understanding-configuration-management)
3. [Core Concepts](#core-concepts)
4. [Lab Setup with Docker](#lab-setup-with-docker)
5. [Inventory Management](#inventory-management)
6. [Writing Playbooks](#writing-playbooks)
7. [Practical Examples](#practical-examples)
8. [Best Practices](#best-practices)

---

## What is Ansible?

**Ansible** is an open-source, agentless automation tool used in DevOps for:
- **Configuration Management**: Configuring and maintaining servers in a consistent state
- **Application Deployment**: Deploying applications across multiple servers simultaneously
- **Task Automation**: Running repeatable tasks without manual intervention
- **Orchestration**: Coordinating complex workflows across multiple systems

### Key Characteristics

**Agentless Architecture**
- No software or agents need to be installed on target machines
- Uses existing SSH (Linux) or WinRM (Windows) protocols
- Reduces overhead and security concerns

**Written in Python**
- Can be installed using `pip` (Python package manager) or `apt`
- Extensible through Python modules
- Easy to customize and integrate

**Official Documentation**: [https://docs.ansible.com/](https://docs.ansible.com/)

---

## Understanding Configuration Management

Configuration management is the practice of handling changes systematically so that systems maintain integrity over time. In DevOps, this means:

**The Problem**: 
Imagine you have 100 servers that need Nginx installed. Manually SSH-ing into each server would be:
- Time-consuming (hours or days)
- Error-prone (human mistakes)
- Non-repeatable (hard to ensure consistency)
- Difficult to track (no audit trail)

**The Solution (Ansible)**:
- Write configuration once (as code)
- Execute across all servers simultaneously
- Ensure consistency and idempotency
- Maintain version control of infrastructure changes
- Get detailed execution reports

---

## Core Concepts

### 1. Control Node
**Definition**: The machine where Ansible is installed and from which commands are run.

**Examples**:
- Your laptop/workstation
- A dedicated automation server
- CI/CD runners (Jenkins, GitLab CI, GitHub Actions)

**Requirements**:
- Python 3.x installed
- Ansible installed (`sudo apt install ansible` or `pip install ansible`)
- Network access to managed nodes

### 2. Managed Nodes
**Definition**: The target servers/systems that Ansible will configure and manage.

**Types**:
- Virtual Machines (VMs)
- Bare metal servers
- Cloud instances (AWS EC2, Azure VMs, GCP Compute)
- Containers (as in our lab setup)

**Requirements**:
- SSH enabled for Linux/Unix systems
- WinRM enabled for Windows systems
- Python installed (for most modules)
- Network connectivity from control node

### 3. Inventory
**Definition**: A file that defines which servers Ansible will manage and how to connect to them.

**Format Options**:
- **INI format**: Simple, traditional format (`inventory.ini`)
- **YAML format**: More structured, readable format (`inventory.yaml`)
- **Dynamic**: Generated programmatically from cloud providers, CMDBs, etc.

### 4. Playbooks
**Definition**: YAML files that define the automation tasks to be executed.

**Structure**:
- **Hosts**: Which servers to target
- **Tasks**: What actions to perform
- **Order**: Tasks execute sequentially (imperative style)

**Why YAML?**
- Human-readable and easy to understand
- Structured format prevents syntax errors
- Supports complex data structures
- Industry standard for configuration files

---

## Lab Setup with Docker

This tutorial uses Docker containers to simulate real servers, providing a safe learning environment.

### Architecture Overview

```
Your Laptop (Control Node)
    |
    ├── Docker Engine
    |   ├── node1 (Alpine Linux container - simulated server)
    |   |   ├── SSH Server (port 2222 → container port 22)
    |   |   ├── Nginx (port 8002 → container port 80)
    |   |   └── User: ansible/ansible
    |   |
    |   └── node2 (Alpine Linux container - simulated server)
    |       ├── SSH Server (port 2223 → container port 22)
    |       ├── Nginx (port 8003 → container port 80)
    |       └── User: ansible/ansible
```

### File: `docker-compose.yaml`

This file defines our lab infrastructure with two Alpine Linux containers acting as servers.

```yaml
version: "3.9"

services:
  node1:
    image: alpine:3.19
    container_name: node1
    command: >
      sh -c "
      apk update &&
      apk add --no-cache openssh python3 sudo &&
      adduser -D ansible &&
      echo 'ansible:ansible' | chpasswd &&
      echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers &&
      ssh-keygen -A &&
      /usr/sbin/sshd -D
      "
    ports:
      - "2222:22"
      - "8002:80"

  node2:
    image: alpine:3.19
    container_name: node2
    command: >
      sh -c "
      apk update &&
      apk add --no-cache openssh python3 sudo &&
      adduser -D ansible &&
      echo 'ansible:ansible' | chpasswd &&
      echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers &&
      ssh-keygen -A &&
      /usr/sbin/sshd -D
      "
    ports:
      - "2223:22"
      - "8003:80"
```

**Breakdown of What This Does**:

1. **Base Image**: `alpine:3.19`
   - Alpine Linux is lightweight (~5MB)
   - Perfect for learning and testing
   - Contains minimal packages

2. **Container Setup Commands**:
   - `apk update`: Updates package repository
   - `apk add openssh python3 sudo`: Installs required packages
   - `adduser -D ansible`: Creates user 'ansible'
   - `echo 'ansible:ansible' | chpasswd`: Sets password
   - `echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers`: Grants sudo access without password
   - `ssh-keygen -A`: Generates SSH host keys
   - `/usr/sbin/sshd -D`: Starts SSH daemon in foreground

3. **Port Mappings**:
   - `2222:22` (node1) and `2223:22` (node2): SSH access
   - `8002:80` (node1) and `8003:80` (node2): HTTP access

### Starting the Lab

```bash
# Navigate to the lab directory
cd lab1

# Start the containers
docker-compose up -d

# Verify containers are running
docker ps

# Test SSH connection to node1
ssh -p 2222 ansible@localhost
# Password: ansible

# Alternative: Access container directly
docker exec -it node1 sh
```
![alt text](images/docker-run.png)
![alt text](images/docker-run2.png)

**Note:** While trying to `ssh` into the `localhost`, if it throws some errors as such **WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED**, this must be because you rebuilt or restarted your Docker containers.

To fix this issue, 
```
ssh-keygen -f "/home/pujan/.ssh/known_hosts" -R "[localhost]:2222"
ssh-keygen -f "/home/pujan/.ssh/known_hosts" -R "[localhost]:2223"
```
Now, try to ssh again 
```
ssh -p 2222 ansible@localhost
```
**Why Use Docker for This Lab?**
- No need for actual VMs or cloud resources
- Fast startup and teardown
- Isolated environment (won't affect your system)
- Consistent experience across different operating systems
- Easy to reset and retry

### File: `setup_dependency.sh`

```bash
sudo apt install sshpass -y
```

**Purpose**: Installs `sshpass` on the control node (your laptop).

**What is sshpass?**
- Allows non-interactive password authentication
- Needed for Ansible to use password-based SSH
- Alternative: Use SSH keys (more secure, production-recommended)

**Installation**:
```bash
chmod +x setup_dependency.sh
./setup_dependency.sh
```
![alt text](images/setup_dependency.png)

**Check Ansible Installation**:
```bash
ansible --version
```

You should see output like:
```
ansible [core 2.x.x]
  config file = None
  configured module search path = ...
  ansible python module location = ...
  executable location = /usr/bin/ansible
  python version = 3.x.x
```
---

## Inventory Management

The inventory tells Ansible **which servers to manage** and **how to connect to them**.

### File: `inventory.ini` (INI Format)

```ini
[docker_nodes]
node1 ansible_host=127.0.0.1 ansible_port=2222 ansible_ssh_common_args='-o StrictHostKeyChecking=no'
node2 ansible_host=127.0.0.1 ansible_port=2223 ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[docker_nodes:vars]
ansible_user=ansible
ansible_password=ansible
ansible_become=true
```

**Breakdown**:

1. **Group Definition**: `[docker_nodes]`
   - Groups related servers together
   - You can have multiple groups: `[webservers]`, `[databases]`, etc.
   - Allows targeting specific server groups in playbooks

2. **Host Definitions**:
   - `node1` and `node2`: Host names (can be any identifier)
   - `ansible_host=127.0.0.1`: Actual IP/hostname to connect to
   - `ansible_port=2222/2223`: SSH port (default is 22)
   - `ansible_ssh_common_args='-o StrictHostKeyChecking=no'`: Disables SSH host key verification (lab only!)

3. **Group Variables**: `[docker_nodes:vars]`
   - `ansible_user=ansible`: Username for SSH connection
   - `ansible_password=ansible`: Password (not recommended for production!)
   - `ansible_become=true`: Use sudo/become for privilege escalation

### File: `inventory.yaml` (YAML Format)

```yaml
docker_nodes:
  hosts:
    node1:
      ansible_host: 127.0.0.1
      ansible_port: 2222
      ansible_user: ansible
      ansible_password: ansible
      ansible_ssh_common_args: '-o StrictHostKeyChecking=no'
    node2:
      ansible_host: 127.0.0.1
      ansible_port: 2223
      ansible_user: ansible
      ansible_password: ansible
      ansible_ssh_common_args: '-o StrictHostKeyChecking=no'
```

**Breakdown**:

- More readable and structured than INI
- Better for complex inventories with multiple variables
- Easier to integrate with other YAML-based tools

**INI vs YAML**:
| Aspect | INI | YAML |
|--------|-----|------|
| Readability | Good for simple setups | Better for complex structures |
| Variables | Limited nesting | Supports deep nesting |
| Lists/Arrays | Difficult | Native support |
| Industry Trend | Traditional | Modern preference |

### Viewing Inventory Structure

```bash
# View inventory graph (shows hierarchy)
ansible-inventory --graph -i inventory.yaml
```
![alt text](images/graph.png)

**Understanding the Hierarchy**:
- `@all`: Root group containing all hosts (automatically created)
- `@ungrouped`: Hosts not in any group
- `@docker_nodes`: Our custom group
- Individual hosts: `node1`, `node2`

### Testing Connectivity

```bash
# Ping all hosts in inventory
ansible -i inventory.yaml all -m ping
```
![alt text](images/ping.png)

**Note:** If you face some errors such as:
![alt text](images/error1.png)

There are two things, both confirmed by the error:
- SSH host key mismatch (Docker containers recreated)
-  SSH key not trusted / not accepted → Ansible refuses to connect

Ansible uses the same SSH rules as `ssh`, but it’s stricter because it runs non-interactively.
To fix this properly,

1. Remove old SSH fingerprints (exactly as Ansible says)
```
ssh-keygen -f "/home/pujan/.ssh/known_hosts" -R "[127.0.0.1]:2222"
ssh-keygen -f "/home/pujan/.ssh/known_hosts" -R "[127.0.0.1]:2223"
```
Important:
- Your inventory uses 127.0.0.1, not localhost
- SSH treats `[localhost]:2222` and `[127.0.0.1]:2222` as different hosts

2. Verify again: `ansible -i inventory.yaml all -m ping`

**What This Tests**:
- Network connectivity
- SSH authentication
- Python availability on managed nodes
- Privilege escalation (if configured)

---

## Writing Playbooks

Playbooks are the heart of Ansible automation. They describe **what you want to do** and **where you want to do it**.

### Playbook Structure

Every playbook is a **YAML list** containing one or more **plays**. Each play contains:

1. **Name**: Description of what this play does
2. **Hosts**: Which servers to target
3. **Variables**: Optional configuration
4. **Tasks**: Ordered list of actions to perform

### File: `playbook-nginx.yaml`

This playbook installs and starts Nginx on all managed nodes.

```yaml
- name: Install and run Nginx on Alpine nodes
  hosts: docker_nodes
  become: true

  tasks:
    - name: Check connectivity
      ping:

    - name: Install nginx
      apk:
        name: nginx
        state: present

    - name: Create nginx run directory
      file:
        path: /run/nginx
        state: directory

    - name: Start nginx
      command: nginx
      args:
        creates: /run/nginx/nginx.pid
```

**Line-by-Line Explanation**:

1. **Play Definition**:
   ```yaml
   - name: Install and run Nginx on Alpine nodes
   ```
   - Descriptive name for logging and documentation
   - Shows in output when playbook runs

2. **Target Hosts**:
   ```yaml
   hosts: docker_nodes
   ```
   - Targets all hosts in the `docker_nodes` group
   - Could also use: `all`, `node1`, `node2`, or patterns like `web*`

3. **Privilege Escalation**:
   ```yaml
   become: true
   ```
   - Equivalent to using `sudo`
   - Required for system-level operations (installing packages, etc.)

4. **Task 1: Connectivity Check**:
   ```yaml
   - name: Check connectivity
     ping:
   ```
   - Uses Ansible's `ping` module (not ICMP ping!)
   - Verifies SSH connection and Python availability
   - Good practice to start playbooks with this

5. **Task 2: Install Nginx**:
   ```yaml
   - name: Install nginx
     apk:
       name: nginx
       state: present
   ```
   - `apk`: Alpine Linux package manager module
   - `name: nginx`: Package to install
   - `state: present`: Ensure package is installed
   
   **Idempotency**: If Nginx is already installed, Ansible skips this (no changes made)

6. **Task 3: Create Runtime Directory**:
   ```yaml
   - name: Create nginx run directory
     file:
       path: /run/nginx
       state: directory
   ```
   - `file`: Module for managing files and directories
   - Alpine requires this directory for Nginx to run
   - `state: directory`: Ensures it exists (creates if missing)

7. **Task 4: Start Nginx**:
   ```yaml
   - name: Start nginx
     command: nginx
     args:
       creates: /run/nginx/nginx.pid
   ```
   - `command`: Runs shell commands
   - `creates`: Idempotency check - only runs if PID file doesn't exist
   - Prevents starting Nginx multiple times

### Running the Playbook

```bash
ansible-playbook -i inventory.yaml playbook-nginx.yaml
```

**Output Explanation**:

![alt text](images/playbook1.png)


**Understanding the Output**:
- **ok**: Task completed, no changes needed
- **changed**: Task made changes to the system
- **unreachable**: Cannot connect to host
- **failed**: Task encountered an error

**Testing the Result**:
```bash
# Visit in browser
http://localhost:8002  # node1
http://localhost:8003  # node2
```

You'll see: **404 Not Found** with Nginx branding.

![alt text](images/404.png)

**Why 404?**
- Nginx is running
- No content exists at `/var/lib/nginx/html/index.html`
- Alpine's Nginx comes with minimal default configuration
- This is expected! We'll fix it with the next playbook.

### File: `playbook-site.yaml`

This playbook creates custom content and configures Nginx to serve it.

```yaml
- name: Replace Nginx default page with a custom one
  hosts: docker_nodes
  become: true

  tasks:
    - name: Create custom index.html
      copy:
        dest: /var/lib/nginx/html/index.html
        content: |
          <!DOCTYPE html>
          <html>
          <head>
              <title>My Custom Page</title>
          </head>
          <body>
              <h1>Hello from Ansible!</h1>
              <p>This is a minimal custom page.</p>
          </body>
          </html>
        owner: root
        group: root
        mode: '0644'

    - name: Fix nginx default site
      copy:
        dest: /etc/nginx/http.d/default.conf
        content: |
          server {
              listen 80 default_server;

              location / {
                  root /var/lib/nginx/html;
                  index index.html;
              }
          }

    - name: Reload nginx if config changes
      command: nginx -s reload
```

**Line-by-Line Explanation**:

1. **Task 1: Create HTML Content**:
   ```yaml
   - name: Create custom index.html
     copy:
       dest: /var/lib/nginx/html/index.html
       content: |
         <!DOCTYPE html>
         ...
       owner: root
       group: root
       mode: '0644'
   ```
   
   - `copy`: Module for creating/copying files
   - `dest`: Target file path on managed nodes
   - `content: |`: Multi-line string (the `|` means literal block)
   - `owner/group`: File ownership
   - `mode: '0644'`: File permissions (readable by all, writable by owner)

2. **Task 2: Configure Nginx**:
   ```yaml
   - name: Fix nginx default site
     copy:
       dest: /etc/nginx/http.d/default.conf
       content: |
         server {
             listen 80 default_server;
             location / {
                 root /var/lib/nginx/html;
                 index index.html;
             }
         }
   ```
   
   - Creates Nginx server block configuration
   - `listen 80`: Listen on port 80 (HTTP)
   - `root /var/lib/nginx/html`: Document root directory
   - `index index.html`: Default file to serve

3. **Task 3: Reload Nginx**:
   ```yaml
   - name: Reload nginx if config changes
     command: nginx -s reload
   ```
   
   - Tells Nginx to reload configuration
   - Applies changes without downtime
   - Better than restarting the service

### Running the Second Playbook

```bash
ansible-playbook -i inventory.yaml playbook-site.yaml
```

![alt text](images/playbook2.png)

**Testing the Result**:
```bash
# Visit in browser
http://localhost:8002  # node1
http://localhost:8003  # node2
```

You should now see:
```
Hello from Ansible!
This is a minimal custom page.
```

![alt text](images/loading.png)


**Success!** You've automated:
1. Server configuration (Nginx installation)
2. Content deployment (HTML file)
3. Service configuration (Nginx config)
4. Service management (reload)

All on multiple servers simultaneously with a single command!

---

## Practical Examples

### Example 1: Running Ad-Hoc Commands

Sometimes you need quick one-off commands without writing a playbook.

```bash
# Check disk space on all nodes
ansible -i inventory.yaml all -m command -a "df -h"

# Install a package
ansible -i inventory.yaml docker_nodes -m apk -a "name=curl state=present" --become

# Restart a service
ansible -i inventory.yaml all -m command -a "nginx -s reload" --become

# Gather system information
ansible -i inventory.yaml all -m setup
```

### Example 2: Using Variables

Create a playbook with variables for reusability:

```yaml
- name: Deploy custom web page
  hosts: docker_nodes
  become: true
  vars:
    page_title: "Production Server"
    welcome_message: "Welcome to our application!"
  
  tasks:
    - name: Create index.html with variables
      copy:
        dest: /var/lib/nginx/html/index.html
        content: |
          <!DOCTYPE html>
          <html>
          <head>
              <title>{{ page_title }}</title>
          </head>
          <body>
              <h1>{{ welcome_message }}</h1>
          </body>
          </html>
```

### Example 3: Conditional Execution

```yaml
- name: Install packages based on conditions
  hosts: all
  become: true
  
  tasks:
    - name: Install nginx on web servers only
      apk:
        name: nginx
        state: present
      when: "'webservers' in group_names"
    
    - name: Install postgresql on database servers
      apk:
        name: postgresql
        state: present
      when: "'databases' in group_names"
```

### Example 4: Loops

```yaml
- name: Install multiple packages
  hosts: docker_nodes
  become: true
  
  tasks:
    - name: Install utilities
      apk:
        name: "{{ item }}"
        state: present
      loop:
        - curl
        - wget
        - vim
        - git
```

---

## Understanding Idempotency

**Idempotency** is a critical concept in Ansible. It means:
> "Running the same playbook multiple times produces the same result, making changes only when necessary."

### Example Demonstration

**First Run**:
```bash
ansible-playbook -i inventory.yaml playbook-nginx.yaml

# Output shows:
# changed=3  (Nginx installed, directory created, service started)
```

**Second Run** (immediate):
```bash
ansible-playbook -i inventory.yaml playbook-nginx.yaml

# Output shows:
# changed=0  (Everything already in desired state)
```

**Why This Matters**:
- Safe to run playbooks multiple times
- Ansible detects current state and only makes needed changes
- Reduces risk of errors from re-applying configurations
- Provides clear visibility into what changed

**Like Terraform**:
- Both are declarative (describe desired state)
- Both detect drift from desired state
- Both apply only necessary changes
- Key difference: Terraform focuses on infrastructure, Ansible on configuration

---

## Best Practices

### 1. Inventory Management

**Don't**:
- Store passwords in plain text (use Ansible Vault)
- Use `StrictHostKeyChecking=no` in production
- Mix production and development hosts in same inventory

**Do**:
```bash
# Use SSH keys instead of passwords
ssh-keygen -t ed25519
ssh-copy-id -p 2222 ansible@localhost

# Update inventory to use keys
ansible_user=ansible
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

### 2. Playbook Organization

**Directory Structure**:
```
ansible/
├── inventory/
│   ├── production/
│   │   └── hosts.yaml
│   └── staging/
│       └── hosts.yaml
├── playbooks/
│   ├── webserver.yaml
│   ├── database.yaml
│   └── monitoring.yaml
├── roles/
│   ├── nginx/
│   ├── postgresql/
│   └── common/
└── ansible.cfg
```

### 3. Use Roles for Reusability

Roles organize playbooks into reusable components:

```
roles/nginx/
├── tasks/
│   └── main.yaml       # Tasks to execute
├── handlers/
│   └── main.yaml       # Handlers for service restarts
├── templates/
│   └── nginx.conf.j2   # Template files
├── files/
│   └── index.html      # Static files
├── vars/
│   └── main.yaml       # Variables
└── defaults/
    └── main.yaml       # Default variables
```

### 4. Testing

```bash
# Check syntax without executing
ansible-playbook --syntax-check playbook.yaml

# Dry run (see what would change)
ansible-playbook --check playbook.yaml

# Run only specific tags
ansible-playbook --tags "configuration" playbook.yaml

# Limit to specific hosts
ansible-playbook --limit "node1" playbook.yaml
```

### 5. Error Handling

```yaml
- name: Handle errors gracefully
  hosts: all
  
  tasks:
    - name: Attempt risky operation
      command: /usr/bin/risky-command
      register: result
      ignore_errors: yes
    
    - name: Debug if failed
      debug:
        msg: "Command failed: {{ result.stderr }}"
      when: result.failed
    
    - name: Rollback on failure
      command: /usr/bin/rollback
      when: result.failed
```

---

## Summary: Key Takeaways

1. **Ansible = Agentless Automation**
   - No agents needed on managed nodes
   - Uses SSH/WinRM for communication
   - Perfect for configuration management

2. **Infrastructure as Code**
   - Configuration defined in version-controlled files
   - Repeatable and auditable
   - Treats servers like cattle, not pets

3. **Declarative and Idempotent**
   - Describe desired state, not steps
   - Safe to run multiple times
   - Only changes what's necessary

4. **Simple but Powerful**
   - YAML for readability
   - Extensive module library
   - Scales from 1 to 1000+ servers

5. **Learning Path**
   - Start with ad-hoc commands
   - Move to simple playbooks
   - Graduate to roles and complex orchestration
   - Integrate with CI/CD pipelines

---

## Execution Sequence Summary

To recap the order of operations in this lab:

1. **Setup Infrastructure**:
   ```bash
   docker-compose up -d
   ```

2. **Install Dependencies**:
   ```bash
   ./setup_dependency.sh
   ```

3. **Verify Connectivity**:
   ```bash
   ansible-inventory --graph -i inventory.yaml
   ansible -i inventory.yaml all -m ping
   ```

4. **Deploy Nginx**:
   ```bash
   ansible-playbook -i inventory.yaml playbook-nginx.yaml
   ```

5. **Deploy Content**:
   ```bash
   ansible-playbook -i inventory.yaml playbook-site.yaml
   ```

6. **Verify Results**:
   - Visit http://localhost:8002 and http://localhost:8003

7. **Cleanup** (when done):
   ```bash
   docker-compose down
   ```

---

## Next Steps

1. **Explore Ansible Galaxy**: Pre-built roles for common tasks
2. **Learn Ansible Vault**: Encrypt sensitive data
3. **Study Jinja2 Templating**: Dynamic configuration files
4. **Practice Error Handling**: Robust production playbooks
5. **Integrate with CI/CD**: Automate deployments
6. **Learn Dynamic Inventories**: Cloud provider integration
7. **Explore AWX/Tower**: Enterprise Ansible with GUI

---

## Additional Resources

- **Official Documentation**: https://docs.ansible.com/
- **Ansible Galaxy**: https://galaxy.ansible.com/
- **Best Practices Guide**: https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html
- **Module Index**: https://docs.ansible.com/ansible/latest/collections/index.html

---

**Remember**: The best way to learn Ansible is by doing. Experiment with these examples, break things in your lab environment, and gradually build more complex automation. Happy automating! 🚀
