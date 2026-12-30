---
description: "Use when editing Markdown files. Covers formatting, structure, Notes, and links."
applyTo: "**/*.md"
paths:
  - "**/*.md"
---

# Markdown Style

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
  after the colon, as in the `- **Transport**: Delivers messages.` item. Do not capitalize after a
  colon in the middle of a sentence.
- Use ASCII-only symbols in pseudo-graphics such as diagrams, trees, and flow sketches.

## Structure

- Use bullets where they give the text a structure, such as a list of components, reasons, or rules.
- Explain a complex topic in layers. Start with a simple diagram, then add one layer at a time, each
  with a short text and a more detailed diagram. Before each layer, say what it gives the reader,
  for example "isolation makes benchmark results repeatable".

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
