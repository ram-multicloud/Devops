# Ansible Dynamic Inventory for AWS

## 1. What is it?

An **inventory** is the list of hosts Ansible manages.

| Static inventory | Dynamic inventory |
|---|---|
| Hosts typed by hand in an INI or YAML file | Hosts fetched from AWS when Ansible runs |
| Goes stale when instances change | Reflects Auto Scaling, new launches and terminations |
| Fine for a few fixed servers | Suited to cloud environments |

For AWS, use the **`amazon.aws.aws_ec2`** inventory plugin. It replaces the older `ec2.py` script.

## 2. How it works

```
ansible-playbook
      |
      v
aws_ec2 plugin  --(boto3: DescribeInstances)-->  AWS EC2 API
      |
      v
Hosts + variables + groups (built from tags, region, type, etc.)
      |
      v
Playbook runs against those groups
```

## 3. Prerequisites

Install Ansible, the AWS SDK and the collection on the control node:

```bash
pip install ansible boto3 botocore
ansible-galaxy collection install amazon.aws
```

`boto3` must be installed for the same Python that Ansible uses (check with `ansible --version`).

## 4. AWS credentials and permissions

Use one of these:

**Option A: IAM role (best when the control node is an EC2 instance).** Attach a role to the instance. No keys are stored.

**Option B: AWS CLI profile**

```bash
aws configure --profile ansible
export AWS_PROFILE=ansible
```

**Option C: Environment variables**

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
```

Never commit keys to Git.

Minimum IAM policy for listing EC2 hosts:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances", "ec2:DescribeRegions"],
      "Resource": "*"
    }
  ]
}
```

## 5. Project layout

```
ansible-aws/
├── ansible.cfg
├── inventory/
│   └── demo.aws_ec2.yml
└── playbooks/
    └── nginx.yml
```

> **Important:** the inventory file name must end in `aws_ec2.yml` or `aws_ec2.yaml`, otherwise the plugin will not load it.

## 6. Basic inventory file

`inventory/demo.aws_ec2.yml`:

```yaml
plugin: amazon.aws.aws_ec2

regions:
  - ap-south-1

filters:
  instance-state-name: running
```

Test it:

```bash
ansible-inventory -i inventory/demo.aws_ec2.yml --graph
ansible-inventory -i inventory/demo.aws_ec2.yml --list
```

## 7. Full inventory file

This version replaces the basic one:

```yaml
plugin: amazon.aws.aws_ec2

regions:
  - ap-south-1
  - us-east-1

# Only include matching instances
filters:
  instance-state-name: running
  tag:ManagedBy: ansible

# Name shown for each host (first one that exists wins)
hostnames:
  - tag:Name
  - private-ip-address

# Create groups automatically from instance properties
keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Role
    prefix: role
  - key: instance_type
    prefix: type
  - key: placement.region
    prefix: region

# Create groups from conditions
groups:
  web: "tags.get('Role') == 'web'"
  production: "tags.get('Environment') == 'prod'"

# Set host variables
compose:
  ansible_host: public_ip_address | default(private_ip_address, true)
  ansible_user: "'ec2-user'"
```

### What each key does

| Key | Purpose |
|---|---|
| `plugin` | Which inventory plugin to use |
| `regions` | Regions to query. If omitted, all regions are queried, which is slower |
| `filters` | EC2 API filters that limit which instances are returned |
| `hostnames` | How hosts are named. Names should be unique |
| `keyed_groups` | One group per distinct value of a property |
| `groups` | Group membership based on a Jinja2 condition |
| `compose` | Builds variables such as `ansible_host` |

The extra quotes in `"'ec2-user'"` are needed because `compose` values are Jinja2 expressions. The default user depends on the AMI: `ec2-user` for Amazon Linux, `ubuntu` for Ubuntu.

## 8. How groups are named

An instance with these tags:

```
Name        = web-01
Environment = prod
Role        = web
ManagedBy   = ansible
```

in `ap-south-1` as a `t3.micro` joins:

- `aws_ec2` (all hosts found by the plugin)
- `env_prod`
- `role_web`
- `type_t3_micro`
- `region_ap_south_1`
- `web`
- `production`

Characters such as `-` and `.` are converted to `_` in group names.

## 9. ansible.cfg

```ini
[defaults]
inventory = ./inventory/demo.aws_ec2.yml
private_key_file = ~/.ssh/my-key.pem
host_key_checking = True
```

With this in place you can omit `-i`. Protect the key with `chmod 400 ~/.ssh/my-key.pem`.

## 10. Example playbook

`playbooks/nginx.yml`:

