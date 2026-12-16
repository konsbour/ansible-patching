# ansible-patching

[![ci](https://github.com/konsbour/ansible-patching/actions/workflows/ci.yml/badge.svg)](https://github.com/konsbour/ansible-patching/actions/workflows/ci.yml)

Rolling OS patching for Linux servers with Ansible. Works on **Debian/Ubuntu (apt)** and **RHEL/Rocky/Alma (dnf)**, patches a few hosts at a time, checks each host before and after patching, and reboots only when the OS says it is needed.

## What a run does, per host

```mermaid
flowchart TD
    A[Pre-checks<br/>free disk space on /<br/>required services running] -->|ok| B{OS family}
    A -->|fail| X[Stop: host skipped, run halts]
    B -->|Debian| C[apt upgrade]
    B -->|RedHat| D[dnf upgrade]
    C --> E{Reboot needed?<br/>/var/run/reboot-required}
    D --> F{Reboot needed?<br/>needs-restarting -r}
    E -->|yes| G[Reboot and wait]
    F -->|yes| G
    E -->|no| H[Post-checks]
    F -->|no| H
    G --> H[Post-checks<br/>services running<br/>health URLs return 200]
    H --> I[Summary]
```

Hosts are patched in batches (`serial`). With `max_fail_percentage: 0`, the first failed host stops the whole run, so a bad update never reaches the rest of the fleet.

## Layout

```
ansible.cfg
inventory/hosts.example.ini      # copy to hosts.ini with your own servers
playbooks/patch.yml              # rolling play: serial + max_fail_percentage
roles/os_patching/
  defaults/main.yml              # all variables with their defaults
  tasks/main.yml                 # order: precheck -> patch -> reboot -> postcheck
  tasks/precheck.yml
  tasks/debian.yml
  tasks/redhat.yml
  tasks/postcheck.yml
```

## Usage

```bash
cp inventory/hosts.example.ini inventory/hosts.ini     # add your servers

# 1. Dry run first: shows what would change, changes nothing
ansible-playbook -i inventory/hosts.ini playbooks/patch.yml -e target=app_servers --check

# 2. Patch one group, one host at a time
ansible-playbook -i inventory/hosts.ini playbooks/patch.yml -e target=app_servers

# 3. Patch two hosts at a time, security updates only, with service and health checks
ansible-playbook -i inventory/hosts.ini playbooks/patch.yml \
  -e target=app_servers -e batch_size=2 \
  -e os_patching_mode=security \
  -e '{"os_patching_services": ["nginx"], "os_patching_health_urls": ["http://localhost:8080/actuator/health"]}'
```

`--limit app-01.example.internal` patches a single host.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `target` | `all` | Inventory group or host pattern to patch |
| `batch_size` | `1` | Hosts patched at the same time (`serial`) |
| `os_patching_mode` | `all` | `all` = every update (apt `dist`, dnf `*`); `security` = dnf security updates only, apt `safe` upgrade |
| `os_patching_allow_reboot` | `true` | Reboot when the OS reports it is needed |
| `os_patching_reboot_timeout` | `900` | Seconds to wait for a host to come back |
| `os_patching_min_free_mb` | `1024` | Minimum free space on `/` before patching |
| `os_patching_services` | `[]` | systemd services that must be running before and after |
| `os_patching_health_urls` | `[]` | URLs that must return HTTP 200 after patching (retried 10 times) |

## Example output

From a `--check` run against `localhost` (Ubuntu):

```
TASK [os_patching : Stop if the root filesystem is low on space] ***
ok: [localhost] => {"msg": "61394 MB free on /"}

TASK [os_patching : Upgrade packages (apt)] ***
ok: [localhost]

TASK [os_patching : Check health endpoints answer 200] ***
ok: [localhost] => (item=http://127.0.0.1:9998/)

TASK [os_patching : Summary] ***
ok: [localhost] => {
    "msg": [
        "Packages changed: False",
        "Reboot required: False",
        "Rebooted: False"
    ]
}
```

The play passes `ansible-lint` on the `production` profile.

## Design notes

- **Pre-checks before changes.** If a service is already down before patching, the post-check cannot tell whether patching broke it, so the run stops first.
- **Reboot only when needed.** Debian/Ubuntu signals it with `/var/run/reboot-required`; on RHEL `needs-restarting -r` exits `1`.
- **`localhost` is never rebooted**, so the control node can be tested safely.
- **`package-latest` lint rule is suppressed** on the dnf task on purpose: installing the latest versions is the goal of patching.

## Scope

This playbook covers **OS package patching** (security and minor updates). Major application upgrades, for example moving a Java application server to a new major version, need their own playbook with a backup, a config migration step and a rollback path.

## Next steps

- Molecule tests with Debian and Rocky containers
- Snapshot or backup hook before patching
- Send the summary to a chat channel or a monitoring system
