---
description: "Use when editing Python files. Covers comments, formatting, docstrings, typing, and tests."
applyTo: "**/*.py"
paths:
  - "**/*.py"
---

# Python Style

## Wording

- Do not use em-dashes, en-dashes, or `--` as a dash. Rewrite with a comma, period, or separate
  sentence.
- Do not use semicolons as sentence punctuation. Use a comma or period.
- Put commas and periods outside closing quotation marks. Write "foo", not "foo,".
- Put punctuation outside backticks. Never end inline code with a comma or period.
- Use one space between sentences.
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

## Comments

- End comments with a period. Place comments on separate lines before code and explain why, not
  what. Do not append comments to code lines. Short one-off markers, such as a TODO or a note on a
  `from __future__` import, may remain inline.

## Formatting

- Do not use trailing spaces. End files with a single newline.
- Keep lines at or below 100 characters.
- Capitalize log and exception messages at the start and after every colon. One-line messages
  have no final period. Multi-line messages use periods.
- Prefer module imports, such as `from X import Mod` followed by `Mod.symbol`. Exceptions include
  error classes, `typing` and `types` symbols such as `from types import SimpleNamespace`, and
  established ecosystem patterns such as pandas.
- Do not rename modules on import. Follow Ruff isort formatting: sorted imports, and parenthesized
  one-name-per-line imports when a line exceeds 100 characters.
- Use `snake_case` for class attributes. Reserve `ALL_CAPS` for module-level constants.
- Add a blank line between class methods.
- Pass arguments for parameters that have default values as keyword arguments, in the same
  order as the signature. Pass required parameters positionally, for example
  `copy(src, dst, follow_symlinks=False)`, not `copy(src, dst=dst, follow_symlinks=False)`.
- Use backslash continuation only outside parentheses, never inside them. Inside parentheses, rely
  on implicit line joining.
- Do not add a blank line before `except`, `finally`, or `else`.
- Do not use separator comments to divide files or classes. Refactor code that needs them.
- Keep comprehensions and generator expressions on one line within the line-length limit. If
  they do not fit, use a normal `for` loop instead of wrapping the expression across lines.
- Use blank lines to separate logical ideas. Keep lines belonging to the same idea together.
  Aim for groups of at most six lines. Longer groups should be rare and used only when splitting
  would reduce clarity.
- Put a blank line before a comment line, unless the comment is the first line of a block. A
  comment and the code it describes form one group.
- Put a blank line between the code that does something and the log call that reports it.
- Separate a statement wrapped over several lines from the neighbouring statements with a blank
  line, unless the neighbour is a single closely related line.

## Coding Practices

- Use `TypedDict(total=False)` when building a dictionary key by key.
- Use `frozenset()` or `tuple()` for module constants, not `set()` or `list()`. Prefer immutable
  collections elsewhere too, unless the code mutates them.
- In pepclibs, use `_sysfs_io` methods for file I/O.
- Prefix errors for impossible states with `BUG:`.
- Use `Trivial.str_to_int()` or `Trivial.str_to_num()` instead of `int()` or `float()`.
- Use `""`, `()`, or `-1` instead of `None` for defaults, as appropriate.
- Use `raise SystemExit(code)`, not `sys.exit()`, and always pass the exit code.
- Use `close()` for resource cleanup, not `__del__()`. Use `__del__()` only with a specific,
  well-justified reason because its timing is non-deterministic and it silently swallows exceptions.
- Inherit context managers from `ClassHelpers.SimpleCloseContext` instead of defining
  `__enter__()` and `__exit__()` manually.
- Prefer `pathlib.Path` and its methods over `os` and `os.path`, unless repeated conversions make
  strings clearer.
- Avoid `next()` on generators. For one value, use a `for` loop with `return` and a trailing
  `raise`. For a default on an empty iterator, use `for`/`break`/`else`. If `next()` is unavoidable,
  pass a default or handle `StopIteration` explicitly.
- Use `time.monotonic()` for timeouts, deadlines, and measuring elapsed time. Use `time.time()`
  only for timestamps, such as times in log messages and file names.

## Function Calls and Logging

- Fit as many arguments as possible on the first line of a call. Align continuation lines with
  the character after the opening parenthesis.
- Assign long tuple, list, and dictionary literals, or those with more than 3 elements, to named
  variables before passing them to a function or iterating over them in a loop. Short literals may
  be inlined.
