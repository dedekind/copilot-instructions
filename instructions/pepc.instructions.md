---
description: "Use when editing Python code that uses pepclibs, such as pepc, stats-collect, and wult. Covers library and tool packages, helper libraries, errors, and tracebacks."
applyTo: "**/*.py"
paths:
  - "**/*.py"
---

# pepc Libraries

These rules apply to code that uses pepclibs, such as pepc, stats-collect, and wult. They add to
the Python rules.

## Library and Tool Packages

Projects such as pepc, wult, stats-collect, and powerlab split their code into library packages,
such as `pepclibs` and `serverlablibs`, and tool packages, such as `pepctools` and
`serverlabtools`. A library package serves several tools, and `pepclibs` also serves other
projects.

- Keep the command line logic of a single tool in its tool package: its arguments, checks that
  refuse a user request, and the output that presents its results, such as tables and YAML. Code
  that several tools share may live in a library, such as the common options in
  `pepclibs.helperlibs.ArgParse`.
- Libraries validate their own inputs and raise `Error`, and may log progress, warnings, and
  diagnostics about their own operations. A library refuses what it cannot do, and a tool refuses
  what its policy does not allow.
- Library docstrings, comments, and messages do not name a tool as their caller or describe how a
  tool uses the library. A library may name a tool when the tool is the subject, such as the ndl
  raw data provider, a report title, or `pepc cstates info` run as a data source.

## Helper Libraries

- Modules in `pepclibs.helperlibs` must not import from other pepclibs packages. Their docstrings
  and comments must not refer to pepc either, because the helper libraries may move out of pepc.
  Name the module or the concept instead, such as "in process manager terms".
- In pepclibs, use `_sysfs_io` methods for file I/O.
- Before calling the standard library directly, check whether `pepclibs.helperlibs` already wraps
  the call, for example `Trivial.get_pid()` for `os.getpid()`, and use the wrapper. The wrappers
  turn exceptions into `Error`. This applies to code you move or copy, too.
- Use `Trivial.str_to_int()` or `Trivial.str_to_num()` instead of `int()` or `float()` for strings
  that may not be numbers. Plain `int()` is fine when the string cannot be anything else, for
  example a `\d+` regex group.
- Use `Trivial.realpath()` instead of `Path.resolve()` to resolve a path that may contain
  symlinks from outside the program, such as device nodes or user input. Before Python 3.13,
  `Path.resolve()` raises `RuntimeError` on a symlink loop.
- Inherit context managers from `ClassHelpers.SimpleCloseContext` instead of defining
  `__enter__()` and `__exit__()` manually.
- Run every external tool whose output the code parses or matches in the C locale: pass
  `env={"LC_ALL": "C"}` to the process manager `run()` or `run_verify()`, merged with any other
  variables the call sets. Otherwise the user locale can translate the tool messages and change
  its number and date formats, which breaks the parsing. This also applies to tools that are not
  translated today.

## Errors

These rules cover the pepc `Exceptions` module.

- Error classes describe the kind of failure, such as `ErrorIO` or `ErrorPermissionDenied`. Put
  data about the failure, such as a path or a CPU number, in the error attributes, not in a new
  error class. Check `err.attrs` for the data instead of catching a class that carries it.
- Pass error data as keyword arguments, for example `ErrorIO(msg, path=path, cpu=cpu)`. The rule
  to pass required parameters positionally does not apply to error data.
- Add error attributes or `extra` items only when some code reads them, such as a tool that prints
  a hint from `extra["key"]`. A new attribute needs a reader in the same change.
- Add context to an error message using `raise err.wrap(msg) from err`. The new message is `msg`,
  a colon, a newline, and the original message indented by 2 spaces. Do not build
  `f"{msg}:\n{err.indent(2)}"` by hand. Build the message by hand only when text follows the
  original message, or when `msg` ends with a full sentence.
- Replace the message of an error using `raise err.copy(msg) from err`, not `type(err)(msg)`.
- `wrap()` and `copy()` keep the type, the attributes, and the `extra` items, and do not call the
  constructor. Both accept new attributes and `extra` items, for example
  `raise err.copy(cpu=cpu) from err` adds data without changing the message.
- Put data that `ErrorAttrsTypedDict` does not define in `extra`, for example
  `Error(msg, extra={"key": keypath})`. Do not add project-specific keys to
  `ErrorAttrsTypedDict`.
- When raising a different error class for an existing error, use `err.wrap_as(cls, msg)` or
  `err.copy_as(cls, msg)`, for example `raise err.wrap_as(ErrorNotSupported, msg) from err`.
  They keep the attributes and the `extra` items. Creating a new error object drops them.
- List only `Error` subclasses in `Raises:`, never `Error` itself.

### Tracebacks

A traceback is for developers. Users see it only for bugs, or when they ask for debug output.

- Treat an `Error` as an expected failure. Report it with its message only. Print its traceback
  only in debug mode (`-d`), with `_LOG.debug_print_stacktrace()`.
- In `main()`, catch `KeyboardInterrupt` and `Error` only. Do not catch unexpected exceptions,
  such as a `KeyError` or `TypeError` caused by a bug. Python prints their full traceback.
- Return 130 (128 + SIGINT) on `KeyboardInterrupt` and 1 on `Error`.
- Configure the logger in `main()`, not at module level. `configure()` reads `sys.argv`, so
  configuring it on import changes logging for every program that imports the module.
- Print console output through the logger, for example with `_LOG.info()`, not with `print()` or
  writes to `sys.stdout`. When the reader closes the pipe, as in `pepc ... | head -1`, the logger
  exits quietly with code 141 (128 + SIGPIPE).
- Do not catch `BrokenPipeError` in `main()`. The logger handles a closed pipe.
- Print YAML for the console by passing the `YAML.dumps()` text to the logger, not with
  `YAML.dump(data, sys.stdout)`. Strip the trailing newline of the text, because the logger adds
  one. In the pepc tools, use `_PepcCommon.print_yaml()`.
- Do not force a traceback for an expected error outside debug mode, for example with
  `error_out(err, print_tb=True)`.
- To report API misuse that the code tolerates, log a warning and print the stack at warning
  level with `_LOG.print_stacktrace(level=Logging.WARNING)`.

```python
def main() -> int:
    """
    Run the 'foo' tool.

    Returns:
        The program exit code.
    """

    try:
        _LOG.configure(prefix=_OWN_NAME)
        _do_main()
    except KeyboardInterrupt:
        _LOG.info("\nInterrupted, exiting")
        return 130
    except Error as err:
        _LOG.debug_print_stacktrace()
        _LOG.error(str(err))
        return 1

    return 0
```
