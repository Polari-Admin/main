# Ansible DevOps Interview Guide

## Comprehensive Interview Questions, Answers, Practical Examples, and Real-World Production Scenarios

> **Audience:** DevOps Engineers, Linux/System Administrators, Infrastructure Engineers, Platform Engineers, and Senior DevOps Engineers  
> **Level:** Beginner to Senior / Expert  
> **Focus:** Enterprise automation, Linux operations, configuration management, infrastructure as code, security, troubleshooting, and production operations  
> **Version note:** Examples use modern Ansible Core conventions. Verify module options against the Ansible version installed in your environment.

---

# Table of Contents

1. Ansible Fundamentals
2. Ansible Architecture and Execution Model
3. Installation and Environment Preparation
4. Inventory Management
5. Ad-hoc Commands
6. Playbooks and YAML
7. Tasks, Modules, and Handlers
8. Variables, Facts, and Precedence
9. Conditions, Loops, and Error Handling
10. Templates and Jinja2
11. Roles and Collections
12. Ansible Configuration and Project Structure
13. SSH, Privilege Escalation, and Authentication
14. Files, Packages, Services, Users, and Linux Administration
15. Idempotency and Safe Automation
16. Secrets Management with Ansible Vault
17. Dynamic Inventory and Cloud Automation
18. Parallelism, Performance, and Delegation
19. Tags, Check Mode, Diff Mode, and Execution Control
20. Ansible for Docker and Kubernetes Operations
21. CI/CD and GitOps Integration
22. Security and Enterprise Best Practices
23. Troubleshooting and Debugging
24. Backup, Recovery, and Disaster Recovery Automation
25. Senior / Expert-Level Questions
26. Real-World Production Scenarios
27. Best Practices and Operational Standards
28. Troubleshooting Commands and Quick Reference
29. Interview Checklist and Answering Framework

---

# 1. Ansible Fundamentals

### Q1. What is Ansible?

**Answer:**

Ansible is an open-source automation and configuration-management platform. It is commonly used to automate:

- Operating-system configuration.
- Package installation and updates.
- User and group management.
- Service deployment and lifecycle operations.
- Configuration-file distribution.
- Application deployment.
- Infrastructure provisioning through supported integrations.
- Orchestration across multiple servers.
- Repetitive operational and maintenance tasks.

Ansible describes the desired state in YAML playbooks and executes tasks through modules on managed nodes.

### Q2. What problems does Ansible solve?

It reduces manual and inconsistent administration. For example, instead of connecting to 100 Linux servers and installing the same package manually, an administrator can define the desired state once and apply it to all selected hosts.

Benefits include:

- Repeatability.
- Consistency.
- Reduced human error.
- Auditability through version control.
- Faster provisioning and recovery.
- Reusable automation.
- Easier standardization across environments.

### Q3. Is Ansible agentless?

Yes, for typical Linux/Unix management Ansible does not require a continuously running agent on managed nodes. The control node connects over SSH, transfers or executes the required module code, and collects the result.

Agentless does **not** mean that no prerequisites exist. Managed nodes still need a supported connection method, suitable Python for most POSIX modules, credentials, permissions, and network connectivity.

### Q4. What is the control node?

The control node is the machine from which Ansible commands and playbooks are run. It contains Ansible Core, inventory, configuration, playbooks, roles, collections, and credentials or access to credential providers.

### Q5. What is a managed node?

A managed node is a target system controlled by Ansible. It may be a Linux server, network device, Windows host, cloud resource, or another supported endpoint.

### Q6. What is the difference between Ansible and Ansible Automation Platform?

Ansible Core provides the command-line automation engine and essential execution capabilities. Red Hat Ansible Automation Platform adds enterprise capabilities such as supported automation content, automation controller, automation hub, execution environments, centralized credential management, RBAC, workflow orchestration, and enterprise support.

The exact product components and licensing depend on the platform release.

### Q7. What is configuration management?

Configuration management is the controlled process of defining, applying, and maintaining system configuration so that systems remain in a known and desired state.

Examples:

- Ensuring NGINX is installed and enabled.
- Keeping SSH configuration consistent.
- Managing users and sudo rules.
- Maintaining approved package versions.
- Applying security baselines.

### Q8. What is orchestration?

Orchestration coordinates multiple automation tasks or systems in a defined order. For example: remove a node from a load balancer, deploy an application, validate health, and add the node back.

### Q9. What is the difference between procedural and declarative automation?

Procedural automation focuses on the sequence of commands to execute. Declarative automation describes the desired end state.

Ansible supports declarative behavior through state-oriented modules such as `ansible.builtin.package` and `ansible.builtin.service`. A playbook still has an ordered task sequence, so not every Ansible task is purely declarative.

### Q10. What is idempotency?

An operation is idempotent when repeating it produces the same final state without repeatedly changing the system.

For example, the following task ensures a package is installed. If it is already installed, a second run should not reinstall it:

```yaml
- name: Ensure NGINX is installed
  ansible.builtin.package:
    name: nginx
    state: present
```

Idempotency is essential for safe repeatable automation.

### Q11. Is every Ansible module idempotent?

No. Many state-oriented modules are designed to be idempotent, but command-oriented modules such as `command` and `shell` cannot automatically understand whether the requested operation has already been completed.

Use a purpose-built module where possible. If a command is unavoidable, use `creates`, `removes`, `changed_when`, or another explicit condition.

### Q12. What is the difference between Ansible and shell scripts?

| Ansible | Shell script |
|---|---|
| Uses modules with structured arguments | Usually executes commands |
| Supports inventory and host groups | Requires custom host-management logic |
| Provides playbooks, roles, and handlers | Requires custom reuse conventions |
| Supports privilege escalation and multiple connection types | Must implement these details |
| Many modules provide idempotent state management | Idempotency must be designed manually |
| Produces structured task results | Output often requires custom parsing |

Shell scripts remain useful for focused tasks. Ansible is usually better for repeatable multi-host configuration and orchestration.

---

# 2. Ansible Architecture and Execution Model

### Q13. Explain the Ansible architecture.

The main components are:

1. **Control node:** Runs Ansible.
2. **Inventory:** Defines target hosts and groups.
3. **Playbook:** Defines plays and tasks.
4. **Modules:** Perform operations on managed nodes.
5. **Plugins:** Extend connection, lookup, callback, inventory, strategy, and other behavior.
6. **Roles:** Package reusable automation content.
7. **Collections:** Distribute modules, plugins, and roles under a namespace.
8. **Managed nodes:** Systems where tasks are executed.

### Q14. How does Ansible execute a playbook?

A simplified execution flow is:

1. Read configuration and command-line options.
2. Load inventory and determine target hosts.
3. Parse the playbook.
4. Gather facts if enabled.
5. Evaluate variables, conditions, and task applicability.
6. Execute tasks according to the selected strategy and fork limit.
7. Transfer and execute modules through the configured connection.
8. Collect results and evaluate handlers.
9. Display a recap.

### Q15. What happens when Ansible connects to a Linux host?

Typically:

1. The control node resolves the target hostname.
2. Ansible establishes an SSH connection.
3. Authentication is performed using the configured key, password, or other supported method.
4. Ansible stages the module payload as required.
5. The module runs with the selected remote user and privilege level.
6. The result is returned to the control node.

The exact transport and execution details can vary by connection plugin and configuration.

### Q16. What is a module?

A module is a unit of automation that performs a specific operation. Examples:

- `ansible.builtin.copy`
- `ansible.builtin.template`
- `ansible.builtin.file`
- `ansible.builtin.package`
- `ansible.builtin.service`
- `ansible.builtin.user`
- `ansible.builtin.systemd_service`
- `ansible.builtin.command`

### Q17. What is a plugin?

A plugin extends Ansible's behavior. Common plugin types include:

- Connection plugins.
- Inventory plugins.
- Lookup plugins.
- Filter plugins.
- Callback plugins.
- Strategy plugins.
- Become plugins.
- Vars plugins.

A module performs an operation; a plugin changes or extends how Ansible works.

### Q18. What is the difference between a module and a role?

A module performs a specific operation. A role is a reusable structure that organizes tasks, handlers, variables, templates, files, defaults, and metadata into a reusable unit.

### Q19. What is an execution strategy?

A strategy controls how tasks are scheduled across hosts.

Common strategies:

- `linear`: Each task is completed across the active hosts before moving to the next task.
- `free`: Hosts can progress through tasks independently.
- `host_pinned`: Used in specific execution environments to keep execution associated with a host.

Choose a strategy carefully. A `free` strategy can improve throughput but may be inappropriate when strict cross-host sequencing is required.

### Q20. What is the difference between `linear` and `free`?

With `linear`, hosts generally move through the play in task order together. With `free`, a faster host can continue to later tasks while another host is still working on an earlier task.

Example:

```yaml
- name: Example execution strategy
  hosts: application
  strategy: free
  tasks:
    - name: Check service
      ansible.builtin.service_facts:
```

---

# 3. Installation and Environment Preparation

### Q21. How do you install Ansible on Ubuntu?

Use the organization's approved package source. A basic distribution-package installation is:

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

For controlled enterprise environments, pin and approve the Ansible version instead of automatically installing the newest available package.

### Q22. How do you install Ansible on RHEL/Rocky Linux?

The package and repository depend on the operating-system release and subscription/repository configuration. A typical DNF-based approach is:

```bash
sudo dnf install -y ansible-core
ansible --version
```

Check approved repositories and vendor support before choosing the package.

### Q23. How can you install Ansible in an isolated Python environment?

A virtual environment can isolate Python packages:

