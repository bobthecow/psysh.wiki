# ⌨️ Command Line Options

PsySH supports several command line flags to control its behavior when starting a shell session.

<table>
<thead>
<tr><th width="25%">Option</th><th>Description</th></tr>
</thead>

<tbody>

<tr><td colspan="2">

### Basic Options

</td></tr>

<tr>
<td>

`-h`, `--help`

</td>
<td>

Display help message showing available options and usage.

</td>
</tr>
<tr>
<td>

`--info`

</td>
<td>

Display PsySH environment and configuration info, including readline, autocomplete, manual, and pager details.

</td>
</tr>
<tr>
<td>

`-c`, `--config FILE`

</td>
<td>

Use an alternate PsySH config file location.

**Example:**
```bash
psysh --config /path/to/custom-config.php
```

You can also set the `PSYSH_CONFIG` environment variable.

</td>
</tr>
<tr>
<td>

`--cwd PATH`

</td>
<td>

Use an alternate working directory. PsySH will start in this directory and look for a local `.psysh.php` config file there.

**Example:**
```bash
psysh --cwd /path/to/project
```

</td>
</tr>
<tr>
<td>

`-V`, `--version`

</td>
<td>

Display the PsySH version number.

</td>
</tr>
<tr>
<td>

`-u`, `--self-update`

</td>
<td>

Install a newer version if available. Only works when PsySH is installed as a PHAR.

</td>
</tr>
<tr>
<td>

`--update-manual`

</td>
<td>

Download and install the latest PHP manual. Preserves the currently selected language.

**Example:**
```bash
psysh --update-manual
psysh --update-manual=fr  # Switch language
```

</td>
</tr>

<tr><td colspan="2">

### Output Options

</td></tr>

<tr>
<td>

`--color`

</td>
<td>

Force colors in output, even if color support isn't detected.

</td>
</tr>
<tr>
<td>

`--no-color`

</td>
<td>

Disable colors in output, even if the terminal supports them.

</td>
</tr>
<tr>
<td>

`--ansi`

</td>
<td>

Alias for `--color`. Provided for compatibility with Symfony Console, Composer, and other tools.

</td>
</tr>
<tr>
<td>

`--no-ansi`

</td>
<td>

Alias for `--no-color`. Provided for compatibility with Symfony Console, Composer, and other tools.

</td>
</tr>
<tr>
<td>

`--compact`

</td>
<td>

Run with compact output (less whitespace). This is the same as using the `compact` [[theme option|Themes]].

**Example:**
```bash
psysh --compact
```

</td>
</tr>
<tr>
<td>

`--pager[=PAGER]`

</td>
<td>

Use an alternate output pager command for this run. With no value, PsySH uses the default pager resolution even if your config file specifies a custom pager.

**Example:**
```bash
psysh --pager
psysh --pager='less -R'
```

</td>
</tr>
<tr>
<td>

`--no-pager`

</td>
<td>

Disable paging output for this run.

</td>
</tr>
<tr>
<td>

`-q`, `--quiet`

</td>
<td>

Quiet mode. Suppresses most output except for evaluation results and errors.

</td>
</tr>
<tr>
<td>

`-v`, `-vv`, `-vvv`, `--verbose`

</td>
<td>

Increase the verbosity of messages:

- `-v` - Verbose output
- `-vv` - Very verbose output
- `-vvv` - Debug output (maximum verbosity)

**Example:**
```bash
psysh -vvv  # Debug mode
```

</td>
</tr>
<tr>
<td>

`-r`, `--raw-output`

</td>
<td>

Print `var_export`-style return values instead of the pretty-printed output. This is particularly useful for non-interactive/piped input.

**Example:**
```bash
echo '<?php return [1, 2, 3];' | psysh --raw-output
```

</td>
</tr>

<tr><td colspan="2">

### Interactive Mode Options

</td></tr>

<tr>
<td>

`-i`, `-a`, `--interactive`

</td>
<td>

Force interactive mode, even if PsySH detects that input is coming from a pipe or non-interactive source.

</td>
</tr>
<tr>
<td>

`-n`, `--no-interactive`

</td>
<td>

Force non-interactive mode. PsySH will read input from stdin and execute it without starting an interactive shell. Requires input from stdin.

**Example:**
```bash
echo '<?php echo "Hello";' | psysh --no-interactive
```

</td>
</tr>
<tr>
<td>

`--interaction`

</td>
<td>

Alias for `--interactive`. Provided for compatibility with Symfony Console, Composer, and other tools.

