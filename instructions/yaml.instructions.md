---
description: "Use when editing YAML files, such as configuration files and Ansible task files. Covers comments."
applyTo: "**/*.yml,**/*.yaml"
paths:
  - "**/*.yml"
  - "**/*.yaml"
---

# YAML Style

These rules apply to YAML files that people read and edit, such as configuration files and
Ansible task files.

## Comments

- Follow the "Comments" section of `python.instructions.md` in YAML comments, and read that file
  first, because it loads only for Python files.
- Put a comment that applies to several entries, such as Ansible tasks or configuration keys, once
  above the first entry it applies to.