```bash
python3 -m venv ~/venvs/ansible
source ~/venvs/ansible/bin/activate
python -m pip install --upgrade pip
python -m pip install ansible-core
ansible --version
```

For production, pin the approved version and dependencies, and maintain a reproducible installation process.

### Q24. What prerequisites are required on managed Linux nodes?

Common prerequisites include:

- SSH connectivity from the control node.
- A valid remote account.
- Appropriate authentication.
- Python for most POSIX modules.
- Permission to perform the requested operations.
- Sudo/become access when root privileges are required.
- Firewall and routing rules that allow the connection.

### Q25. How do you verify the Ansible installation?

```bash
ansible --version
ansible-config dump --only-changed
ansible-doc -l
ansible-galaxy --version
```

### Q26. What is the difference between `ansible` and `ansible-playbook`?

- `ansible` runs ad-hoc tasks against inventory hosts.
- `ansible-playbook` executes YAML playbooks.

Examples:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini site.yml
```

### Q27. How do you install a collection?

```bash
ansible-galaxy collection install community.general
ansible-galaxy collection list
```

For repeatable projects, define collection dependencies in `collections/requirements.yml` and install a pinned version.

```yaml
---
collections:
  - name: community.general
    version: ">=10.0.0,<11.0.0"
```

For strict reproducibility, pin an exact tested version.

---

# 4. Inventory Management

### Q28. What is an inventory?

Inventory defines the hosts and groups that Ansible manages. It can be static or dynamic and can be written in INI or YAML formats.

### Q29. Show a basic INI inventory.

```ini
[web]
web01.example.com
web02.example.com

[database]
db01.example.com

[production:children]
web
database

[production:vars]
ansible_user=automation
ansible_become=true
```

### Q30. Show a YAML inventory.

```yaml
---
all:
  children:
    web:
      hosts:
        web01.example.com:
        web02.example.com:
      vars:
        ansible_user: automation
        ansible_become: true

    database:
      hosts:
        db01.example.com:
```

### Q31. What is the difference between `hosts`, `children`, and `vars`?

- `hosts` lists individual managed nodes.
- `children` groups other groups.
- `vars` defines variables for the group or host scope where it appears.

### Q32. What are `host_vars` and `group_vars`?

They are conventional directories for organizing inventory variables.

Example:

```text
inventory/
├── hosts.yml
├── group_vars/
│   ├── all.yml
│   ├── web.yml
│   └── database.yml
└── host_vars/
    ├── web01.example.com.yml
    └── db01.example.com.yml
```

`group_vars/all.yml`:

```yaml
---
ansible_user: automation
ntp_servers:
  - 10.10.10.10
  - 10.10.10.11
```

### Q33. How do you target a specific host or group?

```bash
ansible web -i inventory/hosts.yml -m ansible.builtin.ping
ansible web01.example.com -i inventory/hosts.yml -m ansible.builtin.ping
ansible 'web:&production' -i inventory.ini -m ansible.builtin.ping
```

### Q34. What is the difference between `all` and `ungrouped`?

`all` is the implicit group containing every inventory host. `ungrouped` contains hosts that are not members of any other group.

### Q35. What is dynamic inventory?

Dynamic inventory obtains hosts and host variables from an external source, such as a cloud provider, virtualization platform, CMDB, or custom inventory script/plugin.

Advantages:

- Avoids maintaining a second static host list.
- Reflects infrastructure changes.
- Can group hosts using metadata.
- Supports cloud and ephemeral infrastructure.

### Q36. How do you inspect inventory?

```bash
ansible-inventory -i inventory/hosts.yml --list
ansible-inventory -i inventory/hosts.yml --graph
ansible-inventory -i inventory/hosts.yml --host web01.example.com
```

### Q37. What is an inventory alias?

An inventory alias is a logical host name that can map to a different address.

```ini
[web]
web01 ansible_host=192.168.10.21
```

This allows playbooks to use `web01` while Ansible connects to the specified IP address.

### Q38. How do you define different SSH ports?

```ini
[web]
web01 ansible_host=192.168.10.21 ansible_port=2222
```

Or use `ansible_ssh_port` where required by the environment and version conventions.

### Q39. How do you separate development, UAT, and production inventories?

Use separate inventory files or directories, and keep environment-specific variables outside common roles.

```text
inventories/
├── dev/
│   ├── hosts.yml
│   └── group_vars/
├── uat/
│   ├── hosts.yml
│   └── group_vars/
└── prod/
    ├── hosts.yml
    └── group_vars/
```

Never assume that changing the inventory alone is a sufficient production safety control. Add approvals, limits, and deployment safeguards.

---

# 5. Ad-hoc Commands

### Q40. What is an ad-hoc command?

An ad-hoc command executes one module operation without creating a playbook. It is useful for quick checks and one-time administrative tasks.

### Q41. How do you test connectivity?

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

The Ansible `ping` module tests Ansible connectivity and module execution. It is not an ICMP ping.

### Q42. How do you run a command on all servers?

```bash
ansible all -i inventory.ini -m ansible.builtin.command -a "uptime"
```

### Q43. How do you check disk usage?

```bash
ansible all -i inventory.ini -m ansible.builtin.command -a "df -h"
```

For structured automation, prefer an appropriate module or facts rather than parsing command output.

### Q44. How do you install a package?

```bash
ansible web -i inventory.ini -b \
  -m ansible.builtin.package \
  -a "name=nginx state=present"
```

### Q45. How do you start a service?

```bash
ansible web -i inventory.ini -b \
  -m ansible.builtin.service \
  -a "name=nginx state=started enabled=true"
```

### Q46. How do you copy a file?

```bash
ansible web -i inventory.ini -m ansible.builtin.copy \
  -a "src=files/motd dest=/etc/motd"
```

The source path is resolved on the control node for the normal `copy` use case.

### Q47. How do you restart a service on a selected group?

```bash
ansible web -i inventory.ini -b \
  -m ansible.builtin.service \
  -a "name=nginx state=restarted"
```

Use a controlled rollout for production rather than restarting every server simultaneously.

### Q48. How do you execute a command as root?

```bash
ansible all -i inventory.ini -b \
  -m ansible.builtin.command -a "id"
```

`-b` enables privilege escalation, commonly through sudo.

---

# 6. Playbooks and YAML

### Q49. What is a playbook?

A playbook is a YAML file containing one or more plays. Each play maps a set of hosts to tasks, variables, handlers, and execution settings.

### Q50. What is a play?

A play defines which hosts to target and what automation to apply to them.

### Q51. Show a simple playbook.

```yaml
---
- name: Configure web servers
  hosts: web
  become: true
  gather_facts: true

  tasks:
    - name: Install NGINX
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure NGINX is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run it:

```bash
ansible-playbook -i inventory/hosts.yml site.yml
```

### Q52. What is the difference between a playbook and a task?

A playbook is the overall YAML automation document. A task is one operation inside a play.

### Q53. What does `gather_facts` do?

It collects system information from managed nodes and exposes it through the `ansible_facts` variable structure and commonly used fact variables.

Example:

```yaml
- name: Inspect managed nodes
  hosts: all
  gather_facts: true
  tasks:
    - name: Display operating system
      ansible.builtin.debug:
        msg: "{{ ansible_facts.distribution }} {{ ansible_facts.distribution_version }}"
```

### Q54. How do you disable fact gathering?

```yaml
- name: Fast maintenance play
  hosts: all
  gather_facts: false
  tasks:
    - name: Check uptime
      ansible.builtin.command: uptime
      changed_when: false
```

Disable it only when the play does not need facts.

### Q55. What is YAML indentation's importance?

YAML structure depends on indentation. Use spaces, not tabs, and keep indentation consistent. A syntactically valid YAML file can still express the wrong Ansible structure, so validate and review it.

### Q56. How do you validate a playbook?

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-lint site.yml
```

Syntax validation does not guarantee that tasks will succeed on the target systems.

### Q57. How do you run a playbook against one host?

```bash
ansible-playbook -i inventory.ini site.yml --limit web01
```

### Q58. How do you pass a variable at runtime?

```bash
ansible-playbook -i inventory.ini site.yml \
  -e "environment=uat"
```

For structured data, use JSON or a YAML file:

```bash
ansible-playbook -i inventory.ini site.yml -e @vars/uat.yml
```

### Q59. What is `serial`?

`serial` controls how many hosts are processed in each batch. It is useful for rolling changes.

```yaml
- name: Rolling web deployment
  hosts: web
  serial: 1
  become: true
  tasks:
    - name: Deploy configuration
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
```

### Q60. What is `max_fail_percentage`?

It defines the maximum percentage of hosts in a play batch that may fail before Ansible stops the play. Understand its interaction with `serial` before using it as a production guardrail.

---

# 7. Tasks, Modules, and Handlers

### Q61. What is a task?

A task invokes a module with arguments and a descriptive name. Tasks execute in order unless execution flow is altered by conditions, includes, errors, or other controls.

### Q62. Why should tasks have descriptive names?

Clear names improve readability, logs, troubleshooting, auditability, and operational handover.

### Q63. What is a handler?

A handler is a task that runs when notified by another task. Handlers are commonly used to restart or reload services only when a related configuration changes.

```yaml
tasks:
  - name: Deploy NGINX configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      validate: "nginx -t -c %s"
    notify: Reload NGINX

handlers:
  - name: Reload NGINX
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

### Q64. When does a handler run?

Normally, notified handlers run at the end of the relevant section of a play. Multiple notifications to the same handler generally result in one handler execution during that handler flush cycle.

### Q65. What is `meta: flush_handlers`?

It forces pending handlers to run at that point in the play.

```yaml
- name: Apply pending handlers now
  ansible.builtin.meta: flush_handlers
```