</td>
</tr>
<tr>
<td>

`--no-interaction`

</td>
<td>

Alias for `--no-interactive`. Provided for compatibility with Symfony Console, Composer, and other tools.

</td>
</tr>

<tr><td colspan="2">

### Advanced Options

</td></tr>

<tr>
<td>

`--trust-project`

</td>
<td>

Trust the current project for this run. Skips the Restricted Mode prompt and loads local config, local PsySH binaries, and Composer autoloads.

**Example:**
```bash
psysh --trust-project
```

</td>
</tr>
<tr>
<td>

`--no-trust-project`

</td>
<td>

Force Restricted Mode for this run, even if the project has been trusted before.

**Example:**
```bash
psysh --no-trust-project
```

</td>
</tr>
<tr>
<td>

`--warm-autoload`

</td>
<td>

Enable autoload warming to pre-load classes for better tab completion and command support. When enabled, PsySH will scan your project's Composer autoloader at startup to discover available classes.

This makes classes available to tab completion and commands like `ls`, `doc`, and `show` without having to instantiate them first.

**Example:**
```bash
psysh --warm-autoload
```

For fine-grained control, use the [[`warmAutoload` config option|Config options#warmautoload]].

</td>
</tr>
<tr>
<td>

`--experimental-readline`

</td>
<td>

Enable the [[🧪 Interactive Readline|Interactive readline]], a pure-PHP readline replacement with syntax-aware completions, multi-line editing, fuzzy matching, and more.

Equivalent to the `useExperimentalReadline` [[config option|Config options]].

**Example:**
```bash
psysh --experimental-readline
```

</td>
</tr>
<tr>
<td>

`--yolo`

</td>
<td>

Run PsySH with minimal input validation. This disables the CodeCleaner validation passes.

**You probably don't want this.** It can lead to confusing errors and unexpected behavior. This option exists mainly for debugging PsySH itself.

</td>
</tr>

</tbody>
</table>

## Usage Examples

### Force colors and compact output
```bash
psysh --color --compact
```

### Run non-interactively with stdin
```bash
echo '<?php echo "Hello World";' | psysh --no-interactive
```

### Use custom config and enable autoload warming
```bash
psysh --config /path/to/config.php --warm-autoload
```

### Debug verbosity with color
```bash
psysh -vvv --color
```

### Execute code from a file
```bash
psysh < script.php
```

### Quiet mode with raw output
```bash
echo '<?php return 42;' | psysh --quiet --raw-output
```

## Combining with Configuration

Command line options override [[configuration file|Configuration]] settings. For example:

```bash
# This will use compact output even if your config.php sets compact to false
psysh --compact
```

## Environment Variables

PsySH respects several environment variables to control its behavior and locate configuration files.

### PsySH-Specific Variables

- `PSYSH_CONFIG` - Path to config file (same as `--config`)
- `PSYSH_TRUST_PROJECT` - Set to `true` or `1` to trust all projects, `false` or `0` to force Restricted Mode
- `PSYSH_IGNORE_ENV` - Set to `1` to bypass PHP version and extension checks (use with caution)

**Examples:**
```bash
# Use custom config file
export PSYSH_CONFIG=/path/to/config.php
psysh

# Trust all projects
export PSYSH_TRUST_PROJECT=true
psysh

# Override version/extension checks (not recommended)
export PSYSH_IGNORE_ENV=1
psysh
```

### Terminal Variables

- `TERM` - Terminal type (PsySH disables colors if set to `dumb`)

### XDG Base Directory Variables

PsySH follows the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) for locating configuration and data files on Unix-like systems.

- `XDG_CONFIG_HOME` - Base directory for config files (default: `~/.config`)
- `XDG_CONFIG_DIRS` - Additional config directories (default: `/etc/xdg`)
- `XDG_DATA_HOME` - Base directory for data files (default: `~/.local/share`)
- `XDG_DATA_DIRS` - Additional data directories (default: `/usr/local/share:/usr/share`)
- `XDG_RUNTIME_DIR` - Base directory for runtime files (default: system temp dir)

**Examples:**
```bash
# Custom XDG directories
export XDG_CONFIG_HOME=~/my-config
export XDG_DATA_HOME=~/my-data

# PsySH will look for config at ~/my-config/psysh/config.php
# and store history at ~/my-data/psysh/
psysh
```

**Note:** On Windows, PsySH uses `%APPDATA%\PsySH` for both config and data instead of XDG paths.
