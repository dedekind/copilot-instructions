---
description: "Use when editing Python files. Covers comments, formatting, docstrings, typing, and tests."
applyTo: "**/*.py"
paths:
  - "**/*.py"
---

# Python Style

## Wording

- Keep docstrings, comments, and messages dense.
- Docstring section headings, such as `Args:`, keep their colon, even before a list.
- Keep files and file objects apart in docstrings, comments, and messages. A file is named by a
  path and exists whether it is open or not. A file object is what an `open()` call returns, with
  its own mode and position. When the text means the object, write "file object", not "file",
  "opened file", or "file handle". Use "file-like object" only for objects that provide some file
  methods, such as `read()`, without implementing `typing.IO`.

## Comments

- End comments with a period. Place comments on separate lines before code and explain why, not
  what. Do not append comments to code lines. Short one-off markers, such as a TODO or a note on a
  `from __future__` import, may remain inline.
- Describe the code as it is now. Do not mention its history or compare it with code that no
  longer exists. If a comment compares two things, name both.
- Do not put numbers measured on a specific host, such as "about 0.2 s", in comments. Put
  measurements in the commit message and name the host.
- Make each comment self-contained. Do not write "under the same conditions as above", list the
  conditions.
- When a comment grows beyond 4 lines, check whether it holds separate ideas, such as a problem and
  its solution. If it does, split it into paragraphs separated by an empty `#` line, and state the
  problem first. A long comment with one idea stays one paragraph.
- Describe a data structure or a regular expression with an example, not with prose. The example
  shows what the code cannot: the shape of the data or an input that matches. For a dictionary or
  another collection, show one typical entry with real keys and values, and use a placeholder such
  as `<mtime>` for values that do not matter. For a regular expression, show an input string that
  matches it and name what the groups capture. Use prose only for what the example cannot show. An
  example on its own comment line needs no period.

  ```python
  # The symlinks to the node directories, for example:
  #   'C0A86402': ('cpx0', <mtime>, '../node/cpx0/fedora44-pxelinux.cfg')
  hexip2link: dict[str, tuple[str, float, str]] = {}

  # For example, '50-sut0-pmeter.rules' gives the SUT name 'sut0' and the rule kind 'pmeter'.
  rules_regex = r"^\d+-(.+)-(pmeter|serial)\.rules$"
  ```

- Put a blank line before a comment line, unless the comment is the first line of a block. A
  comment and the code it describes form one group.
- Do not use separator comments to divide files or classes. Refactor code that needs them.

## Formatting

- Do not use trailing spaces. End files with a single newline.
- Keep lines at or below 100 characters.
- Use backslash continuation only outside parentheses, never inside them. Inside parentheses, rely
  on implicit line joining.
- Keep comprehensions and generator expressions on one line within the line-length limit. If
  they do not fit, use a normal `for` loop instead of wrapping the expression across lines.
- Use blank lines to separate logical ideas. Keep lines belonging to the same idea together.
  Aim for groups of at most six lines. Longer groups should be rare and used only when splitting
  would reduce clarity.
- Put a blank line between the code that does something and the log call that reports it.
- Separate a statement wrapped over several lines from the neighbouring statements with a blank
  line, unless the neighbour is a single closely related line.
- Do not add a blank line before `except`, `finally`, or `else`.
- Add a blank line between class methods.

## Imports

- Prefer module imports, such as `from X import Mod` followed by `Mod.symbol`. Exceptions include
  error classes, `typing` and `types` symbols such as `from types import SimpleNamespace`,
  `pathlib` classes such as `from pathlib import Path`, and established ecosystem patterns such as
  pandas.
- Do not rename modules on import. Follow Ruff isort formatting: sorted imports, and parenthesized
  one-name-per-line imports when a line exceeds 100 characters.
- Do not import names with a leading underscore from other modules. Make a name public if other
  modules use it. Importing private modules, such as `_SysfsIO`, is fine.

## Naming

