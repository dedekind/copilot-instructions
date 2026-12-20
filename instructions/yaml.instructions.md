---
description: "Use when editing YAML files, such as configuration files and Ansible task files. Covers formatting and comments."
applyTo: "**/*.yml,**/*.yaml"
paths:
  - "**/*.yml"
  - "**/*.yaml"
---

# YAML Style

These rules apply to YAML files that people read and edit, such as configuration files and
Ansible task files.

## Formatting

- Start each file with the `# -*- coding: utf-8 -*-` header.
- Keep lines at most 100 characters.
- Mark temporary notes with `TODO:`.

## Comments

- Follow the "Comments" section of `python.instructions.md` in YAML comments, and read that file
  first, because it loads only for Python files.
- Put a comment that applies to several entries, such as Ansible tasks or configuration keys, once
  above the first entry it applies to.
