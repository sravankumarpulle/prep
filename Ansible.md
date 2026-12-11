# Ansible Interview Questions and Answers: VMware, Web Apps, and Secrets

Short, natural answers for DevOps / SRE interviews, followed by a practical VMware automation example.

## 1. What is configuration management?

**Interview answer:** Configuration management means maintaining servers and applications in a consistent, desired state. Instead of manually installing packages, editing configuration files, and restarting services on every VM, I define the desired configuration in code and apply it repeatedly. It reduces configuration drift and manual errors.

**Types / approaches:**

| Approach | Meaning | Example |
|---|---|---|
| Declarative | Describe the desired state | Ansible `apt: name=nginx state=present` |
| Imperative | Specify exact commands or steps | `shell: systemctl restart nginx` |
| Push-based | Controller connects to targets | Ansible over SSH/WinRM |
| Pull-based | Agent retrieves and applies policy | Puppet agent or Chef client |
| Agentless | No dedicated agent required on target | Ansible with SSH/WinRM |
| Agent-based | Agent runs on managed host | Puppet, Chef |

**Q: Is Ansible declarative or imperative?**  
**Answer:** Mostly declarative when using idempotent modules, but it can also execute imperative commands through `command` or `shell`.

**Q: Ansible vs Terraform?**  
**Answer:** Terraform mainly provisions infrastructure, while Ansible configures operating systems and applications. In VMware, I can use Terraform or VMware APIs to create VMs and Ansible to install web servers, deploy applications, and manage services. Ansible can also manage VMware resources through collections.

## 2. Core Ansible concepts

**Q: What is Ansible?**  
**Answer:** Ansible is an automation tool for configuration management, application deployment, and orchestration. It normally connects to Linux using SSH and Windows using WinRM or PSRP, without installing a dedicated Ansible agent.

**Q: What are the main components?**
- **Control node:** Where `ansible-playbook` runs, typically a Linux automation runner.
- **Managed nodes:** Linux or Windows servers being configured.
- **Inventory:** List of hosts and groups; can be static or dynamic.
- **Playbook:** YAML file containing plays and tasks.
- **Modules:** Units of work such as `apt`, `dnf`, `template`, `service`, `copy`, `uri`.
- **Roles:** Reusable directory structure for tasks, handlers, templates, variables, and defaults.
- **Handlers:** Run when notified by a changed task, often for service restarts.
- **Collections:** Packages of modules, roles, and plugins, such as `community.vmware`.
- **Facts:** Discovered host information such as OS, IP, and interfaces.
- **Ansible Vault:** Encrypts Ansible variables/files; distinct from HashiCorp Vault.

**Q: What is idempotency?**  
**Answer:** Running the same playbook multiple times should not make unnecessary changes once the target is in the desired state. Modules like `apt`, `template`, and `service` are generally idempotent when used correctly. Raw shell commands may not be.

**Q: What is a handler?**  
**Answer:** A handler executes only when a task reports a change and notifies it. For example, restart NGINX only when its configuration changes.

**Q: What is inventory?**  
**Answer:** Inventory groups managed servers, such as `web`, `app`, and `db`. Static inventory is good for small environments; VMware dynamic inventory is useful when VMs change frequently.

**Q: What are variable precedence and group_vars?**  
**Answer:** Ansible supports defaults, inventory variables, play variables, and extra vars, among others. More specific/higher-precedence sources override lower ones. I keep environment settings in `group_vars` and avoid storing secrets in plaintext.

## 3. VMware scenario: Several web applications run on VMs. How would you automate them?

**Interview answer:** First, I inventory the VMs from vCenter, group them by application and environment, and confirm OS access and change windows. Then I create reusable Ansible roles to install NGINX or the application runtime, deploy versioned artifacts, render configuration templates, configure systemd services, and perform health checks. I run the playbooks from an approved CI/CD runner or Ansible Automation Platform, retrieve secrets from Azure Key Vault or HashiCorp Vault at runtime, and use rolling batches with rollback and monitoring.

**Example architecture:**

```text
Git repository -> CI/CD / Ansible runner
                        |
                        +-> vCenter inventory API (VM discovery)
                        +-> Azure Key Vault OR HashiCorp Vault (runtime secrets)
                        |
                        +-> SSH -> Web VM 1 -> NGINX + web app
                        +-> SSH -> Web VM 2 -> NGINX + web app
                        +-> SSH -> Web VM 3 -> NGINX + web app

Users -> Load balancer -> healthy web VMs
```

