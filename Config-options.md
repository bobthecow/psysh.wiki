# ⚙️ Config options

<table>
<thead>
<tr><th>Option</th><th>Description</th></tr>
</thead>

<tbody>
<tr>
<td>

`casters`

</td>
<td>

PsySH uses [symfony/var-dumper](https://github.com/symfony/var-dumper)’s casters for presenting scalars, resources, arrays and objects. You can enable additional casters, or write your own! See [caster documentation](http://symfony.com/doc/current/components/var_dumper/advanced.html#casters).

Default: `[]`

</td>
</tr>
<tr>
<td>

`codeCleaner`

</td>
<td>

Provide a custom CodeCleaner instance or configuration to modify how user input is validated and transformed before execution. This is an advanced option for customizing PsySH's code transformation pipeline.

Default: Default CodeCleaner with standard passes

</td>
</tr>
<tr>
<td>

`clipboardCommand`

</td>
<td>

Override the clipboard command used by the `copy` [[Commands|commands]]. Leave this unset to auto-detect a supported clipboard command.

This option is also runtime-configurable via `config set clipboardCommand <command>` or `config set clipboardCommand auto`.

Default: auto-detect known clipboard commands

</td>
</tr>
<tr>
<td>

`colorMode`

</td>
<td>

By default, output contains colors if support for them is detected. To override, use `\Psy\Configuration::COLOR_MODE_FORCED` to force colors in output, and `\Psy\Configuration::COLOR_MODE_DISABLED` to disable colors in output.

Default: `\Psy\Configuration::COLOR_MODE_AUTO`

</td>
</tr>
<tr>
<td>

`commands`

</td>
<td>

While PsySH ships with a bunch of great commands, it's possible to add your own for even more awesome. Any Psy command added here will be available in your Psy shell sessions.

Default: `[]`

</td>
</tr>
<tr>
<td>

`configDir`

</td>
<td>

Override the configuration directory location. By default, PsySH follows the XDG Base Directory specification (`~/.config/psysh` on Unix-like systems, `%APPDATA%\PsySH` on Windows).

Default: follows XDG specification

</td>
</tr>
<tr>
<td>

`dataDir`

</td>
<td>

Override the data directory location where PsySH stores history and other persistent data. By default, follows the XDG Base Directory specification (`~/.local/share/psysh` on Unix-like systems, `%APPDATA%\PsySH` on Windows).

Default: follows XDG specification

</td>
</tr>
<tr>
<td>

`defaultIncludes`

</td>
<td>

"Default includes" will be included once at the beginning of every PsySH session. This is a good place to add autoloaders for your favorite libraries.

Default: `[]`

</td>
</tr>
<tr>
<td>

`eraseDuplicates`

</td>
<td>

If set to true, the history will not keep duplicate entries. Newest entries override oldest. This is the equivalent of the `HISTCONTROL=erasedups` setting in bash.

Default: `false`

</td>
</tr>
<tr>
<td>

`errorLoggingLevel`

</td>
<td>

While PsySH respects the current `error_reporting` level, and doesn’t throw exceptions for all errors, it does log all errors regardless of level. Set `errorLoggingLevel` to 0 to prevent logging non-thrown errors. Set it to any valid `error_reporting` value to log only errors which match that level.

Default: `E_ALL`

</td>
</tr>
<tr>
<td>

`exceptionDetails`

</td>
<td>

Provide a callback to render extra structured exception details in `wtf`, `show`, and uncaught exception output. The callback receives the thrown exception and may return any dumpable value; returning `null` suppresses extra output.

```php
'exceptionDetails' => static function (\Throwable $e) {
    return ['class' => $e::class];
},
```

Default: `null`

</td>
</tr>
<tr>
<td>

`forceArrayIndexes`

</td>
<td>

Always show array indexes (even for numeric arrays)

Default: `false`

</td>
</tr>
<tr>
<td>

`formatterStyles` (deprecated)

</td>
<td>

Override output formatting colors. These have been replaced by [[🎨 Themes|Themes]]. To migrate existing settings change them from `formatterStyles`:

```php
'formatterStyles' => [
  // name => [foreground, background, [options]],
  'error' => ['black', 'red', ['bold']],
],
```

… to custom `theme` styles:

```php
'theme' => [
  'styles' => [
    // name => [foreground, background, [options]],
    'error' => ['black', 'red', ['bold']],
  ],
],
```

Default: `[]`

</td>
</tr>
<tr>
<td>

`historySize`

</td>
<td>

Sets the maximum number of entries the history can contain. If set to zero, the history size is unlimited.

Default: `0`

</td>
</tr>
<tr>
<td>

`implicitUse`

</td>
<td>

Automatically add use statements for unqualified class references. When you reference a class by its short name (e.g., `User`) and there's exactly one match in configured namespaces, PsySH automatically adds the use statement.

Works great with `warmAutoload` to make class references feel natural. The `ls`, `doc`, and `show` commands also benefit from implicit use statements, resolving short class names the same way your code does.

```php
'implicitUse' => [
    'includeNamespaces' => ['App\\'],
    'excludeNamespaces' => ['App\\Legacy\\'],
],
```

Default: `false`

</td>
</tr>
<tr>
<td>

`interactiveMode`

</td>
<td>

PsySH defaults to interactive mode in a terminal, and non-interactive mode when input is coming from a pipe. To override, use `\Psy\Configuration::INTERACTIVE_MODE_FORCED` to force interactive mode, `\Psy\Configuration::INTERACTIVE_MODE_DISABLED` to force non-interactive mode, and `\Psy\Configuration::INTERACTIVE_MODE_AUTO` to choose based on the type of connection (terminal or pipe).

Default: `\Psy\Configuration::INTERACTIVE_MODE_AUTO`

</td>
</tr>
<tr>
<td>

`logging`

</td>
<td>

Log user input, commands, and executed code to a PSR-3 compatible logger or callback. Useful for audit trails and debugging.

```php
// Simple callback
'logging' => function ($kind, $data) {
    file_put_contents('/tmp/psysh.log', "[$kind] $data\n", FILE_APPEND);
},

// PSR-3 logger with defaults (input=info, command=info, execute=debug)
'logging' => $psrLogger,

// Set a single log level for everything
'logging' => [
    'logger' => $psrLogger,
    'level' => 'info',
],

// Granular control per event type
'logging' => [
    'logger' => $psrLogger,
    'level' => [
        'input'   => 'info',   // User code input
        'command' => false,    // Disable command logging
        'execute' => 'debug',  // Cleaned code before execution
    ],
],
```

Default: `false` (logging disabled)

</td>
</tr>
<tr>
<td>

`manualDbFile`

</td>
<td>

Override the location of the PHP manual database file used by the `doc` command. By default, this is stored in the data directory.

Default: `{dataDir}/php_manual.sqlite`

</td>
</tr>
<tr>
<td>

`matchers`

</td>
<td>

You can write your own tab completion matchers, too! Here are some that enable tab completion for MongoDB database and collection names:

```php
[
  new \Psy\TabCompletion\Matcher\MongoClientMatcher,
  new \Psy\TabCompletion\Matcher\MongoDatabaseMatcher,
]
```

Default: `[]`

</td>
</tr>
<tr>
<td>

`pager`

</td>
<td>

Set a custom output pager command for PsySH. Set this to `false` to disable paging entirely, or leave it unset to use default pager resolution (`cli.pager`, then `less` when available).

The command line `--pager` and `--no-pager` flags override this for a single run. During a session, use `config set pager default`, `config set pager off`, or `config set pager <command>`.

Default: default pager resolution (`cli.pager`, then `less`)

</td>
</tr>
<tr>
<td>

`prompt` (deprecated)

</td>
<td>

Specify a custom prompt. This has been replaced by [[🎨 Themes|Themes]]. To migrate existing settings change this from `prompt`:

```php
'prompt' => '$> ',
```

… to custom `theme` configuration:

```php
'theme' => [
  'prompt' => '$> ',
],
```

</td>
</tr>
<tr>
<td>

`rawOutput`

</td>
<td>

Print `var_export`-style return values. This is set by the `--raw-output` (`-r`) flag, and really only makes sense when non-interactive, e.g. executing stdin.

Default: `false`

</td>
</tr>
<tr>
<td>

`requireSemicolons`

</td>
<td>

PsySH automatically inserts semicolons at the end of input if a statement is missing one. To disable this, set `requireSemicolons` to true.

Default: `false`

</td>
</tr>
<tr>
<td>

`semicolonsSuppressReturn`

</td>
<td>

Suppress display of the return value when input ends with an unnecessary trailing semicolon. The value is still assigned to `$_`.

Set this to `true` to suppress on a single trailing semicolon, or `'double'` to require `;;` instead.

This option is also runtime-configurable via `config set semicolonsSuppressReturn on|off|double`.

Default: `false`

</td>
</tr>
<tr>
<td>

`runtimeDir`

</td>
<td>

Set the shell's temporary directory location. Defaults to  `/psysh` inside the system's temp dir unless explicitly overridden.

Default: follows XDG runtimeDir specification.

</td>
</tr>
<tr>
<td>

`startupMessage`

</td>
<td>

Display an additional startup message. You can color and style the message thanks to the Symfony Console tags. See [coloring docs](https://symfony.com/doc/current/console/coloring.html) for more details.

Default: `""`

</td>
</tr>
<tr>
<td>

`strictTypes`

</td>
<td>

Enforce strict types by default. When enabled, all code executed in PsySH will run with `declare(strict_types=1)` behavior.

```php
'strictTypes' => true,
```

Default: `false`

</td>
</tr>
<tr>
<td>

`theme`

</td>
<td>

PsySH supports output themes, which control prompt strings, formatter styles and colors, and compact output.

Available options are `modern`, `compact`, `classic` or a custom theme. See [[🎨 Themes|Themes]] for more info.

```php
'theme' => 'modern',
```

Default: `"modern"`

</td>
</tr>
<tr>
<td>

`trustProject`

</td>
<td>

Control whether PsySH trusts the current project. Untrusted projects run in Restricted Mode, which skips loading local config (`.psysh.php`), local PsySH binaries, and Composer autoloads.

```php
'trustProject' => 'prompt',  // Ask interactively (default)
'trustProject' => 'always',  // Trust all projects
'trustProject' => 'never',   // Always run restricted
```

> [!WARNING]
> Setting `'always'` in your global config disables Restricted Mode entirely, including for untrusted directories. Use `'prompt'` (the default) to trust projects individually.

Trust decisions are persisted per-project in `trusted_projects.json` in the config directory. See also the `--trust-project` / `--no-trust-project` [[CLI options|CLI options]] and the `PSYSH_TRUST_PROJECT` environment variable.

Default: `"prompt"`

</td>
</tr>
<tr>
<td>

`updateCheck`

</td>
<td>

Frequency of update checks when starting an interactive shell session. Valid options are `"always"`, `"daily"`, `"weekly"`, and `"monthly"`.

To disable update checks entirely, set to `"never"`.

Default: `"weekly"`

</td>
</tr>
<tr>
<td>

`updateManualCheck`

</td>
<td>

Frequency of PHP manual update checks. Valid options are `"always"`, `"daily"`, `"weekly"`, `"monthly"`, and `"never"`.

```php
'updateManualCheck' => 'monthly',
```

Default: `"weekly"`

</td>
</tr>
<tr>
<td>

`useExperimentalReadline`

</td>
<td>

Enable the [[🧪 Interactive Readline|Interactive readline]], a pure-PHP readline replacement with syntax-aware completions, multi-line editing, fuzzy matching, reverse history search, and more. No `ext-readline` required.

```php
'useExperimentalReadline' => true,
```

Default: `false`

</td>
</tr>
<tr>
<td>

`useDeprecatedMultilineStrings`

</td>
<td>

Temporary compatibility flag to keep the old triple-quoted multiline string output format. By default, PsySH now renders multiline strings using heredoc-style output.

This is a temporary compatibility flag and is expected to go away in the next major release.

Default: `false`

</td>
</tr>
<tr>
<td>

`useBracketedPaste`

</td>
<td>

Enable bracketed paste support when the active readline implementation supports it. With [[🧪 Interactive Readline|Interactive readline]], this controls whether multi-line pastes are handled as a single block.

Default: `false`

</td>
</tr>
<tr>
<td>

`useOsc52Clipboard`

</td>
<td>

Enable OSC 52 clipboard copying. This is especially useful over SSH or in remote terminals where local clipboard helper commands are unavailable.

This option is also runtime-configurable via `config set useOsc52Clipboard on|off`.

Default: `false`

</td>
</tr>
<tr>
<td>

`usePcntl`

</td>
<td>

By default, PsySH will use a 'forking' execution loop if pcntl is installed. This is by far the best way to use it, but you can override the default by explicitly disabling this functionality here.

Default: `true`

</td>
</tr>
<tr>
<td>

`useReadline`

</td>
<td>

PsySH uses readline if you have it installed, because interactive input is pretty awful without it. But you can explicitly disable it if you hate yourself or something.

If readline is disabled (or unavailable) then terminal input is subject to the line discipline provided for TTYs by the OS, which may impose a maximum line size (4096 chars in GNU/Linux, for example) with larger lines being truncated before reaching PsySH.

Default: `true`

</td>
</tr>
<tr>
<td>

`useTabCompletion`

</td>
<td>

You can disable tab completion if you want to. Not sure why you’d want to.

Default: `true`

</td>
</tr>
<tr>
<td>

`useSyntaxHighlighting`

</td>
<td>

Enable live syntax and command highlighting in [[🧪 Interactive Readline|Interactive readline]].

Requires `useExperimentalReadline` to be enabled. This option is also runtime-configurable via `config set useSyntaxHighlighting on|off`.

Default: `true`

</td>
</tr>
<tr>
<td>

`useSuggestions`

</td>
<td>

Enable inline autosuggestions (fish-style ghost text) when using [[🧪 Interactive Readline|Interactive readline]]. Shows suggestions from your command history as you type. Press Right to accept.

Requires `useExperimentalReadline` to be enabled.

```php
'useSuggestions' => true,
```

Default: `false`

</td>
</tr>
<tr>
<td>

`useUnicode`

</td>
<td>

PsySH uses a couple of UTF-8 characters in its own output. These can be disabled, mostly to work around code page issues. Because Windows.

_Note that this does not disable Unicode output in general, it just makes it so PsySH won’t output any itself._

Default: `true`

</td>
</tr>
<tr>
<td>

`verbosity`

</td>
<td>

Change output verbosity. This is equivalent to the `--verbose`, `-vv`, `-vvv` and `--quiet` command line flags. Choose from:

 - `\Psy\Configuration::VERBOSITY_QUIET` (this is *really* quiet)
 - `\Psy\Configuration::VERBOSITY_NORMAL`
 - `\Psy\Configuration::VERBOSITY_VERBOSE`
 - `\Psy\Configuration::VERBOSITY_VERY_VERBOSE`
 - `\Psy\Configuration::VERBOSITY_DEBUG`


Default: `\Psy\Configuration::VERBOSITY_NORMAL`

</td>
</tr>
<tr>
<td>

`warmAutoload`

</td>
<td>

Enable autoload warming to improve command support and tab completion. When enabled PsySH will pre-load classes at startup, making them available to tab completion and the namespace-aware `ls`, `doc` and `show` commands.

This is equivalent to the `--warm-autoload` command line flag.

Enable with defaults (autoload projects classes only, and skip tests):

```php
'warmAutoload' => true,
```

Advanced configuration:

```php
'warmAutoload' => [
    // Include vendor packages
    'includeVendor' => true,

    // Include test classes
    'includeTests' => true,

    // Include only specific namespaces
    'includeNamespaces' => ['App\\', 'Lib\\'],

    // Exclude specific namespaces
    'excludeNamespaces' => ['App\\Legacy\\'],

    // Include specific vendor namespaces
    'includeVendorNamespaces' => ['Symfony\\Component\\', 'Doctrine\\'],

    // Exclude specific namespaces
    'excludeVendorNamespaces' => ['Symfony\\VarDumper\\'],

    // Provide custom warmers
    'warmers' => [new MyCustomWarmer()],
],
```

Default: `false`

</td>
</tr>
<tr>
<td>

`warnOnMultipleConfigs`

</td>
<td>

If multiple versions of the same configuration or data file exist, PsySH will use the file with highest precedence, and will silently ignore all others. With this enabled, a warning will be emitted (but not an exception thrown) if multiple configuration or data files are found.

_This will default to true in a future release, but is false for now._

Default: `false`

</td>
</tr>
<tr>
<td>

`yolo`

</td>
<td>

Run PsySH without input validation. You don't want this.

Default: `false`

</td>
</tr>
</tbody>
</table>