```yaml
---
- name: Install and start Nginx on web servers
  hosts: role_web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run it:

```bash
ansible role_web -m ansible.builtin.ping
ansible-playbook playbooks/nginx.yml --check
ansible-playbook playbooks/nginx.yml
```

`--check` is a dry run. On a fresh server the service task may fail in check mode because Nginx is not installed yet.

Target an intersection of groups (production web servers only):

```bash
ansible-playbook playbooks/nginx.yml --limit 'env_prod'
```

## 11. Caching

Caching avoids calling the AWS API on every run. Add to the inventory file:

```yaml
cache: true
cache_plugin: ansible.builtin.jsonfile
cache_connection: /tmp/aws_inventory_cache
cache_timeout: 300   # seconds
```

Refresh it when you need current data:

```bash
ansible-inventory --graph --flush-cache
```

## 12. Private instances

If instances have no public IP, either run Ansible from inside the VPC (or over VPN), use a bastion host, or use AWS Systems Manager (SSM) as the connection method.

For a bastion:

```yaml
compose:
  ansible_host: private_ip_address
  ansible_ssh_common_args: "'-o ProxyJump=ec2-user@BASTION_IP'"
```

The bastion also needs to accept your SSH key, for example through `ssh-agent`.

## 13. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `Failed to parse inventory` | File name does not end in `aws_ec2.yml`, or YAML is invalid |
| `boto3` import error | Install it in Ansible's Python environment |
| Empty inventory | Wrong region, filters or tags too strict, or wrong AWS profile |
| `UnauthorizedOperation` | IAM user or role lacks the EC2 describe permissions |
| SSH timeout | Security group blocks port 22, or no network route |
| `Permission denied (publickey)` | Wrong key file or wrong `ansible_user` |

For detail:

```bash
ansible-inventory -i inventory/demo.aws_ec2.yml --graph -vvv
ansible-doc -t inventory amazon.aws.aws_ec2
```

## 14. Best practices

- Tag instances consistently (`Environment`, `Role`, `ManagedBy`). Tag names are case sensitive.
- Prefer IAM roles over long-lived access keys.
- Grant only the permissions needed.
- Keep separate inventory files for separate environments or accounts.
- Check the host list with `--graph` before running against production.

## 15. Step by step: tag-based inventory

Goal: run tasks on EC2 instances chosen only by their tags. Complete the installation and credentials in sections 3 and 4 first.

### Step 1: Tag the instances

| Instance | Name | Environment | Role | ManagedBy |
|---|---|---|---|---|
| 1 | web-01 | dev | web | ansible |
| 2 | web-02 | prod | web | ansible |
| 3 | db-01 | prod | db | ansible |

In the console: **EC2 > Instances > select instance > Tags > Manage tags**.

Or with the AWS CLI (replace the instance ID). This needs `ec2:CreateTags` permission:

```bash
aws ec2 create-tags \
  --region ap-south-1 \
  --resources i-0123456789abcdef0 \
  --tags Key=Name,Value=web-01 Key=Environment,Value=dev \
         Key=Role,Value=web Key=ManagedBy,Value=ansible
```

### Step 2: Create the project

```bash
mkdir -p ansible-tags/inventory
cd ansible-tags
```

### Step 3: Create `inventory/tags.aws_ec2.yml`

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1

filters:
  instance-state-name: running
  tag:ManagedBy: ansible

hostnames:
  - tag:Name
  - instance-id

keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Role
    prefix: role

compose:
  ansible_host: public_ip_address | default(private_ip_address, true)
  ansible_user: "'ec2-user'"
```

### Step 4: Check the groups

```bash
ansible-inventory -i inventory/tags.aws_ec2.yml --graph
```

Expected groups and members (display order may differ):

| Group | Hosts |
|---|---|
| `env_dev` | web-01 |
| `env_prod` | web-02, db-01 |
| `role_web` | web-01, web-02 |
| `role_db` | db-01 |

### Step 5: Test the connection

```bash
ansible -i inventory/tags.aws_ec2.yml role_web -m ansible.builtin.ping \
  --private-key ~/.ssh/my-key.pem
```

### Step 6: Write `ping-by-tag.yml`

```yaml
---
- name: Run only on production web servers
  hosts: "role_web:&env_prod"
  gather_facts: false

  tasks:
    - name: Show host and its tags
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} has tags {{ tags }}"
```

`:&` means "in both groups", so only web-02 matches.

### Step 7: Run it

```bash
ansible-playbook -i inventory/tags.aws_ec2.yml ping-by-tag.yml
```

### Host pattern cheat sheet

| Pattern | Selects |
|---|---|
| `role_web` | All web servers |
| `role_web:role_db` | Web or database servers |
| `role_web:&env_prod` | Web servers that are in prod |
| `env_prod:!role_db` | Prod servers except databases |

## 16. Interview summary

> Ansible dynamic inventory for AWS uses the `amazon.aws.aws_ec2` plugin to query the EC2 API at run time. A YAML file ending in `aws_ec2.yml` defines regions and filters, and groups hosts by tags and other properties. This removes the need to maintain IP addresses by hand.