- Use `snake_case` for class attributes. Reserve `ALL_CAPS` for module-level constants.
- Name file object variables `fobj`.
- Do not name a dictionary with a bare plural such as `vals`, which reads like a list. Pick a name
  that shows a dictionary.

  - Name a mapping of one item to another `<key>2<value>`. Make the value plural when a key maps to
    several values, as in `freq2cpus`, and singular otherwise, as in `cpu2die`. Prefer `2` over
    `_to_`.
  - Name a typed dict or a dictionary of typed dicts `*info`, such as `csinfo`.
  - Name a dictionary `*cache` or `*map` when its purpose matters more than its key, such as
    `_path_cache` or `_dirmap`.
  - Name a dictionary used as an ordered set after its purpose, such as `all_nums_seen` for the
    numbers seen so far without duplicates.
  - Name other dictionaries `*dict`, such as `nums_dict` next to `nums_list` for the two branches of
    a narrowed union.
  - Name a function that returns a dictionary after the dictionary it returns, such as
    `get_node2vlans()`.

## Naming and Behavior

- A function, option, command, or configuration key does one thing, and exactly what its name
  says. Do not add a second effect for convenience, such as an option `--untagged` that also
  changes the PVID. Give the extra effect its own name. Raising an error, for example when
  validating the input or when a step fails, is part of the same job.
- If the name does not cover everything the code does, rename or split it. A docstring caveat for
  an extra effect does not fix the name.
- The leading verb limits what a function may do. `get_*` only reads and returns data. `format_*`
  returns text and does no lookups. `set_*`, `add_*`, and `remove_*` change state.
- A `format_*` function always returns the formatted text. The caller decides whether there is
  anything to format. Do not return `""` or `None` for "nothing to report".
- A question-like helper, such as `_need_sudo()`, `_is_*()`, or `_has_*()`, returns a bool and
  reports a "no" answer as `False`, not as an error. Put the code that raises an error for a
  failed precondition in a `_check_*()` helper, such as `_check_sudo()`. A caller that needs both
  calls `_check_sudo()`, then branches on `_need_sudo()`. When merging helpers to save a call,
  check that the merged name still describes everything the function does. If it does not, keep
  two helpers.

## Code Organization

- Define a function or method above the functions and methods that call it, callee above caller.
  In a class, put `__init__()` first and `close()` right after it, and put the helpers that only
  `close()` calls right after `close()`.
- Implement helpers used only by subclasses as protected methods of the base class, not as public
  module-level functions. Use `@staticmethod` if the helper does not use `self`.
- Keep `__init__.py` files empty, without code or a docstring. Put the code in a regular module of
  the package instead. Add code to `__init__.py` only with a strong reason.

## Coding Practices

- Use `TypedDict(total=False)` when building a dictionary key by key.
- Prefer typed dicts over named tuples for records. Use a named tuple when it fits better, for
  example when the code unpacks the record, when it saves memory or time in a large collection,
  or when it makes the code clearly simpler.
- Use `frozenset()` or `tuple()` for module constants, not `set()` or `list()`. For dictionary
  constants, wrap the literal in `MappingProxyType()`. Prefer immutable collections elsewhere
  too, unless the code mutates them.
- Do not let library code cause an interactive prompt, because a caller such as a script could
  block on a prompt it never asked for. Run tools that may ask questions with their
  non-interactive options, for example `sudo -n` instead of `sudo`, so that they fail instead of
  prompting. Code that talks to the user, such as a command-line tool, may prompt.
- Use an empty value instead of `None` for "nothing" when the type has one: `""`, `()`, or `-1`
  for defaults, and also `{}` or `[]` for variables and return values. For a type without an
  empty value, such as `Path` or `ipaddress.IPv4Interface`, use `X | None`. Do not change the
  type only to avoid `None`, for example by returning a string instead of a `Path`.
- Use `raise SystemExit(code)`, not `sys.exit()`, and always pass the exit code.
- When a subclass overrides a base class method, check which base class methods call the
  overridden one through `self`. Calling those methods through `super()` runs the override again
  and can recurse. Call a base class method that does not use the overridden one, or move the
  shared logic to a protected base class helper.
- Use the standard library types for structured values instead of `str`: `pathlib.Path` for
  paths, `ipaddress.IPv4Address`, `IPv4Interface`, and `IPv4Network` for addresses and networks,
  and `uuid.UUID` for UUIDs. A typed value documents what a parameter takes, lets the type checker
  reject a value of another kind, such as a name passed as a UUID, and is validated once.

  - Convert a string from the outside, such as command output, a configuration file, or a
    command-line argument, where the code reads it, and turn the `ValueError` of the conversion
    into an error that names the source. Convert back with `str()` only where the code builds a
    command or prints the value.
  - Keep `str` when the text itself is the contract, for example a property value returned
    exactly as a tool prints it so that the caller can compare it with the expected text.
  - Prefer `pathlib.Path` methods over `os` and `os.path`, unless repeated conversions make
    strings clearer.

