# 🎨 Themes

PsySH supports output themes, which control prompt strings, formatter styles and colors, and compact output.

There are three built-in themes: `modern`, `compact` or `classic`, which can be specified directly:

```php
'theme' => 'classic'
```

For more control, specify a custom theme:

```php
'theme' => [
  'prompt' => '⟫ ',
  'bufferPrompt' => '⋯ ',
  'replayPrompt' => '⤑ ',
  'returnValue' => '⇒ ',
],
```

<table>
<thead>
<tr><th>Option</th><th>Description</th></tr>
</thead>

<tbody>
<tr>
<td>

`compact`

</td>
<td>

With the `compact` theme option (or the `--compact` command line flag), PsySH output includes less whitespace.

Default: `false`

</td>
</tr>
<tr>
<td>

`prompt`

</td>
<td>

The standard input prompt.

Default: `"> "`

</td>
</tr>
<tr>
<td>

`bufferPrompt`

</td>
<td>

The input prompt used for multi-line input continuation.

Default: `". "`

</td>
</tr>
<tr>
<td>

`replayPrompt`

</td>
<td>

Output prefix indicating lines replayed from history.

Default: `"- "`

</td>
</tr>
<tr>
<td>

`returnValue`

</td>
<td>

Output prefix indicating the evaluated input's return value.

Default: `"= "`

</td>
</tr>
<tr>
<td>

`styles`

</td>
<td>


Override output formatting colors and styles.

Available colors are `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white` and `default`. Available options are `bold`, `underscore`, `blink`, `reverse` and `conceal`. See [Theme::DEFAULT_STYLES](https://github.com/bobthecow/psysh/blob/main/src/Output/Theme.php#L37-L72) for defaults.

_Note that the exact effect of these colors and options on output depends on your terminal emulator application and settings._

If you're having a hard time seeing error messages in your terminal try:

```php
'theme' => [
  'styles' => [
    // name => [foreground, background, [options]],
    'error' => ['black', 'red', ['bold']],
  ]
]
```

Default: `Theme::DEFAULT_STYLES`

</td>
</tr>
</tbody>
</table>