Use it only when subsequent tasks require the handler's effect immediately.

### Q66. What is the difference between `command` and `shell`?

- `command` executes a command without a shell.
- `shell` executes through a shell and supports shell features such as pipes, redirection, and environment expansion.

Prefer `command` when shell features are unnecessary.

```yaml
- name: Run a simple command
  ansible.builtin.command:
    argv:
      - /usr/bin/uptime
  changed_when: false
```

### Q67. Why is `shell` considered riskier?

Shell parsing can introduce quoting mistakes, injection risks, and unexpected interpretation of special characters. It can also make idempotency and result handling harder.

### Q68. What is `changed_when`?

It defines when Ansible should report a task as changed.

```yaml
- name: Check application version
  ansible.builtin.command: /opt/app/bin/app --version
  register: app_version
  changed_when: false
```

### Q69. What is `failed_when`?

It defines the condition under which a task should be considered failed.

```yaml
- name: Check application response
  ansible.builtin.command: curl -fsS http://127.0.0.1:8080/health
  register: health
  changed_when: false
  failed_when: health.rc != 0
```

### Q70. What does `register` do?

It stores a task result in a variable for later use.

```yaml
- name: Check disk usage
  ansible.builtin.command: df -P /
  register: disk_result
  changed_when: false

- name: Display result
  ansible.builtin.debug:
    var: disk_result.stdout
```

### Q71. What is `ignore_errors`?

It allows a play to continue after a task failure. Use it sparingly. It should not conceal failures that make later tasks unsafe.

### Q72. What is `block`, `rescue`, and `always`?

They provide structured error handling.

```yaml
- name: Controlled application update
  block:
    - name: Stop application
      ansible.builtin.service:
        name: myapp
        state: stopped

    - name: Deploy release
      ansible.builtin.copy:
        src: files/myapp
        dest: /opt/myapp/myapp
        mode: "0755"

  rescue:
    - name: Report deployment failure
      ansible.builtin.debug:
        msg: "Deployment failed; execute the approved recovery procedure."

  always:
    - name: Record completion marker
      ansible.builtin.debug:
        msg: "Deployment block finished."
```

A rescue section does not automatically roll back changes. Recovery must be explicitly designed.

---

# 8. Variables, Facts, and Precedence

### Q73. What are Ansible variables?

Variables provide reusable values for hosts, groups, plays, roles, and tasks.

```yaml
app_name: payments
app_port: 8080
```

### Q74. Where can variables be defined?

Common sources include:

- Inventory variables.
- `group_vars` and `host_vars`.
- Play variables.
- Role defaults and vars.
- Task variables.
- Registered results.
- Facts.
- Extra variables (`-e`).
- Variables loaded from files.

### Q75. What is variable precedence?

Ansible has a defined variable precedence system. In general, extra variables supplied with `-e` have very high precedence. Role defaults have low precedence. Inventory, play, role, task, and other sources are resolved according to Ansible's precedence rules.

Do not rely on memory for complex precedence conflicts. Simplify variable ownership and inspect effective values.

### Q76. What is the difference between `vars` and `vars_files`?

`vars` defines variables directly in a play. `vars_files` loads variables from external YAML files.

```yaml
vars_files:
  - vars/common.yml
  - vars/environment.yml
```

### Q77. What is `include_vars`?

It loads variables from a file during task execution.

```yaml
- name: Load environment variables
  ansible.builtin.include_vars:
    file: vars/production.yml
```

### Q78. What are Ansible facts?

Facts are system information collected from managed nodes, such as OS distribution, architecture, memory, interfaces, addresses, and devices.

### Q79. How do you display facts?

```bash
ansible all -i inventory.ini -m ansible.builtin.setup
```

Limit fact collection:

```bash
ansible all -i inventory.ini -m ansible.builtin.setup \
  -a "filter=ansible_distribution*"
```

### Q80. What is fact caching?

Fact caching stores gathered facts so later runs can reuse them rather than gathering them every time. It can improve performance, but cached facts can become stale. Configure an appropriate cache backend and expiration policy.

### Q81. What is a registered variable versus a fact?

A registered variable stores the result of a task execution. A fact is system or custom information associated with a host, commonly gathered by the setup module or set with `set_fact`.

### Q82. What does `set_fact` do?

It creates host-level variables during play execution.

```yaml
- name: Calculate deployment directory
  ansible.builtin.set_fact:
    release_path: "/opt/releases/{{ release_version }}"
```

Use it thoughtfully because it can make data flow harder to trace.

### Q83. What is `cacheable` with `set_fact`?

It can mark a fact for persistence through the configured fact cache. Understand the precedence and persistence implications before using it.

---

# 9. Conditions, Loops, and Error Handling

### Q84. How do you use `when`?

```yaml
- name: Install Debian-specific package
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_facts.os_family == "Debian"
```

### Q85. How do you use multiple conditions?

```yaml
when:
  - ansible_facts.os_family == "RedHat"
  - ansible_facts.distribution_major_version | int >= 9
```

A list of conditions is evaluated as a logical AND.

### Q86. How do you use loops?

```yaml
- name: Install required packages
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - curl
    - vim
    - jq
```

### Q87. What is the difference between `loop` and `with_items`?

`loop` is the modern recommended syntax for most iteration use cases. Older `with_*` forms remain available for compatibility and specialized behavior.

### Q88. How do you loop over dictionaries?

```yaml
users:
  - name: deploy
    shell: /bin/bash
  - name: monitor
    shell: /usr/sbin/nologin

tasks:
  - name: Create users
    ansible.builtin.user:
      name: "{{ item.name }}"
      shell: "{{ item.shell }}"
      state: present
    loop: "{{ users }}"
```

### Q89. What is `until`?

It retries a task until a condition becomes true or the retry limit is reached.

```yaml
- name: Wait for application health
  ansible.builtin.uri:
    url: http://127.0.0.1:8080/health
    status_code: 200
  register: health_result
  until: health_result.status == 200
  retries: 12
  delay: 5
```

### Q90. What is `failed_when` versus `when`?

`when` decides whether a task should run. `failed_when` decides whether the result of a task should be treated as failure.

### Q91. How do you prevent a read-only command from reporting changed?

```yaml
- name: Read current hostname
  ansible.builtin.command: hostname
  register: hostname_result
  changed_when: false
```

### Q92. How do you stop execution when a condition is not met?

Use `ansible.builtin.fail`:

```yaml
- name: Validate target environment
  ansible.builtin.fail:
    msg: "This playbook is restricted to UAT."
  when: deployment_environment != "uat"
```

### Q93. What is `any_errors_fatal`?

It can stop a play across hosts when a fatal task error occurs, rather than allowing other hosts to continue. Use it where partial progress would be unsafe.

---

# 10. Templates and Jinja2

### Q94. What is a Jinja2 template?

A Jinja2 template is a text file containing variables, expressions, and control structures. Ansible renders it on the control node and transfers the resulting content to the managed node.

### Q95. What is the difference between `copy` and `template`?

- `copy` transfers a file without rendering Ansible variables.
- `template` renders Jinja2 expressions before transferring the resulting file.

### Q96. Show an NGINX template.

`templates/nginx.conf.j2`:

```nginx
server {
    listen {{ nginx_port }};
    server_name {{ server_name }};

    location / {
        proxy_pass http://{{ backend_host }}:{{ backend_port }};
    }
}
```

Task:

```yaml
- name: Deploy NGINX virtual host
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/application.conf
    owner: root
    group: root
    mode: "0644"
    validate: "nginx -t -c %s"
  notify: Reload NGINX
```

### Q97. What are Jinja2 filters?

Filters transform values. Examples:

```yaml
- name: Display normalized application name
  ansible.builtin.debug:
    msg: "{{ app_name | lower }}"

- name: Display default port
  ansible.builtin.debug:
    msg: "{{ app_port | default(8080) }}"
```

Common filters include `default`, `mandatory`, `lower`, `upper`, `join`, `map`, `selectattr`, `to_json`, and `to_yaml`.

### Q98. What is the `default` filter?

It provides a fallback when a variable is undefined or, depending on its second argument, false-like.

```yaml
nginx_port: "{{ custom_port | default(8080) }}"
```

### Q99. How do you validate a configuration before replacing the active file?

Use the `validate` parameter of modules such as `template` or `copy` when the target application provides a suitable validation command.

This helps prevent invalid configuration from replacing a working file. For more complex applications, add explicit backup and recovery steps.

---

# 11. Roles and Collections

### Q100. What is an Ansible role?

A role is a reusable directory structure that organizes automation content.

Typical layout:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── files/
    ├── handlers/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── tests/
    └── vars/
        └── main.yml
```

### Q101. Explain the role directories.

| Directory | Purpose |
|---|---|
| `defaults/` | Low-precedence default variables |
| `vars/` | Role variables with higher precedence |
| `tasks/` | Main task definitions |
| `handlers/` | Handlers |
| `templates/` | Jinja2 templates |
| `files/` | Static files |
| `meta/` | Role metadata and dependencies |
| `tests/` | Role test material |

### Q102. How do you create a role?

```bash
ansible-galaxy role init roles/nginx
```

### Q103. How do you call a role from a playbook?

```yaml
---
- name: Configure web tier
  hosts: web
  become: true
  roles:
    - nginx
```

### Q104. What is the difference between `include_role` and `import_role`?

`import_role` is a static import processed during playbook parsing. `include_role` is dynamic and processed during execution. This distinction affects conditionals, loops, and task visibility.

### Q105. What is a collection?

A collection is a distributable package of Ansible content. It can include modules, plugins, roles, and documentation.

Collection names use a namespace and collection name, for example:

```yaml
collections:
  - name: community.general