- Use `time.monotonic()` for timeouts, deadlines, and measuring elapsed time. Use `time.time()`
  only for timestamps, such as times in log messages and file names.
- Compute derived data that is costly or not always needed on first use, with a private
  `functools.cached_property`, such as `_ports`. Do not compute such data in `__init__()`, and do
  not cache it by hand with `self._ports = None` and an `if self._ports is None:` check. Give the
  property a one-line docstring that says what the data is, as for an attribute. Public methods
  read the property and return the stored value or a part of the value.
- Use `cached_property` only for data that does not change during the life of the object. When
  methods return the stored collection, say in the `Notes:` of the class docstring that callers
  must not change the collection.

### Resource Cleanup

- Use `close()` for resource cleanup, not `__del__()`. Use `__del__()` only with a specific,
  well-justified reason because its timing is non-deterministic and it silently swallows exceptions.
- For every class, decide whether it supports `with`, and prefer that it does. A class that holds
  objects, such as a process manager or a connection, is a context manager and releases them in
  `close()`. Prefer such a class over module functions that pass state between calls in
  dictionaries.
- Do not write generator context managers (`@contextlib.contextmanager` with `try` around
  `yield`). The `try` wraps the `with` body of the caller, so neither side shows the code that
  runs. Use a context manager class, or a method that calls a function inside a plain `try`
  block, such as `run_test(name, func, **kwargs)`.

### Iterators and Generators

- Prefer a generator to a function that builds and returns a list, tuple, or other collection.
  Return a collection only when it makes more sense or buys something, for example when callers
  need its length, indexing, or several passes, or when the function must finish all its work,
  such as validating every item, before the caller gets the first item.
- Iterate over an iterator or a generator directly. Do not turn an iterator into a collection, for
  example with `list()`, `tuple()`, or a comprehension, only to loop over the collection. Build a
  collection only when the code needs its length, indexing, several passes, or set lookups.
- Avoid `next()` on generators and other iterators that compute values. For one value, use a `for`
  loop with `return` and a trailing `raise`. For a default on an empty iterator, use
  `for`/`break`/`else`. If `next()` is unavoidable, pass a default or handle `StopIteration`
  explicitly.
- To get the first element of a collection, such as the first key of a dictionary, use
  `next(iter(collection))`, which is O(1). Do not use `list(collection)[0]`, which copies the whole
  collection. Inside a generator, pass a default, for example `next(iter(collection), None)`,
  because a `StopIteration` raised inside a generator turns into a `RuntimeError`.

## Scope

Every function, method, class, and module has a scope: the one job it does and the level of the
program it works at. Before adding or changing code, name the scope of the place being edited in
one sentence. Then check that every added line, comment, and message belongs to that scope. Do
this for every part of a change, including small fixes made during review.

- Every line must make sense from where it is. A reader must be able to justify the line from the
  name, docstring, and arguments of the function, without reading the callers.
- Do not add code that exists only because of how a caller or a callee behaves today. Bad: a
  helper turns `KeyboardInterrupt` into an error because the caller kills a process on Ctrl-C.
  Good: the helper lets the interrupt pass, and the caller decides what to do on Ctrl-C.
- Make a decision at the level that owns it. Bad: a low-level function raises a special error
  class so that a handler two levels up can pick a branch. Good: the handler gets the answer
  itself, for example, by querying the state.
- Do not make a function handle or mention a concept that another function implements. If
  cancelling lives in one function, the functions around it do not catch, log, or comment on
  cancelling.
- Answer one question in one place. If the same question, such as "did the operation complete",
  is answered by two mechanisms, remove one.

Use these tests on the changed code.

- If the comment that explains the code must mention another function, a caller, or "the caller",
  the code is in the wrong place. Move the code. Do not reword the comment.
- If a change in another function would make the code pointless or wrong, the code belongs with
  that function.
- If the code cannot be explained in terms of the function docstring, either the code or the
  docstring is out of scope.

When code does not belong where the task seems to need it, move it to the level that owns it,
even if this makes the change larger, and say so in the summary of the change.

## Function Calls and Logging

- Fit as many arguments as possible on the first line of a call. Align continuation lines with
  the character after the opening parenthesis.
