---
description: "Use when editing Ansible YAML files, such as task files and playbooks. Covers modules, task placement, conditions, and Jinja filters."
applyTo: "**/*.yml,**/*.yaml"
paths:
  - "**/*.yml"
  - "**/*.yaml"
---

# Ansible Style

These rules apply to Ansible files, such as task files and playbooks. They add to the YAML rules.

## Tasks

- Use short module names, such as `command` and `copy`, not `ansible.builtin.command`.
- Put system setup that a feature needs, such as SELinux or firewall rules, in the task file of
  that feature.

## Complex Conditions

- Write a `when:`, `failed_when:`, or `changed_when:` with more than 2 conditions in a `>-` block,
  one condition per line. Add a comment above the task that explains each line as a bullet, in the
  same order.
- Move long subexpressions into task `vars:` so that each condition fits on one line. Ansible
  evaluates task variables lazily, so `force | bool or` still short-circuits them.
- Closely related conditions, such as the owner and the group of a file, may share a line and a
  bullet.

```yaml
# Write the configuration file only if:
#   - 'force' is set.
#   - The file does not exist.
#   - The file has a different owner or group.
- name: Write '{{ conf_path }}'
  template:
    src: app.conf.j2
    dest: "{{ conf_path }}"
  vars:
    owner_differs: >-
      {{ conf_stat.stat.pw_name != app_user or conf_stat.stat.gr_name != app_group }}
  when: >-
    force | bool or
    not conf_stat.stat.exists or
    owner_differs | bool
```

## Jinja

- Use the `| default` filter, not its `| d` alias.
- Ansible renders the names of skipped tasks too. A task name that uses a variable set only under
  some condition needs `| default`, otherwise Ansible warns "Encountered 1 template error".
