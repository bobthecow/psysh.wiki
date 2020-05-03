# 🐛 Troubleshooting

### Forking

When possible, PsySH uses forking extensively to recover from fatal runtime errors. This requires [the PCNTL extension](https://www.php.net/manual/en/book.pcntl.php), which is usually available on most Linux and macOS flavors of PHP.

There have been reports of PHP modules that don't play well with forking. For example, [cURL with PKCS #11 crypto](https://github.com/bobthecow/psysh/issues/550) and [PCRE regex with JIT](https://github.com/bobthecow/psysh/issues/540).

If you run into issues with these or other extensions, you can temporarily disable forking in PsySH via the `'usePcntl' => false` [[configuration option|Config options]], but you should also file a bug with the offending module to get it resolved.

There also seems to be a bit of weirdness with process resources across forks (for example, [see #441](https://github.com/bobthecow/psysh/issues/441)). If you often use `proc_open`, disabling forking should make it work as expected.