```

### Q106. What is Ansible Galaxy?

Ansible Galaxy is a platform and command-line ecosystem for discovering, downloading, and sharing roles and collections. In enterprise environments, use approved sources and review content before adoption.

### Q107. How do you install role dependencies?

Define them in `requirements.yml` and install:

```bash
ansible-galaxy role install -r requirements.yml
```

Keep dependencies version-controlled and pinned for reproducible builds.

---

# 12. Ansible Configuration and Project Structure

### Q108. What is `ansible.cfg`?

It is the Ansible configuration file. It can define inventory paths, remote user, privilege escalation defaults, forks, SSH behavior, roles paths, callbacks, and other settings.

### Q109. Where can Ansible configuration be located?

Ansible searches configuration locations in a defined order, including:

1. `ANSIBLE_CONFIG` environment variable.
2. `ansible.cfg` in the current directory.
3. User configuration.
4. System-wide configuration.

The first applicable configuration file is used. Check the actual selected file with:

```bash
ansible --version
```

### Q110. Show a project-level `ansible.cfg`.

```ini
[defaults]
inventory = ./inventories/uat/hosts.yml
roles_path = ./roles
host_key_checking = True
forks = 20
timeout = 30
retry_files_enabled = False
interpreter_python = auto_silent

[privilege_escalation]
become = False
become_method = sudo
become_user = root

[ssh_connection]
pipelining = True
```

Review each option against security requirements. Do not disable SSH host-key checking as a routine convenience in production.

### Q111. What is a recommended project structure?

```text
ansible-project/
├── ansible.cfg
├── README.md
├── requirements.yml
├── inventories/
│   ├── dev/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   ├── uat/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   └── prod/
│       ├── hosts.yml
│       └── group_vars/
├── playbooks/
│   ├── site.yml
│   ├── users.yml
│   ├── patching.yml
│   └── deploy.yml
├── roles/
│   ├── common/
│   ├── users/
│   ├── nginx/
│   └── monitoring/
├── files/
├── templates/
└── vars/
```

### Q112. Why should inventory and playbooks be separated?

It makes environment selection explicit and reduces accidental cross-environment execution. It also improves reuse, review, and access control.

### Q113. Should secrets be committed to Git?

No, not in plaintext. Use Ansible Vault or an approved external secrets manager. Even encrypted files should be governed by repository access controls and key-management policies.

---

# 13. SSH, Privilege Escalation, and Authentication

### Q114. How does Ansible authenticate to Linux servers?

Common methods include SSH keys, SSH agent forwarding, passwords, and enterprise identity integrations supported by the environment.

### Q115. How do you specify the SSH user?

Inventory:

```ini
[linux]
server01 ansible_user=automation
```

Or command line:

```bash
ansible-playbook -i inventory.ini site.yml -u automation
```

### Q116. How do you specify a private key?

```ini
[linux]
server01 ansible_user=automation ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
```

Protect private keys with restrictive filesystem permissions and an approved secrets process.

### Q117. What is privilege escalation?

Privilege escalation allows Ansible to execute tasks with a different user, commonly root through sudo.

```yaml
- name: Configure operating system
  hosts: linux
  become: true
  become_method: sudo
  become_user: root
  tasks:
    - name: Install package
      ansible.builtin.package:
        name: chrony
        state: present
```

### Q118. What is the difference between `-k` and `-K`?

- `-k` prompts for the SSH connection password.
- `-K` prompts for the become password.

### Q119. How do you troubleshoot SSH authentication failure?

On the control node:

```bash
ssh -vvv automation@server01
ansible server01 -i inventory.ini -m ansible.builtin.ping -vvvv
```

On the target, inspect:

```bash
sudo journalctl -u sshd --since "15 minutes ago"
sudo tail -n 100 /var/log/auth.log
sudo tail -n 100 /var/log/secure
```

The log location and service name depend on the OS.

### Q120. Why should you avoid using root SSH login?

Direct root SSH increases risk and reduces accountability. Prefer a dedicated automation account with tightly controlled sudo permissions and auditable access.

---

# 14. Files, Packages, Services, Users, and Linux Administration

### Q121. How do you create a directory?

```yaml
- name: Create application directory
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
    owner: myapp
    group: myapp
    mode: "0750"
```

### Q122. How do you create a user?

```yaml
- name: Create deployment user
  ansible.builtin.user:
    name: deploy
    shell: /bin/bash
    create_home: true
    state: present
```

### Q123. How do you manage a group?

```yaml
- name: Ensure application group exists
  ansible.builtin.group:
    name: appops
    state: present
```

### Q124. How do you manage packages across distributions?

Use `ansible.builtin.package` when the generic package interface is sufficient:

```yaml
- name: Install monitoring tools
  ansible.builtin.package:
    name:
      - curl
      - jq
    state: present
```

Use distribution-specific modules such as `apt` or `dnf` when specific package-manager options are needed.

### Q125. How do you manage a service?

```yaml
- name: Ensure chronyd is enabled and running
  ansible.builtin.service:
    name: chronyd
    state: started
    enabled: true
```

### Q126. How do you deploy a systemd unit?

```yaml
- name: Install application unit
  ansible.builtin.template:
    src: myapp.service.j2
    dest: /etc/systemd/system/myapp.service
    owner: root
    group: root
    mode: "0644"
  notify: Reload systemd and restart application

handlers:
  - name: Reload systemd and restart application
    block:
      - name: Reload systemd daemon
        ansible.builtin.systemd_service:
          daemon_reload: true
      - name: Restart application
        ansible.builtin.systemd_service:
          name: myapp
          state: restarted
```

If a handler block is not suitable for your Ansible version or style, use separate handlers and explicit notifications.

### Q127. How do you mount a filesystem?

Use `ansible.posix.mount` from the appropriate collection:

```yaml
- name: Ensure application filesystem is mounted
  ansible.posix.mount:
    path: /data
    src: /dev/mapper/vg_data-lv_data
    fstype: xfs
    opts: defaults
    state: mounted
```

Verify the device and filesystem before applying mount changes. Mount operations can affect production availability.

### Q128. How do you manage cron jobs?

```yaml
- name: Schedule log cleanup
  ansible.builtin.cron:
    name: "Application log cleanup"
    user: root
    minute: "15"
    hour: "2"
    job: "/usr/local/sbin/cleanup-app-logs"
    state: present
```

### Q129. How do you manage firewall rules?

Use a module appropriate for the firewall technology and OS, such as a supported firewalld or UFW module. Avoid ad-hoc firewall command sequences that can leave rules inconsistent.

### Q130. How do you manage sysctl parameters?

```yaml
- name: Configure maximum file descriptors
  ansible.posix.sysctl:
    name: fs.file-max
    value: "2097152"
    state: present
    reload: true
```

The required collection and OS support should be checked.

---

# 15. Idempotency and Safe Automation

### Q131. Why is idempotency important in production?

Playbooks are often run repeatedly, including during recovery and routine compliance checks. Idempotency prevents repeated execution from causing unnecessary changes, service restarts, duplicate users, or repeated data modifications.

### Q132. How do you make a command task idempotent?

Prefer a state-oriented module. If a command is unavoidable, use guards:

```yaml
- name: Create application marker once
  ansible.builtin.command:
    cmd: /usr/local/bin/initialize-app
    creates: /var/lib/myapp/initialized
```

`creates` skips the command if the path already exists.

### Q133. What is check mode?

Check mode (`--check`) attempts to predict changes without applying them.

```bash
ansible-playbook -i inventory.ini site.yml --check
```

Not all modules support check mode fully, and commands or external side effects may not be predictable. Treat it as a safety aid, not a perfect simulation.

### Q134. What is diff mode?

Diff mode displays differences for supported tasks, especially file/template operations.

```bash
ansible-playbook -i inventory.ini site.yml --diff
```

Avoid exposing secrets in diffs and logs.

### Q135. How do you protect production from accidental execution?

Use multiple controls:

- Separate production inventory and credentials.
- Restrict who can access production.
- Require code review and approval.
- Use `--limit` and explicit environment variables.
- Add preflight validation.
- Use staged rollouts with `serial`.
- Run check mode where meaningful.
- Back up critical configuration.
- Verify health before continuing.
- Keep a documented recovery procedure.

### Q136. Why is `state: latest` risky?

It may install a newer package version on a later run, changing production behavior unexpectedly. Prefer explicit versions or controlled patching windows where reproducibility is required.

---

# 16. Secrets Management with Ansible Vault

### Q137. What is Ansible Vault?

Ansible Vault encrypts sensitive data such as passwords, tokens, and private configuration values stored in files or variables.

### Q138. How do you create an encrypted file?

```bash
ansible-vault create group_vars/prod/vault.yml
```

### Q139. How do you encrypt an existing file?

```bash
ansible-vault encrypt group_vars/prod/secrets.yml
```

### Q140. How do you edit an encrypted file?

```bash
ansible-vault edit group_vars/prod/vault.yml
```

### Q141. How do you view an encrypted file?

```bash
ansible-vault view group_vars/prod/vault.yml
```

Use caution: viewing secrets can expose them in terminal recordings or logs.

### Q142. How do you run a playbook using Vault?

```bash
ansible-playbook -i inventories/prod/hosts.yml playbooks/site.yml --ask-vault-pass
```

Or use a protected vault password file:

```bash
ansible-playbook -i inventories/prod/hosts.yml playbooks/site.yml \
  --vault-password-file /secure/path/vault-pass
