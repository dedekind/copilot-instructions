---
description: "Use for all text and names: commit messages, comments, docstrings, messages, and documentation. Covers punctuation and wording."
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
- Write list items as sentences: start with a capital letter and end with a period. This includes
  items with a label, a colon, and a description. An item may start with inline code, which keeps
  its case. Items that are only a short label, and simple enumerations introduced with a colon,
  need no period.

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
- Use exactly one term per concept everywhere: in prose and in the names of modules, classes,
  functions, variables, options, and keys. Do not switch to a synonym, even a more descriptive one,
  and do not refer to a group of things with a vague phrase, such as "the configured ones", when a
  term exists. A defined short name, such as an abbreviation, is the same term. Do not invent new
  terms unless needed for clarity.
- When explaining slowness or flakiness, do not mention CI. Describe the condition, for example
  "the SSH handshake may take over 1 second".