- Pass arguments for parameters that have default values as keyword arguments, in the same
  order as the signature. Pass required parameters positionally, for example
  `copy(src, dst, follow_symlinks=False)`, not `copy(src, dst=dst, follow_symlinks=False)`.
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

- Capitalize log and exception messages at the start and after every colon. One-line messages
  have no final period. Multi-line messages use periods.
- Maximize the first line length of a multi-line string, aiming for 95 to 100 characters.
- Put each continuation line in its own string literal, aligned with the opening quote. If the
  string starts as an f-string, give every continuation literal an `f` prefix, even without
  placeholders.
- Continue strings with a backslash outside parentheses and with implicit concatenation inside
  them, following the backslash rule in Formatting.
- Write multi-line `argparse` help texts as triple-quoted strings assigned to `text`, with
  continuation lines aligned with the first character after the opening quotes. `argparse`
  collapses the whitespace.

## Command Line Help

- Write the `help` of an `argparse` subcommand as one line saying what the command does. Write the
  parser `description` as a short overview: what the command does, where its data comes from when
  that matters, and hard requirements such as root. Do not list everything the command prints or
  what each option does, because users read the options in the same help output. Explain only
  option interactions that the option help cannot show. When a change adds output or options,
  update the description only if the overview becomes wrong.
- Write an option help text as the shortest plain sentence saying what the option does. The help
  text is a reminder, not documentation. Leave out what an error message or the output tells the
  user when it matters, such as required roles, refused values, limits, and other corner cases. Keep
  a hint only when neither an error nor the output reveals it, for example "an empty string removes
  the description".

## Error Handling and Assertions

- A function succeeds only if it did everything its contract says. The contract is the docstring
  plus the arguments of the call. If the caller asks for A, B, and C, and C fails, the function
  raises an error, even if A and B worked. Bad: `migrate(kill_src=True)` migrates the guest,
  fails to kill the source, logs a warning, and returns. Good: it raises an error.
- Do not turn a failed step into a warning to keep the function "successful". A warning is
  acceptable only for a step that the docstring describes as optional or best effort.
- Test: if the function returned without an exception, everything the docstring and the arguments
  promise is done. If this is not true for some path, that path must raise.
- When a step fails after earlier steps changed something, say in the error message what was done
  and what was not, so that the caller knows the resulting state. For example, "Migrated guest
  'td0' to destination QEMU PID 300, but failed to kill source QEMU PID 100".
- Keep `try` blocks narrow. Wrap only the statements that can raise the handled exception, so that
  the `except` message describes the actual failure. An iterator may raise errors when it is
  created or later, during iteration, in the `for` loop. To handle both without wrapping the loop
  body, write a small generator that runs `yield from` on the iterator inside a `try` block and
  handles the error in its `except`. Do not convert the iterator into a collection for this.
- Catch `Exception`, not `BaseException` or a bare `except:`, in a handler that does not re-raise,
  and pass `Exception` or narrower types to `contextlib.suppress()`. `BaseException` also catches
  `KeyboardInterrupt`, `SystemExit`, `GeneratorExit`, and `asyncio.CancelledError`, so such a
  handler turns Ctrl-C into an error and exit code 1 instead of 130, or keeps running after the
  user asked to stop.
- Catch `BaseException` only for cleanup on failure that re-raises, for example closing what the
  `try` block opened. Use `finally` for cleanup that runs on every exit. A handler that cleans up
  on every exception but converts only errors runs the cleanup, then re-raises with
  `if not isinstance(err, Exception): raise`.

  ```python
  chan = transport.open_session()
  try:
      chan.invoke_subsystem("sftp")
  except BaseException as err:
      # Close the channel on every failure, Ctrl-C included.
      with contextlib.suppress(Exception):
          chan.close()
      if not isinstance(err, Exception):
          raise
      raise Error(f"Failed to start the SFTP subsystem:\n{err}") from err
  ```

- Prefix errors for impossible states with `BUG:`.
- When re-raising the same semantic error, preserve its type. Use `type(err)(...)`, except for
  pepc errors, see the pepc instructions.
- When deliberately changing the error type, raise the target type and document it in `Raises:`.
  For pepc errors, see the pepc instructions.