```

Protect the password file and avoid placing secrets directly in shell history.

### Q143. What is `no_log: true`?

It suppresses task output that could expose sensitive values.

```yaml
- name: Configure application credential
  ansible.builtin.template:
    src: credentials.conf.j2
    dest: /etc/myapp/credentials.conf
    mode: "0600"
  no_log: true
```

`no_log` does not replace proper secret storage, access control, or secure transport.

### Q144. What are Vault IDs?

Vault IDs allow multiple vault passwords or labels to be used, for example separating development and production encrypted data.

```bash
ansible-vault encrypt --vault-id prod@prompt group_vars/prod/vault.yml
ansible-playbook site.yml --vault-id prod@prompt
```

### Q145. Is Ansible Vault a complete enterprise secrets-management solution?

Not necessarily. It provides encryption for Ansible-managed secret content, but organizations may also require centralized secret rotation, dynamic credentials, audit trails, policy enforcement, short-lived tokens, and runtime retrieval. Integrate with an approved external secrets manager when those capabilities are required.

---

# 17. Dynamic Inventory and Cloud Automation

### Q146. What is a dynamic inventory plugin?

It is an inventory source that retrieves host information from an external system at runtime. Plugins are generally preferable to legacy custom inventory scripts when a supported plugin exists.

### Q147. What are common dynamic inventory sources?

Examples include cloud providers, virtualization platforms, container platforms, and CMDB systems. Availability depends on installed collections and credentials.

### Q148. How do you inspect a dynamic inventory?

```bash
ansible-inventory -i inventory.aws_ec2.yml --list
ansible-inventory -i inventory.aws_ec2.yml --graph
```

The example filename is illustrative; the plugin configuration and collection must be installed and configured.

### Q149. What are inventory host filters and groups?

Dynamic inventory plugins can filter returned resources and group them using metadata such as environment, role, region, or tags. This enables targeted automation without maintaining duplicate host lists.

### Q150. What security concerns apply to cloud inventory?

- Use least-privilege API identities.
- Avoid long-lived access keys where possible.
- Restrict inventory visibility.
- Protect credentials.
- Filter to approved accounts, projects, regions, and resource states.
- Audit inventory changes and automation runs.

---

# 18. Parallelism, Performance, and Delegation

### Q151. What are forks?

`forks` controls the maximum number of parallel worker processes used to execute tasks across hosts. The default is conservative; increasing it can improve speed but also increases load on the control node and targets.

```ini
[defaults]
forks = 30
```

### Q152. What does `serial` do?

It controls the number or percentage of hosts processed in each batch. It is a rollout control, not a replacement for forks.

### Q153. What is `throttle`?

`throttle` limits concurrent execution for a specific task or block, even when the play has more forks.

```yaml
- name: Run a sensitive operation with limited concurrency
  ansible.builtin.command: /usr/local/bin/sensitive-maintenance
  throttle: 2
```

### Q154. What is `delegate_to`?

It runs a task on a host other than the current inventory host.

```yaml
- name: Remove node from load balancer
  ansible.builtin.command:
    cmd: /usr/local/bin/lbctl disable {{ inventory_hostname }}
  delegate_to: loadbalancer01
```

Use the proper load-balancer API or module where available. Make the delegated operation safe and idempotent.

### Q155. What is `run_once`?

It runs a task once for the current batch rather than once per host.

```yaml
- name: Generate deployment identifier
  ansible.builtin.set_fact:
    deployment_id: "{{ lookup('pipe', 'date +%Y%m%d%H%M%S') }}"
  run_once: true
```

Understand how `run_once` interacts with `serial` and delegated tasks.

### Q156. What is asynchronous execution?

Ansible can start a long-running task asynchronously and poll for completion.

```yaml
- name: Run long maintenance operation
  ansible.builtin.command: /usr/local/bin/long-maintenance
  async: 1800
  poll: 15
```

With `poll: 0`, Ansible starts the task and continues without waiting; a later task can use `async_status` to check its result.

### Q157. How do you improve Ansible performance?

- Use an appropriate fork count.
- Avoid unnecessary fact gathering.
- Use fact caching where suitable.
- Use SSH pipelining after validating compatibility.
- Reduce unnecessary task count and remote command execution.
- Prefer efficient modules.
- Avoid repeatedly loading large inventories.
- Use appropriate execution strategies.
- Keep the control node adequately provisioned.
- Avoid excessive debug output.

---

# 19. Tags, Check Mode, Diff Mode, and Execution Control

### Q158. What are tags?

Tags allow selected tasks, blocks, plays, or roles to be executed or skipped.

```yaml
tasks:
  - name: Configure NGINX
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    tags:
      - nginx
      - configuration

  - name: Install monitoring agent
    ansible.builtin.package:
      name: node_exporter
      state: present
    tags:
      - monitoring
```

Run:

```bash
ansible-playbook site.yml --tags nginx
ansible-playbook site.yml --skip-tags monitoring
```

### Q159. What are special tags such as `always` and `never`?

`always` tasks are normally selected even when tags are used, subject to tag selection rules. `never` tasks are skipped unless explicitly selected. Use them carefully, especially for validation and safety checks.

### Q160. How do you list tasks?

```bash
ansible-playbook site.yml --list-tasks
```

### Q161. How do you list hosts?

```bash
ansible-playbook -i inventory.ini site.yml --list-hosts
```

### Q162. How do you start at a specific task?

```bash
ansible-playbook site.yml --start-at-task "Deploy application"
```

This is not a substitute for understanding task dependencies. Starting in the middle may omit required preparation.

### Q163. How do you limit execution to one group?

```bash
ansible-playbook -i inventory.ini site.yml --limit web
```

### Q164. What is a callback plugin?

A callback plugin changes or extends Ansible's output and event handling, for example improving console output or sending execution events to an external system.

---

# 20. Ansible for Docker and Kubernetes Operations

### Q165. How can Ansible manage Docker?

Ansible can install Docker Engine, configure daemon settings, manage users and services, deploy containers, and manage networks or images using supported modules and collections.

Use maintained modules from the appropriate collection and verify compatibility with the Docker API and installed Ansible version.

### Q166. Show an example of managing a container.

The following illustrates the module style; install and pin the required collection first:

```yaml
- name: Run application container
  community.docker.docker_container:
    name: myapp
    image: registry.example.com/myapp:1.2.3
    state: started
    restart_policy: unless-stopped
    published_ports:
      - "8080:8080"
```

### Q167. How can Ansible manage Kubernetes?

Ansible can interact with Kubernetes APIs using supported Kubernetes modules, commonly from `kubernetes.core`, and can also invoke `kubectl` when necessary.

Use a service account or kubeconfig with narrowly scoped RBAC permissions.

### Q168. Show an example of applying a Kubernetes manifest.

```yaml
- name: Apply Kubernetes application manifest
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Apply manifest
      kubernetes.core.k8s:
        state: present
        src: files/deployment.yml
        kubeconfig: "{{ kubeconfig_path }}"
        context: "{{ kube_context }}"
```

Install the required collection and Python dependencies. Validate the target context and namespace before applying production changes.

### Q169. Should Ansible replace Kubernetes controllers?

No. Kubernetes controllers continuously reconcile application state inside the cluster. Ansible is useful for provisioning, cluster bootstrap, configuration, orchestration, and higher-level operational workflows. It should not replace Kubernetes-native reconciliation for ordinary application lifecycle management.

### Q170. How can Ansible support a Kubernetes upgrade?

It can orchestrate prechecks, backups, node draining, control-plane and worker upgrade steps, service validation, and post-upgrade checks. The exact process must follow the Kubernetes distribution's supported upgrade procedure.

---

# 21. CI/CD and GitOps Integration

### Q171. How can Ansible be integrated with CI/CD?

A CI/CD pipeline can:

1. Check out the automation repository.
2. Install pinned Ansible and collection dependencies.
3. Run YAML and Ansible linting.
4. Run syntax checks.
5. Execute unit or role tests.
6. Run a check-mode or staging deployment.
7. Require approval for production.
8. Execute the production playbook.
9. Publish logs and artifacts.
10. Report deployment status.

### Q172. Show a generic pipeline example.

```yaml
stages:
  - validate
  - deploy

validate_ansible:
  stage: validate
  script:
    - ansible --version
    - ansible-playbook --syntax-check -i inventories/uat/hosts.yml playbooks/site.yml
    - ansible-lint playbooks/

