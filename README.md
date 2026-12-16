# ansible-patching

[![ci](https://github.com/konsbour/ansible-patching/actions/workflows/ci.yml/badge.svg)](https://github.com/konsbour/ansible-patching/actions/workflows/ci.yml)

Two rolling playbooks for Linux servers, for **Debian/Ubuntu (apt)** and **RHEL/Rocky/Alma (dnf)**:

- **`patch.yml`**: OS patching, a few hosts at a time, with checks before and after, rebooting only when the OS says it is needed.
- **`java-upgrade.yml`**: Java runtime upgrades (Eclipse Temurin JDK), both **minor bumps** (21.0.x → latest 21.0.y) and **major upgrades** (17 → 21), with service restarts, health checks and **automatic rollback**.

CI runs the Java playbook for real on a GitHub Actions runner, including a forced rollback.

## Layout

```
ansible.cfg
inventory/hosts.example.ini      # copy to hosts.ini with your own servers
playbooks/patch.yml              # rolling OS patching: serial + max_fail_percentage
playbooks/java-upgrade.yml       # rolling Java runtime upgrade with rollback
roles/java/                      # install/upgrade Temurin, switch alternatives, verify or roll back
roles/os_patching/
  defaults/main.yml              # all variables with their defaults
  tasks/main.yml                 # order: precheck -> patch -> reboot -> postcheck
  tasks/precheck.yml
  tasks/debian.yml
  tasks/redhat.yml
  tasks/postcheck.yml
```

## OS patching: `patch.yml`

### What a run does, per host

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

### Usage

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

### Variables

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

### Example output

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

### Design notes

- **Pre-checks before changes.** If a service is already down before patching, the post-check cannot tell whether patching broke it, so the run stops first.
- **Reboot only when needed.** Debian/Ubuntu signals it with `/var/run/reboot-required`; on RHEL `needs-restarting -r` exits `1`.
- **`localhost` is never rebooted**, so the control node can be tested safely.
- **`package-latest` lint rule is suppressed** on the dnf task on purpose: installing the latest versions is the goal of patching.

## Java runtime upgrades: `java-upgrade.yml`

```mermaid
flowchart TD
    A[Record current /usr/bin/java<br/>and java -version] --> B[Install or upgrade<br/>temurin-N-jdk to the latest build]
    B --> C{Target JDK already<br/>the default?}
    C -->|no| D[alternatives --set java<br/>to the target JDK]
    C -->|yes| E
    D --> E[Restart Java services]
    E --> F[Health URLs return 200?<br/>java -version shows N?]
    F -->|yes| G[Summary]
    F -->|no| R[Rollback: alternatives --set java<br/>to the previous JDK, restart services,<br/>fail the host and stop the run]
```

- **Minor bump**: run with the major you already have (`-e java_target_major=21`). The package goes to the latest 21.0.x build; the default `java` does not change; services restart only if the package changed.
- **Major upgrade**: run with a new major (`-e java_target_major=21` on hosts that run 17). The new JDK is installed **next to** the old one, so rolling back is just switching the `alternatives` link back, with no package downgrade.
- **Rollback** is an Ansible `block` / `rescue`: if a service fails to restart, a health URL does not return 200, or `java -version` is not the expected major, the host goes back to its previous JDK and the play stops (`max_fail_percentage: 0`), so the other hosts are not touched.

```bash
# Minor bump of Java 21 on the app servers, one host at a time
ansible-playbook -i inventory/hosts.ini playbooks/java-upgrade.yml -e target=app_servers -e java_target_major=21 \
  -e '{"java_services": ["tomcat"], "java_health_urls": ["http://localhost:8080/actuator/health"]}'

# Major upgrade 17 -> 21, dry run first
ansible-playbook -i inventory/hosts.ini playbooks/java-upgrade.yml -e target=app_servers -e java_target_major=21 --check
```

| Variable | Default | Meaning |
|---|---|---|
| `java_target_major` | `21` | Java major every host should run (11 or newer) |
| `java_package` | `temurin-{{ java_target_major }}-jdk` | Package to install or upgrade |
| `java_manage_repo` | `true` | Add the Adoptium apt/yum repository |
| `java_services` | `[]` | systemd services to restart after the change |
| `java_health_urls` | `[]` | URLs that must return 200 after the restart |
| `java_health_retries` / `java_health_delay` | `10` / `6` | How long to wait for the health URLs |

**Tested in CI** on a real runner ([workflow](.github/workflows/ci.yml), job `java-upgrade`): start on Java 17, upgrade to 21 and check `java -version`, run again to prove a minor run is idempotent, then attempt 21 → 17 with an unreachable health URL and check the host is still on 21 afterwards.

## Scope

`patch.yml` covers **OS package patching**. Java runtimes are handled by `java-upgrade.yml`. Upgrading an application itself (for example a new release of an application server) needs its own playbook with a backup, a config migration step and a rollback path.

## Next steps

- Molecule tests with Debian and Rocky containers
- Snapshot or backup hook before patching
- Send the summary to a chat channel or a monitoring system
