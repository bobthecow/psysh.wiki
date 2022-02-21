# 🐛 Troubleshooting

### Forking

When possible, PsySH uses forking extensively to recover from fatal runtime errors. This requires [the PCNTL extension](https://www.php.net/manual/en/book.pcntl.php), which is usually available on most Linux and macOS flavors of PHP.

There have been reports of PHP modules that don't play well with forking. For example, [cURL with PKCS #11 crypto](https://github.com/bobthecow/psysh/issues/550) and [PCRE regex with JIT](https://github.com/bobthecow/psysh/issues/540).

If you run into issues with these or other extensions, you can temporarily disable forking in PsySH via the `'usePcntl' => false` [[configuration option|Config options]], but you should also file a bug with the offending module to get it resolved.

The `mysqli` library can lose connections when forking ([see #667](https://github.com/bobthecow/psysh/issues/677)). Disabling `usePcntl` should resolve any issues with the `mysqli` library.

There also seems to be a bit of weirdness with process resources across forks (for example, [see #441](https://github.com/bobthecow/psysh/issues/441)). If you often use `proc_open`, disabling forking should make it work as expected.

### Code reloading

In PHP 5.x, install [the `runkit` extension](https://www.php.net/manual/en/book.runkit.php) to get runtime code reloading in PsySH. For early versions of PHP 7.x, you can use [runkit7](https://www.php.net/manual/en/book.runkit7.php) before version 4.0.0a1 where the `runkit_import` function was removed.

Unfortunately, due to limitations in PHP, PsySH does not support code reloading other versions of PHP. To pick up changes to existing code, you'll need to restart PsySH. See [more info than you ever wanted to know here](https://github.com/bobthecow/psysh/issues/416).

### Debugging a web request

PsySH doesn't ([yet?](https://github.com/bobthecow/psysh/issues/121)) support debugging Apache or Nginx requests. In order to debug a web request, you need to serve your app using [the CLI SAPI built-in web server](http://php.net/manual/en/features.commandline.webserver.php).

If you're feeling ambitious, open a pull request for providing [a web debugging UI](https://github.com/bobthecow/psysh/issues/505) or a [remote PsySH debugger](https://github.com/bobthecow/psysh/issues/121) 🙂

### PsySH unexpectedly quit

In Windows (MSYS2) PHP, it may be necessary to increase `max_execution_time` to prevent PsySH from exiting after 30 seconds (see [this comment for more](https://github.com/bobthecow/psysh/issues/201#issuecomment-271102248)).

### Unicode is gibberish on Windows

Yeah 😕

[See #299 for some things to try](https://github.com/bobthecow/psysh/issues/299).