deploy_uat:
  stage: deploy
  script:
    - ansible-playbook -i inventories/uat/hosts.yml playbooks/site.yml
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
```

This is an illustrative GitLab CI example. Configure protected variables, runner isolation, environment controls, and approvals for your organization.

### Q173. How should credentials be provided to a CI job?

Use protected and masked CI variables or an approved secret manager integration. Prefer short-lived credentials. Do not commit private keys or Vault passwords to the repository or print them in logs.

### Q174. How do you prevent a pipeline from deploying to production accidentally?

- Use protected branches and environments.
- Require manual approval.
- Use separate production credentials.
- Validate the selected inventory and environment.
- Require explicit deployment variables.
- Restrict production runner access.
- Add preflight checks.
- Log the commit, actor, target, and change reference.

### Q175. What is the relationship between Ansible and GitOps?

Git stores the desired automation definitions and provides review and audit history. Ansible can be triggered by a pipeline or automation controller. GitOps systems commonly use continuous reconciliation for application and infrastructure state; Ansible can complement them for tasks that are procedural or external to the reconciled platform.

---

# 22. Security and Enterprise Best Practices

### Q176. What are the most important Ansible security practices?

1. Use dedicated automation identities.
2. Apply least privilege.
3. Protect SSH keys and Vault passwords.
4. Use Ansible Vault or an approved secrets manager.
5. Keep host-key checking enabled.
6. Pin and review collections and roles.
7. Protect production inventories.
8. Avoid unsafe shell commands.
9. Use `no_log` for sensitive task output.
10. Keep control nodes patched.
11. Use code review and protected branches.
12. Audit automation execution.
13. Restrict CI runner permissions.
14. Test changes in lower environments first.

### Q177. Why should third-party roles be reviewed?

Roles can execute arbitrary operations on managed nodes. Review source code, dependencies, permissions, release history, and maintenance status before using them in production.

### Q178. What is least privilege in Ansible?

The automation account should have only the permissions required for its tasks. Avoid giving every automation identity unrestricted root access across the entire estate.

### Q179. How should SSH host-key checking be handled?

Keep it enabled and manage trusted host keys through a controlled process. Disabling it can expose automation to man-in-the-middle attacks.

### Q180. How do you protect sensitive task output?

Use Vault or a secret manager for storage, `no_log: true` for sensitive tasks, restrictive file permissions, protected CI logs, and access-controlled execution environments.

### Q181. What is supply-chain security for Ansible?

It includes controlling the source, integrity, version, provenance, and review of Ansible Core, Python dependencies, collections, roles, execution environments, and automation content.

### Q182. Why pin collection versions?

Version pinning improves reproducibility and prevents an unreviewed upstream update from changing production behavior.

---

# 23. Troubleshooting and Debugging

### Q183. Ansible cannot connect to a host. What do you check?

Check in this order:

1. DNS resolution.
2. Network route and firewall.
3. SSH port reachability.
4. SSH authentication.
5. Remote user and permissions.
6. Python availability.
7. Sudo/become configuration.
8. Inventory variables.
9. SSH proxy or bastion configuration.
10. Ansible logs and verbose output.

Commands:

```bash
getent hosts server01
nc -vz server01 22
ssh -vvv automation@server01
ansible server01 -i inventory.ini -m ansible.builtin.ping -vvvv
```

### Q184. What does `UNREACHABLE` mean?

Ansible could not establish or use the connection to the target. It is different from a task failure after a successful connection.

### Q185. What does `FAILED` mean?

A task executed but returned a failure according to module status, return code, or `failed_when`.

### Q186. Why does Ansible report “Missing sudo password”?

The remote account needs privilege escalation but Ansible was not given the required become password or passwordless sudo is not configured.

Try:

```bash
ansible-playbook site.yml -K
```

Or configure a controlled sudo policy for the automation account.

### Q187. Why does a task fail with “Python interpreter not found”?

The managed node may not have Python installed or Ansible may be selecting the wrong interpreter. Bootstrap Python using an approved method, or configure `ansible_python_interpreter` to the correct path.

### Q188. How do you select the Python interpreter?

```ini
[linux]
server01 ansible_python_interpreter=/usr/bin/python3
```

Use `auto` or `auto_silent` where appropriate and supported.

### Q189. Why does a playbook work manually but fail in CI?

Common reasons include:

- Different Ansible Core version.
- Different Python or collection versions.
- Missing SSH key or wrong permissions.
- Missing Vault credentials.
- Different working directory or `ansible.cfg`.
- Different environment variables.
- Network access restrictions.
- Different inventory.
- Missing known-host entries.
- CI user has different sudo permissions.

Compare the exact runtime environment and command line.

### Q190. How do you increase verbosity?

```bash
ansible-playbook site.yml -v
ansible-playbook site.yml -vv
ansible-playbook site.yml -vvv
ansible-playbook site.yml -vvvv
```

Higher verbosity can expose sensitive information. Protect logs.

### Q191. How do you inspect effective configuration?

```bash
ansible --version
ansible-config dump --only-changed
ansible-config list
```

### Q192. How do you inspect a module's documentation?

```bash
ansible-doc ansible.builtin.copy
ansible-doc ansible.builtin.template
ansible-doc ansible.builtin.service
```

### Q193. How do you troubleshoot variable values?

Use a temporary debug task:

```yaml
- name: Show selected variables
  ansible.builtin.debug:
    msg:
      - "Environment: {{ deployment_environment }}"
      - "Application port: {{ app_port }}"
```

Do not print secrets. Remove temporary debug tasks after troubleshooting.

### Q194. Why does a task always report changed?

Possible reasons:

- A command runs every time.
- The module cannot detect current state.
- The task changes a timestamp or generated file.
- A template has unstable content.
- File ownership or mode differs.
- A command is incorrectly marked as changed.

Use an appropriate module, inspect `--diff`, and define `changed_when` only when its logic is correct.

### Q195. Why is a handler not running?

Check:

- Did the notifying task actually report `changed`?
- Does the handler name match exactly?
- Is the handler defined in the correct play or role scope?
- Was it skipped due to an error or execution flow?
- Is the handler notification being flushed at the expected point?

### Q196. How do you troubleshoot slow playbooks?

Use `-vv`, callback timing output where configured, and task-level timing. Check network latency, forks, fact gathering, DNS, SSH connection reuse, slow package repositories, and long-running commands.

---

# 24. Backup, Recovery, and Disaster Recovery Automation

### Q197. How can Ansible automate backups?

It can orchestrate application-aware backup commands, filesystem snapshots, database backup tools, configuration exports, and transfers to approved backup systems.

Ansible itself is not a backup platform. It should coordinate validated backup tools and verify their results.

### Q198. What should a backup playbook include?

- Prechecks.
- Application consistency steps.
- Backup execution.
- Exit-code validation.
- Backup file validation.
- Checksums where appropriate.
- Transfer to protected storage.
- Retention enforcement.
- Logging and alerting.
- Restore testing.

### Q199. Why is restore testing important?

A successful backup job does not prove that the data can be restored. Periodic restore tests validate integrity, permissions, dependencies, recovery time, and operational procedures.

### Q200. How can Ansible support disaster recovery?

Ansible can rebuild standard server configuration, install packages, create users, deploy configuration, restore application services, and coordinate validation. Data recovery and application consistency must be handled by the relevant backup and recovery systems.

---

# 25. Senior / Expert-Level Questions

### Q201. How would you design Ansible for 1,000+ servers?

A robust design includes:

- Multiple inventories or dynamic inventory with clear environment boundaries.
- Reusable roles and collections.
- Standardized automation identities.
- Controlled concurrency and batching.
- Execution nodes sized for workload.
- Centralized logs and audit.
- Secrets integration.
- CI validation and promotion.
- Idempotent playbooks.
- A documented rollback and recovery process.
- Explicit ownership and maintenance of automation content.

For enterprise scale, evaluate Ansible Automation Platform or another supported execution architecture rather than relying on one unmanaged control node.

### Q202. How would you design a zero-downtime application deployment?

A typical workflow:

1. Validate the release artifact.
2. Check application and infrastructure health.
3. Select a small host batch.
4. Remove the batch from load balancing.
5. Deploy the new version.
6. Validate configuration and application health.
7. Re-add healthy nodes.
8. Continue to the next batch.
9. Stop immediately on failed validation.
10. Execute a defined rollback if required.

Use `serial`, `delegate_to`, health checks, and explicit failure conditions. Ensure the application supports mixed-version operation during rollout.

### Q203. How do you avoid configuration drift?

- Define the desired state in version control.
- Apply consistent roles.
- Run scheduled compliance checks.
- Use check mode where supported.
- Compare configuration changes.
- Alert on drift.
- Restrict manual changes.
- Document approved exceptions.

### Q204. How do you test Ansible roles?

Use multiple layers:

- YAML parsing and syntax checks.
- `ansible-lint`.
- Unit tests for custom filters/plugins.
- Molecule or another role-testing framework.
- Disposable virtual machines or containers where appropriate.
- Integration tests in a staging environment.
- Post-deployment verification.

### Q205. What is Molecule?

Molecule is a testing framework commonly used to develop and test Ansible roles. It supports lifecycle stages such as dependency installation, instance creation, convergence, verification, and cleanup, depending on the configured driver and version.

### Q206. How do you design reusable roles?

- Keep role scope focused.
- Put overridable values in `defaults`.
- Avoid hard-coded environment-specific values.
- Use clear variable names and document them.
- Use handlers for service reload/restart.
- Validate inputs.
- Keep tasks idempotent.
- Add tests.
- Pin dependencies.
- Avoid hidden side effects.

### Q207. How do you handle OS differences?

Use facts and variables to select the correct package names, service names, paths, and modules. Keep OS-specific logic isolated instead of scattering complex conditions throughout every task.

### Q208. What is the difference between `import_tasks` and `include_tasks`?

`import_tasks` is static and processed during parsing. `include_tasks` is dynamic and processed during execution. Dynamic inclusion is useful when the included file depends on runtime variables or loops.

### Q209. What is the difference between `import_playbook` and `include_tasks`?

`import_playbook` imports another playbook at the top level. `include_tasks` dynamically includes task files within a play.

### Q210. How do you prevent a deployment from continuing after a failed health check?

Use an explicit task with a meaningful failure condition. In a rolling deployment, ensure the failure stops later batches and that the recovery path is defined.

### Q211. How do you manage rolling OS patching?

A safe process includes prechecks, maintenance-window approval, workload drain or failover, repository validation, patch installation, reboot if required, service validation, monitoring checks, and controlled progression to the next batch.

### Q212. How would you integrate Ansible with a CMDB?

Use a supported inventory plugin or controlled API integration. Define the CMDB as an authoritative source, establish ownership for host metadata, handle stale records, and audit synchronization.

### Q213. How would you design auditability?

Record the Git commit, pipeline/job ID, operator identity, target inventory, limit, execution time, Ansible version, collection versions, result, and change/ticket reference. Protect logs and retain them according to policy.

### Q214. What is an execution environment?

An execution environment is a container image that packages Ansible execution dependencies, such as Ansible Core, Python libraries, collections, and supporting tools. It helps standardize automation runtime across control and execution nodes.

### Q215. Why use execution environments?

They improve reproducibility, dependency isolation, portability, and consistency between developer workstations, CI pipelines, and enterprise automation platforms.

---

# 26. Real-World Production Scenarios

Each scenario includes the operational symptoms, investigation steps, likely causes, a safe remediation approach, and verification. Commands and paths are examples; adapt them to the organization's OS, topology, and change-control process.

## Scenario 1: Ansible Cannot Connect to All Linux Servers

**Situation:** A playbook that worked yesterday now reports `UNREACHABLE` for many servers.

**Investigation:**

```bash
ansible all -i inventories/prod/hosts.yml -m ansible.builtin.ping -vvvv
getent hosts server01
nc -vz server01 22
ssh -vvv automation@server01
```

On the target:

```bash
sudo systemctl status sshd
sudo journalctl -u sshd --since "30 minutes ago"
```

**Possible causes:**

- SSH service stopped.
- Firewall or route changed.
- DNS points to the wrong address.
- SSH key changed or expired.
- Automation account locked.
- Bastion or proxy unavailable.
- Inventory contains stale addresses.

**Resolution:**

1. Identify whether the failure affects one host, one subnet, or all hosts.
2. Compare DNS and network reachability.
3. Test SSH outside Ansible.
4. Correct the underlying network or identity issue.
5. Re-run a limited connectivity test.
6. Run the playbook only after the target set is confirmed.

**Verification:**

```bash
ansible production -i inventories/prod/hosts.yml \
  -m ansible.builtin.ping
