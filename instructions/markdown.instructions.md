---
description: "Use when editing Markdown files. Covers wording, formatting, Notes, and links."
applyTo: "**/*.md"
paths:
  - "**/*.md"
---

# Markdown Style

## Wording

- Do not use em-dashes, en-dashes, or `--` as a dash. Rewrite with a comma, period, or separate
  sentence.
- Do not use semicolons as sentence punctuation. Use a comma or period.
- Put commas and periods outside closing quotation marks. Write "foo", not "foo,".
- Put punctuation outside backticks. Never end inline code with a comma or period.
- Use one space between sentences.
- End a leading sentence before a list with a period. Use a colon only when the list is a simple
  enumeration or the items are short labels.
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

## Formatting

- Do not use trailing spaces, including two trailing spaces for line breaks. End files with a
  single newline.
- Hard-wrap prose at 100 characters, filling lines close to the limit before wrapping. Never split
  a link, inline code, bold span, or italic span across lines, even if the previous line ends up
  short. Put a link that does not fit within 100 characters on its own line. Do not hard-wrap
  headings, table rows, frontmatter, or lines inside fenced code blocks. These may exceed 100
  characters.
- Keep each paragraph focused on one idea and to about 7 lines. Start a paragraph with a
  transition when its relation to the previous paragraph is not obvious.
- Surround headings, lists, and fenced code blocks with a blank line above and below.
- Capitalize headings in title case. Lowercase articles, short conjunctions, and short prepositions
  such as "a", "the", "and", "of", "to", and "in", unless they are the first word.
- Specify a language tag for every fenced code block. Use `shell` for blocks that contain only
  shell commands. Use `text` for plain output and for blocks that show commands together with
  their output.
- Use backticks for file paths, commands, options, function and variable names, literal values,
  CPU instructions, registers, exception mnemonics such as `#GP(0)`, and API or tool names. Do not
  use backticks for mechanisms or concepts, inside headings, inside link text, or inside bold
  spans.
- Put punctuation outside bold markers. Write `**MSR accesses**,`, not `**MSR accesses,**`.
- In list items that start with a label, term, or link followed by a colon, capitalize the text
  after the colon, for example, `- **Transport**: Delivers messages`. Do not capitalize after a
  colon in the middle of a sentence.
- Use ASCII-only symbols in pseudo-graphics such as diagrams, trees, and flow sketches.

## Notes

- Use a Note for side information the reader does not need to follow the main flow, such as
  caveats, exceptions, terminology mappings, clarifications of a table or list, and pointers to
  related sections. Keep the main explanation in regular paragraphs.
- Write a Note as its own paragraph starting with `**Note**:`, and capitalize the text after the
  colon.
- Place a Note right after the paragraph, list, or table it qualifies, with blank lines around it.
  Do not put a Note inside a list item.
- Keep a Note to one idea, usually up to 4 lines. Use regular paragraphs for longer text.
- Use these variants when they fit:

  - `**Linux Note**:` for Linux kernel behavior.
  - `**Terminology Note**:` for how the document uses a term or maps it to other terminology.
  - `**Important**:` for a caveat that can lead to wrong conclusions or wrong code.
  - `**Note 1**:`, `**Note 2**:` for several consecutive Notes on the same text when each Note is
    a full paragraph.
  - `**Notes**:` or `**Linux Notes**:` followed by a list when each Note is one short sentence.

## Links

- Add a link where the reader may want to stop and read about a concept first.
- Use descriptive link text that names the target. Never use "here" or "this link" as link text.
- Do not link forward to a subsection of the current section. Give enough context for the current
  text and let the subsections add details, or write "see below" or "explained below".
- Link a target at most once per section. In a large section, once per subsection is fine when a
  reader may start reading at that subsection, for example, after following a link.
- Prefer linking to a section, usually at the `##` level, over a subsection.