- Align a continued `assert` message with the condition, which is 7 columns past the indentation
  level, the length of `assert` and a space. If the message starts on the `assert` line, align its
  continuation lines with the opening quote instead.

  ```python
  assert pvinfo["mname"] == mname, \
         f"Bad mechanism name '{pvinfo['mname']}', expected '{mname}'"

  assert used_mname == mname, f"Set property '{pname}' using mechanism '{used_mname}', but " \
                              f"'set_prop_cpus()' returned '{mname}'"
  ```

## Function Signatures

Keep a fitting signature on one line. Otherwise, put one parameter on each line and align
continuations with the first parameter. For a long return type, use a backslash continuation and
indent the type by the largest multiple of 4 that keeps the line within 100 characters.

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
`"""This method returns ..."""`. Use this order: summary, blank line, `Args:` or `Attributes:`,
`Returns:` or `Yields:`, `Raises:`, `Notes:`, and `Examples:`.

- Put one-line docstrings on one line. Put opening and closing quotes for multi-line docstrings on
  their own lines, with a blank line before the function body.
- In docstrings and comments, quote callables as `'configure()'` and non-callables as `'outdir'`
  or `'_pman'`.
- For helper wrappers, write `Arguments are the same as in 'main_function()'`, ending the sentence
  with a period.
- Do not repeat types in `Args:`, `Returns:`, or `Yields:`. The signature already gives the type.
- In a sub-class `Attributes:` section, document only the attributes the sub-class adds. Do not
  refer to inherited attributes, for example with `*: All attributes of 'BaseTypedDict'`.
- Keep descriptions short. Describe in the summary only what matters to the caller, in the terms
  of the caller, for example, "Select the boot target that the PXE server gives the node" rather
  than "Point the symlink at the configuration file". Put the remaining details that matter to
  the caller, such as required privileges, refused inputs, and side effects, in `Notes:`
  bullets. Put implementation details that do not concern the caller, such as temporary names
  and the order of steps, in code comments. Use `Examples:` for concrete cases, especially when
  the effect is hard to picture from the description.
- Keep an example that sets the context in the description, possibly as part of a sentence, not
  in `Examples:`. For example, `ssh {self.get_ssh_opts()} {self.hostname}` shows what
  `get_ssh_opts()` returns.
- Keep `Returns:` and `Yields:` as prose without example values. Show a returned or yielded value
  in `Examples:` as a concrete scenario: the input, then the value.
- State in an example every input that the shown value depends on, so that the code produces
  exactly that value. Use words such as "only", "no other", and "in this order" to rule out the
  inputs that would change it. Verify the example by running the code on the stated input.
- Keep a value that fits on the line, such as `{100: [3]}`, in the sentence. Put a longer value in
  its own block, indented 4 columns more than the sentence, after a sentence such as "Return the
  following" that ends with a period.
- Keep `Notes:` to at most 3 bullets with the most important details. Move the rest to code
  comments next to the code they explain.
- Give the idea and representative examples, not exhaustive lists, in module, class, and function
  docstrings, including summaries and `Raises:` entries. A list of all features, commands, options,
  or error conditions goes out of date after small changes. List everything only when completeness
  is part of the contract, as in `Args:` or the public API overviews.
- Describe errors in `Raises:` declaratively, not as an "if" clause, for example,
  `ErrorNotFound: The file does not exist.`, not `ErrorNotFound: If the file does not exist.`
- Align continuation text in docstring sections two columns after the colon.
- A docstring documents only its own function, class, or attribute. Do not mention the following.

  - How callers use it today. Bad: `id: Guest ID, used in file names.` Good: `id: Guest ID.`
  - Behavior implemented in another function. Bad:
    `variables: Variables to expand in addition to '$USER'.` Another function handles `$USER`.
    Good: `variables: Additional variables to expand.`
  - Another function or class as the place that defines a term. Bad:
    `titles: VLAN titles (see 'SwitchTopology.get_vlan_titles()').` Good:
    `titles: Names of the backend database networks of the VLAN.` Exceptions are the public API
    overviews, the helper wrapper rule above, and a test docstring that names the function under
    test.

  Test: if a change in other code would make a part of the docstring wrong, remove that part.
  The same applies to comments on constants, attributes, and variables.

### Public API Overviews

- List public symbols in the module docstring, after the module description. Use the sections
  "Public classes overview.", "Public functions overview.", "Public types overview.", and
  "Public constants overview.", in this order, and skip empty sections. Follow each section
  heading with a blank line and 4-space indented `- 'name': Description.` lines. Quote
  functions as `'name()'`.
