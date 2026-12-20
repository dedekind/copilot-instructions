# Copilot Instructions

Copilot instructions shared between projects such as `pepc`, `wult`, and `stats-collect`.

## Instructions Files

| File                          | Loaded for         | Covers                                             |
|-------------------------------|--------------------|----------------------------------------------------|
| `ai-workflow.instructions.md` | All work           | Patch flow, commit messages, autonomy, and memory  |
| `writing.instructions.md`     | All work           | Punctuation and wording of all text                |
| `markdown.instructions.md`    | Markdown files     | Markdown formatting, Notes, and links              |
| `python.instructions.md`      | Python files       | Python style, docstrings, typing, and tests        |
| `pepc.instructions.md`        | Python files       | pepclibs helpers, errors, and tracebacks           |
| `yaml.instructions.md`        | YAML files         | YAML formatting and comments                       |
| `ansible.instructions.md`     | YAML files         | Ansible modules, task placement, conditions, Jinja |

## Usage

Clone this repository and configure your AI tool to load the files from the `instructions`
sub-directory.

### VS Code Copilot

Add the following to the user settings or the workspace file:

```jsonc
"chat.instructionsFilesLocations": {
    "~/git/copilot-instructions/instructions": true
}
```

Another option is to symlink or copy the files into the `.github/instructions` directory of a
project.

### Claude Code

Run the `install-claude-rules` script to install the instructions as Claude Code rules in
`~/.claude/rules`:

```shell
./install-claude-rules
```

The script creates a symlink for each instructions file and adds the `dedekind-` prefix to its
name, for example, `dedekind-python.md`. The prefix prevents conflicts with rules from other
sources. Edits to the instructions take effect without reinstalling. Rerun the script after adding,
removing, or renaming an instructions file. The script removes the symlinks of instructions files
that no longer exist.

**Note**: Claude Code loads a rule with `paths` globs in the frontmatter only when it works with
matching files, for example, `**/*.py` for the Python rules. It loads a rule without `paths`, such
as the AI workflow rules, in every session.
