# 🔄 Code reloading

PsySH can automatically reload modified files during your session. When you edit a file externally and return to PsySH, changes are picked up without restarting.

## Requirements

Code reloading requires one of these extensions:

| PHP Version     | Extension                                                                                                            |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| 8.0+            | [uopz](https://www.php.net/manual/en/book.uopz.php) 5.0+                                                             |
| 7.4 and earlier | [runkit](https://www.php.net/manual/en/book.runkit.php) or [runkit7](https://www.php.net/manual/en/book.runkit7.php) |

When supported, reloading is enabled automatically; no configuration needed.

> [!NOTE]
> The details below apply to the **uopz reloader** (PHP 8.0+). The runkit reloader uses file reimporting via `runkit_import()`, which has different behavior and limitations. See the [runkit documentation](https://www.php.net/manual/en/function.runkit7-import.php) for details.

## How it works

Each time you enter input, PsySH checks timestamps of included files. Modified files are parsed and reloaded using uopz functions to update definitions in place.

### What gets reloaded

 - ✅ Method bodies (including private/protected)
 - ✅ Function implementations
 - ✅ Class constants
 - ✅ Global constants
 - ✅ New methods and functions

### What cannot be reloaded

 - ❌ Class properties (adding/removing)
 - ❌ Class inheritance or interfaces
 - ❌ Method signatures (parameter types/counts)
 - ❌ Structural changes to classes

For structural changes, you'll need to restart PsySH.

## Safety checks

By default, PsySH skips reloading "risky" code patterns:

 - **Conditional definitions** — Functions or constants defined inside `if`, `while`, `for`, etc. These may not match the conditions that existed when the file was first loaded.
 - **Static variables** — Will reset to their initial values on reload (a warning is shown).
 - **Top-level side effects** — Expressions, echo statements, etc. are not re-executed.

When code is skipped, you'll see a warning:

```
>>> my_helper()
Warning: Skipped conditional: if (...) { function my_helper() ... }
```

## The `yolo` command

Use `yolo` to bypass safety checks and force-reload skipped code:

```
>>> yolo my_helper()
YOLO: Force-reloading ~/src/helpers.php
=> "result"
```

The `!!` shortcut repeats your last command:

```
>>> my_helper()
Warning: Skipped conditional: if (...) { function my_helper() ... }

>>> yolo !!
=> "result"
```

> [!WARNING]
> Force-reloading conditional code may cause unexpected behavior if runtime conditions have changed since the file was first loaded.

## Tips

 - **Edit and test** — Keep your editor and PsySH side by side for a tight feedback loop
 - **Watch for warnings** — They indicate code that couldn't be fully reloaded
 - **Restart for big changes** — Structural changes (new properties, inheritance) require a restart