```

## Scenario 2: SSH Works Manually but Ansible Fails

**Situation:** An administrator can SSH to a server, but Ansible returns authentication or connection errors.

**Investigation:**

```bash
ansible server01 -i inventory.ini -m ansible.builtin.ping -vvvv
ansible --version
ansible-config dump --only-changed
```

Compare the interactive user's SSH identity with the identity used by the automation process.

**Possible causes:**

- Ansible runs under a different OS user.
- Different private key or SSH agent.
- Wrong inventory alias or port.
- Different SSH config file.
- Host-key checking failure.
- CI runner cannot access the key.
- ProxyJump configuration is missing.

**Resolution:** Make the automation execution environment use the intended key, user, SSH configuration, and known-host data. Do not solve this by disabling host-key verification.

## Scenario 3: Playbook Fails with a Sudo Password Error

**Situation:** Package installation fails with a message that a sudo password is required.

**Investigation:**

```bash
ssh automation@server01
sudo -n id
sudo -l -U automation
```

**Possible causes:**

- `become` is enabled but no become password is supplied.
- Sudo policy changed.
- Automation user is not in the expected group.
- Required command is not allowed by sudoers.

**Resolution options:**

- Use `--ask-become-pass` / `-K` for an interactive run.
- Configure a controlled passwordless sudo policy for the exact required commands, if approved.
- Supply credentials through the organization's protected automation credential mechanism.

**Verification:**

```bash
ansible server01 -i inventory.ini -b \
  -m ansible.builtin.command -a "id"
```

## Scenario 4: Package Installation Fails on Mixed Ubuntu and Rocky Linux

**Situation:** A common playbook uses `apt` and fails on Rocky Linux.

**Resolution:**

```yaml
- name: Install common packages
  hosts: linux
  become: true
  tasks:
    - name: Install packages using the platform package manager
      ansible.builtin.package:
        name:
          - curl
          - jq
        state: present
```

If package names differ, define them in OS-specific variables.

```yaml
# group_vars/debian.yml
common_packages:
  - curl
  - jq

# group_vars/redhat.yml
common_packages:
  - curl
  - jq
```

**Verification:**

```bash
ansible linux -i inventory.ini -m ansible.builtin.package \
  -a "name=curl state=present" -b
```

For production, test package names and repository availability on every supported OS release.

## Scenario 5: Every Playbook Run Reports Changes

**Situation:** A configuration playbook always reports `changed`, even when no intended configuration has changed.

**Investigation:**

```bash
ansible-playbook -i inventory.ini site.yml --check --diff
```

Inspect command tasks, templates, timestamps, file modes, and ownership.

**Likely causes:**

- A shell command always runs.
- A task uses `state: latest`.
- A template contains a changing timestamp.
- The expected file mode differs.
- The command has no idempotency guard.

**Resolution:** Replace commands with state-oriented modules. Use `creates`, `removes`, or accurate `changed_when` only when appropriate.

**Success criterion:** A second normal run should report no changes when the target state is already correct.

## Scenario 6: NGINX Configuration Is Deployed but Service Does Not Reload

**Situation:** The configuration file changes, but NGINX continues using the old configuration.

**Investigation:**

```bash
sudo nginx -t
sudo systemctl status nginx
sudo journalctl -u nginx -n 100 --no-pager
```

**Common causes:**

- Handler name mismatch.
- Template task did not report changed.
- Handler is not in the correct play/role.
- Configuration validation fails.
- Service reload is unsupported or fails.

**Resolution:**

```yaml
tasks:
  - name: Deploy NGINX configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      validate: "nginx -t -c %s"
    notify: Reload NGINX

handlers:
  - name: Reload NGINX
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

**Verification:**

```bash
sudo nginx -t
sudo systemctl is-active nginx
```

## Scenario 7: Production Deployment Must Be Performed Without Taking All Nodes Offline

**Situation:** A service runs on six web servers behind a load balancer. A new release must be deployed safely.

**Approach:**

1. Confirm all nodes are healthy.
2. Deploy one node at a time.
3. Drain the selected node from the load balancer.
4. Deploy the release.
5. Validate application health.
6. Return the node to service.
7. Continue only if validation passes.

Example structure:

```yaml
- name: Rolling application deployment
  hosts: web
  serial: 1
  become: true

  tasks:
    - name: Drain current node
      ansible.builtin.command:
        cmd: "/usr/local/bin/lbctl disable {{ inventory_hostname }}"
      delegate_to: loadbalancer01
      changed_when: true

    - name: Deploy application release
      ansible.builtin.copy:
        src: /srv/releases/myapp
        dest: /opt/myapp/myapp
        mode: "0755"

    - name: Check application health
      ansible.builtin.uri:
        url: "http://127.0.0.1:8080/health"
        status_code: 200
      register: app_health
      retries: 12
      delay: 5
      until: app_health.status == 200

    - name: Re-enable current node
      ansible.builtin.command:
        cmd: "/usr/local/bin/lbctl enable {{ inventory_hostname }}"
      delegate_to: loadbalancer01
      changed_when: true
```

**Important:** This is a workflow skeleton. Production implementation must handle failures between drain and re-enable, use idempotent load-balancer operations, and define an explicit recovery handler or separate recovery play.

## Scenario 8: A Playbook Accidentally Targets Production Instead of UAT

**Situation:** An operator intended to run a UAT playbook but selected the production inventory.

**Prevention:**

- Separate inventory directories.
- Use environment-specific credentials.
- Require explicit deployment environment.
- Validate inventory metadata before changes.
- Require production approval.
- Use `--limit` for narrow rollout.
- Print the target environment and host list before execution.

Example preflight:

```yaml
- name: Production safety check
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Reject unexpected environment
      ansible.builtin.fail:
        msg: "Production deployment requires explicit approval."
      when: deployment_environment != "prod"
```

A preflight check is only one control; enforce authorization in the CI/CD or automation platform as well.

## Scenario 9: Vault Decryption Fails in CI/CD

**Situation:** The pipeline works locally but fails with a Vault password or decryption error.

**Investigation:**

- Confirm the CI variable exists in the job.
- Confirm protected variables are available to the selected branch/tag.
- Check whether the file was encrypted with the expected Vault ID.
- Verify line endings and secret formatting.
- Confirm the job uses the intended Ansible version and command.

**Resolution:** Use the approved protected secret mechanism, pass the correct Vault ID, and never print the password in job logs.

Example:

```bash
ansible-playbook site.yml --vault-id prod@/run/secrets/ansible-vault-prod
```

The secret file must be mounted securely and readable only by the job identity.

## Scenario 10: A Role Works on One Distribution but Fails on Another

**Situation:** A role configures Ubuntu correctly but fails on Rocky Linux because service names, package names, or paths differ.

**Resolution approach:**

1. Gather facts.
2. Identify OS family and release.
3. Define platform-specific defaults.
4. Use distribution-specific task files only where required.
5. Keep common behavior shared.
6. Test each supported OS in CI.

Example:

```yaml
- name: Load OS-specific tasks
  ansible.builtin.include_tasks: "{{ ansible_facts.os_family | lower }}.yml"
```

Use a controlled mapping rather than assuming every OS family has a matching task filename.

## Scenario 11: Ansible Playbook Is Very Slow Across 500 Servers

**Investigation:**

```bash
ansible-playbook site.yml -vv
ansible-config dump --only-changed
```

Check task duration, DNS, SSH latency, package repository response, fact gathering, forks, and control-node resource usage.

**Improvements:**

- Set a tested fork count.
- Use fact caching if appropriate.
- Disable fact gathering for plays that do not need it.
- Use `serial` for safe rollouts, not as a performance shortcut.
- Avoid unnecessary shell commands.
- Use execution nodes or a supported automation platform for scale.
- Avoid overwhelming package repositories or shared services.

## Scenario 12: Ansible Reports Python Interpreter Errors on a New Server

**Situation:** A newly provisioned minimal Linux image does not have Python installed.

**Approach:**

