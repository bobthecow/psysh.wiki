# 📕 PHP manual

Enable PHP core documentation for the `doc` command.

### Automatic installation ✨

```bash
# Install/update to latest version
psysh --update-manual

# Switch language (en, de, es, fr, ja, pt_BR, ru, tr, zh)
psysh --update-manual=fr
```

**Note:** As of v0.12.14, phar builds include the PHP manual by default!

### Manual download

Download a manual file from [the latest release](https://github.com/bobthecow/psysh-manual/releases/latest) and drop it in:
- `~/.local/share/psysh/` (Linux/macOS)
- `/usr/local/share/psysh/` (system-wide)
- `%APPDATA%\PsySH\` (Windows)

Both current (`php_manual.php`) and legacy (`php_manual.sqlite`) formats are available.

## Additional languages

Other translations may be available but are not actively maintained. To help translate the PHP manual, see [PHP.net translation info](http://php.net/manual/help-translate.php).

*The PHP documentation is licensed under the [Creative Commons Attribution 3.0 License](https://creativecommons.org/licenses/by/3.0/).*