**Practical workflow:**
1. Discover VMs using vCenter inventory or an approved static inventory.
2. Validate DNS, firewall, SSH/WinRM, sudo permissions, and maintenance windows.
3. Fetch secret values at runtime on the controller with a workload identity or short-lived credential.
4. Configure packages, users, directories, runtime, firewall, and service using Ansible roles.
5. Deploy immutable/versioned application artifacts and templated configs.
6. Use `serial: 1` or small batches to avoid taking all VMs offline.
7. Drain the target VM from the load balancer using its supported API before changes; restore it only after health checks.
8. Validate HTTP endpoints and monitoring; roll back the artifact/config if unhealthy.
9. Publish execution logs without secrets, update the change ticket, and keep desired state in Git.

> **Important:** Ansible `serial` alone does not drain a VM from a load balancer. Integrate explicit drain/enable tasks with the actual load balancer API or orchestration workflow.

### Sample project structure

```text
ansible-vmware-webapps/
  ansible.cfg
  inventory.ini
  group_vars/
    web.yml
  site.yml
  roles/
    webapp/
      tasks/main.yml
      handlers/main.yml
      templates/webapp.conf.j2
```

### inventory.ini (static example)

```ini
[web]
web01.example.internal ansible_user=automation
web02.example.internal ansible_user=automation
web03.example.internal ansible_user=automation

[web:vars]
ansible_connection=ssh
ansible_become=true
```

### group_vars/web.yml

```yaml
app_name: portal
app_port: 8080
app_version: "1.4.2"
app_artifact_url: "https://artifacts.example.internal/portal/1.4.2/portal.jar"
app_artifact_checksum: "sha256:REPLACE_WITH_REAL_SHA256"
```

### site.yml

```yaml
---
- name: Rolling web app configuration on VMware VMs
  hosts: web
  become: true
  serial: 1
  gather_facts: true
  roles:
    - webapp
```

### roles/webapp/tasks/main.yml

```yaml
---
- name: Install Java and NGINX (Ubuntu example)
  ansible.builtin.apt:
    name:
      - openjdk-21-jre-headless
      - nginx
    state: present
    update_cache: true

- name: Create app directory
  ansible.builtin.file:
    path: /opt/portal
    state: directory
    owner: root
    group: root
    mode: '0755'

- name: Download pinned application artifact
  ansible.builtin.get_url:
    url: "{{ app_artifact_url }}"
    dest: "/opt/portal/portal-{{ app_version }}.jar"
    checksum: "{{ app_artifact_checksum }}"
    owner: root
    group: root
    mode: '0644'
  notify: Restart portal

- name: Install NGINX reverse proxy configuration
  ansible.builtin.template:
    src: webapp.conf.j2
    dest: /etc/nginx/sites-available/portal
    owner: root
    group: root
    mode: '0644'
  notify: Reload nginx

- name: Enable NGINX site
  ansible.builtin.file:
    src: /etc/nginx/sites-available/portal
    dest: /etc/nginx/sites-enabled/portal
    state: link
  notify: Reload nginx

- name: Configure systemd application service
  ansible.builtin.copy:
    dest: /etc/systemd/system/portal.service
    mode: '0644'
    content: |
      [Unit]
      Description=Portal web application
      After=network.target
      [Service]
      User=www-data
      WorkingDirectory=/opt/portal
      ExecStart=/usr/bin/java -jar /opt/portal/portal-{{ app_version }}.jar
      Restart=on-failure
      [Install]
      WantedBy=multi-user.target
  notify: Restart portal

- name: Ensure portal service is running
  ansible.builtin.systemd_service:
    name: portal
    enabled: true
    state: started
    daemon_reload: true

- name: Ensure NGINX is running
  ansible.builtin.service:
    name: nginx
    enabled: true
    state: started

- name: Apply pending restarts before validation
  ansible.builtin.meta: flush_handlers

- name: Verify local application health
  ansible.builtin.uri:
    url: "http://127.0.0.1:{{ app_port }}/health"
    status_code: 200
  register: health
  retries: 10
  delay: 5
  until: health.status == 200
```

### roles/webapp/handlers/main.yml