- Keep a log call on one line when it fits. For a long call, put all arguments on continuation
  lines unless keeping some on the first line saves a line.
- Do not pass the result of a project function call directly as an argument to another call.
  Assign it to a named variable first, for example, `cmdl = _get_cmdline_args(args)` followed by
  `config = _get_config(args, cmdl)`. Short standard calls such as `str(path)`, `len(items)`, or
  `path.expanduser()` are fine inline.

## Strings

- Maximize the first line length of a multi-line string, aiming for 95 to 100 characters.
- Put each continuation line in its own string literal, aligned with the opening quote. If the
  string starts as an f-string, give every continuation literal an `f` prefix, even without
  placeholders.
- Continue strings with a backslash outside parentheses and with implicit concatenation inside
  them, following the backslash rule in Formatting.

## Error Handling and Assertions

- When re-raising the same semantic error, use `type(err)(...)` to preserve its subclass.
- When deliberately changing the error type, raise the target type and document it in `Raises:`.
- Align a continued `assert` message with the condition, which is 7 columns past the indentation
  level, the length of `assert `.

## Function Signatures

Keep a fitting signature on one line. Otherwise, put one parameter on each line and align
continuations with the first parameter. For a long return type, use a backslash continuation and
align the type at a four-character boundary near column 100.

```python
def method(self,
           param1: int,
           param2: str): ...

def read_features(self,
                  fnames: Sequence[str],
                  cpus: Sequence[int]) -> \
                       Generator[tuple[int, dict[str, FeatureValueType]], None, None]:
```

## Docstrings

Use Google style and imperative voice, for example, `"""Return ..."""` rather than
`"""This method returns ..."""`. Use this order: summary, blank line, `Args:`, `Returns:` or
`Yields:`, `Raises:`, `Notes:`, and `Examples:`.

- Put one-line docstrings on one line. Put opening and closing quotes for multi-line docstrings on
  their own lines, with a blank line before the function body.
- In docstrings and comments, quote callables as `'configure()'` and non-callables as `'outdir'`
  or `'_pman'`.
- For helper wrappers, write `Arguments are the same as in 'main_function()'`, ending the sentence
  with a period.
- Do not repeat types in `Args:`, `Returns:`, or `Yields:`. The signature already gives the type.
- Keep descriptions short. Put details in `Notes:` bullets and use `Examples:` for concrete
  cases.
- Avoid exhaustive lists in descriptions unless completeness is part of the contract. Use
  representative examples when they give enough context.
- List only `Error` subclasses in `Raises:`, never `Error` itself. Describe the error
  declaratively, not as an "if" clause, for example, `ErrorNotFound: The file does not exist.`,
  not `ErrorNotFound: If the file does not exist.`
- Align continuation text in docstring sections two columns after the colon.
- A docstring documents only its own function, class, or attribute. Do not mention:

  - How callers use it today. Bad: `id: Guest ID, used in file names.` Good: `id: Guest ID.`
  - Behavior implemented in another function. Bad:
    `variables: Variables to expand in addition to '$USER'.` Another function handles `$USER`.
    Good: `variables: Additional variables to expand.`

  Test: if a change in other code would make a part of the docstring wrong, remove that part.
  The same applies to comments on constants, attributes, and variables.

## Type Annotations

- Import typing utilities under `TYPE_CHECKING`. Use `import typing` and
  `if typing.TYPE_CHECKING:`.
- Guard `cast()` calls with `if typing.TYPE_CHECKING:` as well.
- Use the least restrictive collection type: `Iterable[T]` for one pass, `Sequence[T]` when
  indexing or iterating multiple times, and `list[T]` only when mutation is required.
- Omit the return annotation when a function or method returns `None`.
- Annotate public module constants with a bare `Final`, for example `MAX_PORT: Final = 65535`.
  Do not use `Final` for private constants with a leading underscore.

## Operators and Dictionaries

- Put spaces around arithmetic, comparison, and assignment operators.
- Do not put spaces in keyword arguments, for example, `func(name="value")`.
- Put spaces after dictionary colons, never before them. Extra spaces after colons are acceptable
  for alignment.

## Tests

- Put each private helper `_foo()` immediately before its public `test_foo()`. Do not group all
  helpers at the top and public test functions at the bottom.
- Use `pytest.skip("reason")` when a platform or topology condition is not met. Never use a bare
  `return` as a silent skip.