1. Confirm OS and image build requirements.
2. Use a documented bootstrap process.
3. Install Python using the OS package manager or provisioning mechanism.
4. Configure the interpreter path.
5. Re-run the normal automation.

For some environments, `raw` can be used for bootstrap because it does not require Python on the target:

```yaml
- name: Bootstrap Python on a minimal host
  hosts: new_linux
  gather_facts: false
  tasks:
    - name: Install Python on Debian-family hosts
      ansible.builtin.raw: |
        test -x /usr/bin/python3 || (
          apt-get update &&
          apt-get install -y python3
        )
      when: bootstrap_debian | default(false)
```

This is an illustrative bootstrap task. Adapt it to the target distribution, package manager, privilege model, and approved image process.

## Scenario 13: A Configuration Change Breaks an Application

**Situation:** Ansible deploys a new configuration, after which the application fails to start.

**Prevention and response:**

- Validate configuration before replacement.
- Keep a timestamped backup or immutable previous release.
- Deploy to one canary host first.
- Run service and endpoint checks.
- Stop rollout on first failure.
- Restore the previous known-good configuration.
- Verify the application and dependent services.

Do not assume Ansible automatically rolls back a failed task.

## Scenario 14: A Host Is Replaced and Its SSH Host Key Changes

**Situation:** A rebuilt server uses the same hostname/IP but a new SSH host key. Ansible refuses the connection.

**Investigation:**

```bash
ssh-keygen -F server01
ssh -vvv automation@server01
```

**Resolution:** Verify the new host identity through a trusted provisioning or configuration-management process, then update the managed known-host data. Do not blindly remove host keys and accept any replacement.

## Scenario 15: A Rolling Patch Operation Reboots Too Many Servers

**Situation:** An OS patch playbook reboots multiple nodes at once, affecting service availability.

**Prevention:**

```yaml
- name: Controlled operating-system maintenance
  hosts: linux
  serial: 1
  become: true
  tasks:
    - name: Apply approved package updates
      ansible.builtin.package:
        name: "*"
        state: latest
      when: patch_window_approved | bool
```

This example only illustrates batching and is not a complete patching workflow. Add repository/version controls, maintenance approval, workload drain, reboot detection, service checks, and recovery logic. Avoid unreviewed `latest` behavior in production.

## Scenario 16: A Task Succeeds on the Control Node but Does Not Change the Remote Host

**Situation:** A file or command operation appears successful, but the expected target state is absent.

**Investigation:**

- Confirm the module is not delegated to localhost.
- Check `delegate_to`, `local_action`, and connection variables.
- Confirm the `copy` source is on the control node and the destination is on the target.
- Inspect task output and effective inventory.
- Verify the actual target hostname.

Useful commands:

```bash
ansible-inventory -i inventory.ini --host server01
ansible-playbook site.yml -vvvv
```

## Scenario 17: Dynamic Inventory Returns No Hosts

**Situation:** Ansible executes a play with zero hosts even though cloud instances exist.

**Investigation:**

```bash
ansible-inventory -i cloud_inventory.yml --list -vvvv
ansible-inventory -i cloud_inventory.yml --graph
```

Check:

- Required collection installed.
- Plugin configuration syntax.
- API credentials and permissions.
- Account/project/region selection.
- Filters and resource tags.
- Network access to the API.
- Plugin cache freshness.

Fix the source or filters, then verify the host count before running a change playbook.

## Scenario 18: A Kubernetes Automation Playbook Applies to the Wrong Cluster

**Situation:** A playbook uses a kubeconfig whose current context points to another cluster.

**Prevention:**

```bash
kubectl config current-context
kubectl config get-contexts
kubectl cluster-info
```

Pass the intended context explicitly:

```yaml
- name: Apply to the approved cluster
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Apply Kubernetes manifest
      kubernetes.core.k8s:
        state: present
        src: files/app.yml
        kubeconfig: "{{ kubeconfig_path }}"
        context: "{{ approved_kube_context }}"
```

Validate cluster identity, namespace, and credentials before production changes.

---

# 27. Best Practices and Operational Standards

## Playbook design

- Use descriptive task and handler names.
- Prefer built-in modules over shell commands.
- Make tasks idempotent.
- Keep plays and roles focused.
- Validate inputs and assumptions.
- Avoid unnecessary fact gathering.
- Use handlers for service reloads and restarts.
- Separate common logic from environment-specific values.
- Use `serial` for controlled production rollouts.

## Repository design

- Store playbooks, roles, inventories, and requirements in version control.
- Separate development, UAT, and production inventories.
- Keep secrets encrypted or externally managed.
- Pin collection and role dependencies.
- Require code review.
- Document execution commands and rollback procedures.

## Production execution

- Confirm target hosts before execution.
- Use least-privilege credentials.
- Use check mode and diff mode where supported.
- Require approval for production.
- Start with a canary or small batch.
- Verify application health after changes.
- Keep an explicit recovery path.
- Record the change request and Git commit.

## Security

- Protect SSH private keys.
- Keep host-key checking enabled.
- Do not expose secrets in debug output.
- Use `no_log` for sensitive tasks.
- Review external roles and collections.
- Keep the control node and execution environment patched.
- Restrict who can run production automation.

---

# 28. Troubleshooting Commands and Quick Reference

## Version and configuration

```bash
ansible --version
ansible-config dump --only-changed
ansible-config list
ansible-doc ansible.builtin.copy
```

## Inventory

```bash
ansible-inventory -i inventory.ini --list
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --host server01
```

## Connectivity

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible all -i inventory.ini -m ansible.builtin.ping -vvvv
ssh -vvv automation@server01
```

## Playbook validation and execution

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible-playbook -i inventory.ini site.yml --list-tasks
ansible-playbook -i inventory.ini site.yml --check
ansible-playbook -i inventory.ini site.yml --diff
ansible-playbook -i inventory.ini site.yml -vvv
```

## Limit and tags

```bash
ansible-playbook -i inventory.ini site.yml --limit web01
ansible-playbook -i inventory.ini site.yml --tags nginx
ansible-playbook -i inventory.ini site.yml --skip-tags monitoring
ansible-playbook -i inventory.ini site.yml --start-at-task "Install NGINX"
```

## Privilege escalation and Vault

```bash
ansible-playbook site.yml -b -K
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-vault view secrets.yml
ansible-vault encrypt secrets.yml
ansible-vault decrypt secrets.yml
ansible-vault rekey secrets.yml
```

## Collections and roles

```bash
ansible-galaxy collection list
ansible-galaxy collection install -r collections/requirements.yml
ansible-galaxy role list
ansible-galaxy role install -r requirements.yml
ansible-galaxy role init roles/myrole
```

## Linux-side checks

```bash
hostnamectl
uptime
free -h
df -h
lsblk
ip address
ip route
ss -tulpn
systemctl --failed
journalctl -p err -b
```

---

# 29. Interview Checklist and Answering Framework

## Core knowledge checklist

- [ ] Explain Ansible architecture and agentless execution.
- [ ] Explain inventory, groups, host variables, and dynamic inventory.
- [ ] Write and execute a playbook.
- [ ] Explain modules, plugins, roles, and collections.
- [ ] Explain facts, registered variables, and precedence.
- [ ] Use conditions, loops, handlers, and error handling.
- [ ] Create Jinja2 templates.
- [ ] Explain idempotency and check mode.
- [ ] Use Ansible Vault safely.
- [ ] Configure SSH and privilege escalation.
- [ ] Troubleshoot unreachable hosts and failed tasks.
- [ ] Integrate Ansible with CI/CD.
- [ ] Design safe rolling deployments and patching.
- [ ] Explain security, auditability, and least privilege.
- [ ] Explain testing and execution environments.

## Practical tasks to rehearse

1. Build an inventory for development, UAT, and production.
2. Write a playbook that creates users and groups.
3. Install and configure NGINX on Ubuntu and Rocky Linux.
4. Deploy a Jinja2 configuration and reload a service only when changed.
5. Create a reusable role.
6. Encrypt environment-specific secrets with Ansible Vault.
7. Execute a playbook against a single host using `--limit`.
8. Run syntax check, lint, check mode, and diff mode.
9. Build a rolling deployment with health validation.
10. Troubleshoot SSH, sudo, Python, and package-manager failures.
11. Create a CI pipeline that validates automation before deployment.
12. Explain how to recover from a partially completed production run.

## How to answer senior-level scenario questions

Use this structure:

1. **Clarify the impact:** Which systems, users, and services are affected?
2. **Establish scope:** One host, one group, one environment, or the entire estate?
3. **Protect availability:** Stop unsafe rollout and prevent additional changes.
4. **Gather evidence:** Inventory, logs, task results, versions, and connectivity.
5. **Identify the root cause:** Distinguish symptoms from the underlying failure.
6. **Choose a controlled remediation:** Prefer the smallest safe change.
7. **Validate:** Confirm host, service, application, and monitoring health.
8. **Recover if necessary:** Use a documented rollback or restore process.
9. **Prevent recurrence:** Add tests, validation, monitoring, and documentation.
10. **Audit:** Record the change, operator, target, commit, and outcome.

## Final interview advice

A strong Ansible engineer should be able to do more than write YAML. They should understand Linux operations, SSH, sudo, package management, systemd, networking, DNS, storage, security, CI/CD, and production change management.

In senior interviews, explain not only **which module** you would use, but also:

- Why it is safer than a shell command.
- How it remains idempotent.
- How it behaves on a second run.
- How you limit production impact.
- How you validate success.
- What happens if a task fails halfway through.
- How you recover and prevent recurrence.

---

**End of Ansible DevOps Interview Guide**