```yaml
---
- name: Restart portal
  ansible.builtin.systemd_service:
    name: portal
    state: restarted
    daemon_reload: true

- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

### roles/webapp/templates/webapp.conf.j2

```nginx
server {
    listen 80;
    server_name _;
    location / {
        proxy_pass http://127.0.0.1:{{ app_port }};
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> This is an illustrative Ubuntu/Java deployment. Before production, add a dedicated least-privilege app user, TLS or trusted load balancer termination, artifact authentication, validated NGINX reloads, load balancer drain/re-enable, and automated rollback. Replace placeholder artifact URL and checksum. Existing applications may use Tomcat, IIS, Node.js, or .NET instead.

### Commands

```bash
ansible --version
ansible-inventory -i inventory.ini --graph
ansible web -i inventory.ini -m ping
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-playbook -i inventory.ini site.yml --limit web01.example.internal
ansible-playbook -i inventory.ini site.yml
```

> `--check` is a dry-run estimate, not a guarantee: some tasks/modules cannot fully simulate changes. Protect sensitive values from `--diff` output.

## 4. Dynamic VMware inventory

**Q: How do you discover VMs automatically?**  
**Answer:** I use the VMware inventory plugin to query vCenter, select VMs using tags or metadata, and group them by application and environment. That removes the need to maintain host IPs manually.

**Conceptual inventory configuration (verify plugin and filter keys for your installed collection):**

```yaml
# inventory.vmware.yml
plugin: vmware.vmware.vms
hostname: vcenter.example.internal
username: "{{ lookup('env', 'VMWARE_USER') }}"
password: "{{ lookup('env', 'VMWARE_PASSWORD') }}"
validate_certs: true
```

```bash
ansible-galaxy collection install vmware.vmware
ansible-inventory -i inventory.vmware.yml --graph
```

**Production considerations:** Use a dedicated read-only vCenter account for inventory, trusted CA certificates, environment/tag filters, and correct guest DNS/IP selection. The plugin requires compatible collection versions and dependencies. Do not disable certificate validation to work around trust problems.

## 5. Azure Key Vault integration with Ansible

**Q: How do you integrate Azure Key Vault?**  
**Answer:** I authenticate the Ansible runner to Azure using managed identity or workload identity, grant only secret-read permissions, and retrieve the secret at runtime. I mark tasks with `no_log: true` and avoid committing passwords to Git or printing them in CI logs.

**Prerequisites:** Azure Key Vault, an identity for the runner, secret-read authorization through the vault's RBAC/access-policy model, and the required Azure SDK/Ansible lookup dependencies. A VMware VM does not automatically have Azure managed identity; use a trusted Azure-hosted runner or an approved federated identity approach.

**Illustrative Azure CLI retrieval on a trusted Azure-authenticated controller:**

```bash
# On a runner that supports Azure managed identity:
az login --identity
# Test secret access without printing the value:
az keyvault secret show --vault-name YOUR-VAULT --name portal-db-password --query id -o tsv
```

**Ansible example using the Azure CLI on the controller:**

```yaml
---
- name: Get application secret securely
  hosts: web
  gather_facts: false
  vars:
    vault_name: YOUR-VAULT
  tasks:
    - name: Read secret from Azure Key Vault on controller
      ansible.builtin.command:
        argv:
          - az
          - keyvault
          - secret
          - show
          - --vault-name
          - "{{ vault_name }}"
          - --name
          - portal-db-password
          - --query
          - value
          - -o
          - tsv
      delegate_to: localhost
      run_once: true
      register: secret_result
      changed_when: false
      no_log: true

    - name: Use secret in a protected task
      ansible.builtin.debug:
        msg: "Secret retrieved successfully (value not displayed)"
      when: secret_result.stdout | length > 0
```

> For real deployment, pass the retrieved secret only into a task that needs it (for example a protected configuration template or service credential integration), set `no_log: true` on all tasks handling it, and restrict target file permissions. A secret fetched once with `run_once` is registered for the play's hosts in normal linear execution; test carefully with `serial` and alternate strategies. Prefer app-native secret retrieval or short-lived credentials when possible.

## 6. HashiCorp Vault integration with Ansible

**Q: How do you integrate HashiCorp Vault?**  
**Answer:** I use a short-lived Vault token obtained through an approved authentication method such as AppRole, JWT/OIDC, or Kubernetes auth. Ansible reads secrets using the `community.hashi_vault` collection, and the Vault policy permits access only to required paths. Dynamic database credentials are preferable when supported.

**Prerequisites:** Vault reachable from controller, TLS trust, least-privilege policy, auth configured, KV v2 engine, and `community.hashi_vault` collection with its Python dependencies.

```bash
ansible-galaxy collection install community.hashi_vault
```

**Example: KV v2 lookup, token provided securely to the runner:**

```yaml
---
- name: Read secret from HashiCorp Vault
  hosts: web
  gather_facts: false
  vars:
    vault_addr: https://vault.example.internal:8200
  tasks:
    - name: Read password on controller
      ansible.builtin.set_fact:
        db_password: >-
          {{ lookup('community.hashi_vault.vault_kv2_get',
                    'portal/db',
                    engine_mount_point='secret',
                    url=vault_addr,
                    token=lookup('env', 'VAULT_TOKEN'))
             .secret.password }}
      no_log: true

    - name: Confirm retrieval without exposing secret
      ansible.builtin.debug:
        msg: "Vault secret available for protected application configuration"
      when: db_password | length > 0
```

**How it works:** For KV v2 mount `secret`, path `portal/db` contains a field named `password`. The Vault token must be injected securely into the runner, never hardcoded or committed. Use Vault Agent or workload identity when appropriate; rotate/revoke credentials and audit access.

**Q: Ansible Vault vs HashiCorp Vault vs Azure Key Vault?**

| Tool | Purpose | Best use |
|---|---|---|
| Ansible Vault | Encrypts files/variables stored with automation code | Encrypted inventory variables and small static secrets |
| HashiCorp Vault | Central secret manager with policies, auth, audit, dynamic secrets | Multi-cloud/on-prem credentials and short-lived database access |
| Azure Key Vault | Azure-managed secrets, keys, and certificates | Azure-integrated secrets and certificate management |

## 7. Secret-management best practices

- Never store passwords or Vault tokens in plaintext inventory, Git, command history, or pipeline logs.
- Prefer OIDC/federation, managed identity, or short-lived Vault authentication over long-lived static credentials.
- Use least-privilege RBAC/policies; separate dev/test/prod identities and secret paths.
- Set `no_log: true` on secret retrieval and any consuming tasks; avoid `debug` of secrets and unsafe diff output.
- Ensure TLS validation for vCenter, Vault, and artifact repositories.
- Use restrictive file permissions (`0600` where suitable), avoid command-line password arguments, and remove temporary files.
- Rotate credentials and test app reload/restart behavior after rotation.
- Do not confuse **Ansible Vault** encryption with a centralized secrets service.

## 8. Scenario-based interview questions

**Q: What if one VM fails during deployment?**  
**Answer:** I stop the rollout, inspect the failed task and application logs, keep the node drained, and roll back its artifact/configuration. I proceed only after health checks pass. With `serial: 1`, unaffected VMs remain available if the load balancer is configured correctly.

**Q: How do you prevent downtime?**  
**Answer:** I deploy in small batches, drain each VM from the load balancer, wait for in-flight traffic, deploy and validate health, then add it back. I also maintain enough healthy capacity throughout.

**Q: How do you handle multiple environments?**  
**Answer:** I reuse the same role with separate inventories and `group_vars` for dev, test, and prod. Secrets and approvals are isolated by environment.

**Q: How do you handle Windows VMs?**  
**Answer:** I use WinRM or PSRP with approved authentication and `ansible.windows` modules to manage IIS, Windows services, files, and application deployments.

**Q: How do you detect configuration drift?**  
**Answer:** I schedule safe Ansible checks or compliance scans, compare results with the Git-defined baseline, and remediate through an approved change workflow.

**Q: What if a secret rotates?**  
**Answer:** I rerun the playbook or use an application-side secret retrieval mechanism, update the service configuration safely, restart or reload only what is needed, and verify application health. A new secret value in Vault does not automatically restart a VM application.

**Q: How do you troubleshoot an Ansible failure?**  
**Answer:** I check SSH/WinRM connectivity, DNS, credentials, privilege escalation, inventory variables, module dependencies, task output, and target logs. I rerun against one host with `--limit` after fixing the cause.

**Q: How do you keep Ansible automation secure?**  
**Answer:** I use dedicated runner identities, scoped sudo permissions, trusted certificates, secret managers, reviewed playbooks, pinned dependencies, and audit logs. I never print secrets.

## 9. Useful commands

```bash
ansible --version
ansible-config dump --only-changed
ansible-inventory -i inventory.ini --list
ansible web -i inventory.ini -m ping
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check
ansible-playbook -i inventory.ini site.yml --limit web01.example.internal
ansible-playbook -i inventory.ini site.yml --tags deploy
ansible-galaxy collection list
ansible-vault encrypt group_vars/prod-secrets.yml
ansible-vault edit group_vars/prod-secrets.yml
```

## 10. 45-second answer to tell the interviewer

> In a VMware environment with multiple web application VMs, I would use Ansible for configuration management and application deployment. I would discover the VMs from vCenter, organize them by environment, and build reusable roles for package installation, NGINX or runtime configuration, application deployment, and systemd services. I would retrieve passwords from Azure Key Vault or HashiCorp Vault at runtime instead of storing them in Git. For production, I would deploy one VM at a time, drain traffic through the load balancer, perform health checks, and roll back if needed. This keeps the environment consistent, secure, and repeatable.

**Accuracy note:** Present this as your proposed VMware automation design unless you have implemented it yourself. It is distinct from hands-on AKS automation experience.
