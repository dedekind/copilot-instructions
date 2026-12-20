---
description: "Use for all text: commit messages, comments, docstrings, messages, and documentation. Covers punctuation and wording."
applyTo: "**"
---

# Writing Style

## Punctuation

- Do not use em-dashes, en-dashes, or `--` as a dash. Rewrite with a comma, period, or separate
  sentence.
- Do not use semicolons as sentence punctuation. Use a comma or period.
- Put commas and periods outside closing quotation marks. Write "foo", not "foo,".
- Put punctuation outside backticks. Never end inline code with a comma or period.
- Use one space between sentences.
- End the sentence that introduces a list with a period. Use a colon only when the list is a simple
  enumeration or the items are short labels.

## Wording

- Use simple, direct wording. Name the specific component, event, condition, or behavior instead
  of "it" or "this". Avoid filler words such as "generally", "basically", "roughly", "seems", and
  "typically" unless uncertainty matters.
- Prefer concrete, testable statements over broad claims.
- Avoid unnecessary hyphenated compound modifiers when the meaning is clear, for example, "power
  management code", not "power-management code". Preserve established terms such as P-state.
- Avoid possessive `'s` for inanimate owners when a rephrase reads well, for example, "the driver
  configuration", not "the driver's configuration". Possessives are fine for people,
  organizations, and named roles.
- Prefer plural subjects for general statements, for example, "CPUs cache data", not "A CPU caches
  data". This also avoids "he or she".
- Use established project terminology. Do not invent new terms unless needed for clarity.
- When explaining slowness or flakiness, do not mention CI. Describe the condition, for example
  "the SSH handshake may take over 1 second".
- In a CHANGELOG, describe the change itself, not the projects that need it. Write "Add the 'su'
  argument to 'mkdir()'", not "Needed for the tdx-devel project". Name another project only when
  it is a dependency, for example "Require stats-collect 1.0.77 or newer".