- Put typed dicts and type aliases in "Public types overview.".
- List every symbol on its own line. Use sub-bullets for closely related symbols, such as the
  typed dicts of the sections of one configuration file.
- List public methods in the class docstring under "Public methods overview.", including
  `'close()'`. Group methods with numbered headings, such as `1. Reading features.`, followed by
  8-space indented items. Use a flat list if there is only one group. Keep the methods in
  source order within a group.
- In a subclass, refer to the base class instead of repeating its methods: "Refer to
  `'<module>.<Class>'` docstring for public methods overview." If the subclass adds methods,
  continue with "In addition to the base class methods, provide the following public methods."
  and list them.
- Keep each description to one short sentence, starting with a verb, such as "Return ...",
  "Set ...", or "Check ...". Describe a class with its class docstring summary.
- When adding or documenting a public symbol, check that it belongs in its module. Search for its
  users, including in other projects that use the library. Move or make protected any symbol that
  only one other module uses, that is a helper used only by subclasses, or that does not match
  the module purpose.
- When writing or updating an overview, do this check for every listed symbol, not only for the
  new ones. Report misplaced symbols together with the place where each fits better. Move them in
  separate changes, and only after the user agrees.

### Terminology and Naming Conventions

- Document the module terms in a "Terminology:" section and the short variable names in a
  "Naming conventions:" section of the module docstring, after the public API overviews, in this
  order. Skip empty sections.
- Add a naming convention for a short name that several functions use for one kind of object, such
  as `'dproc'` for a detached process. Do not add one for a name that the type or the context
  already explains.
- Follow each section heading without a blank line, with 4-space indented `- 'name': Description.`
  lines. Align continuation lines with the text after the dash.
- Document a convention once, in the module that defines or creates the objects. Do not repeat it
  in every module that uses the name.

```python
"""
Live migrate a TDX guest.

Public functions overview.

    - 'migrate()': Live migrate a TDX guest.

Terminology:
    - Migration capability: A QEMU migration feature that is on or off, such as 'auto-converge'.

Naming conventions:
    - 'sqmp' and 'dqmp': The QMP clients of the migration source and destination QEMU.
"""
```

## Type Annotations

- Import the `typing` module with `import typing`. Import names from it, such as `Final`,
  `Sequence`, and `cast`, under `if typing.TYPE_CHECKING:`, together with other names that only
  annotations use.
- Guard `cast()` calls with `if typing.TYPE_CHECKING:` too, because `cast` is not imported at
  run time.
- Write `else:` with a nested `if typing.TYPE_CHECKING:`, not `elif typing.TYPE_CHECKING:`, even
  if a linter suggests `elif`. Ruff (TC004) treats only `if typing.TYPE_CHECKING:` as a guard.
- Narrow a `str` to a `Literal` type with a question-named `TypeGuard` helper, such as
  `_is_*_key()`, not with a cast or a lookup loop. Casts that only narrow break across mypy
  versions. When the code also needs the values at runtime, define the `Literal` outside
  `TYPE_CHECKING` and build the tuple with `typing.get_args()`.
- A bool argument that changes the return type is fine. Type it with `typing.overload` signatures
  keyed by `Literal[True]` and `Literal[False]`, do not split it into separate methods.
- Do not quote types, as in `cast("Foo", obj)` or `pman: "ProcessManagerType"`. Add
  `from __future__ import annotations` and import the type under `TYPE_CHECKING` instead. Quote a
  type only when there is no other way.
- Use the least restrictive collection type: `Iterable[T]` for one pass, `Sequence[T]` when
  indexing or iterating multiple times, and `list[T]` only when mutation is required.
- Omit the return annotation when a function or method returns `None`, unless it contains a bare
  `return` statement. In that case, annotate it with `-> None`.
- Do not declare instance attributes in a class body with a type annotation and no value. Annotate
  them where `__init__()` assigns them. Typed dicts, named tuples, and `Protocol` classes are
  exceptions.
- Annotate module constants, public and private, with a bare `Final`, for example
  `MAX_PORT: Final = 65535`. A bare `Final` makes mypy infer literal types and reject
  reassignment. Do not write the type, as in `_NAME: Final[str] = "foo"` or `_NAME: str = "foo"`,
  because `str` is wider than the inferred `Literal["foo"]`.
- Use `Final[T]` only when mypy cannot infer the type from the value, for example a dictionary with
  `TypedDict` values or a tuple of `Literal` alias values.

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
