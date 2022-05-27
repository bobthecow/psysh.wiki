#  <img src="https://user-images.githubusercontent.com/53660/40878809-407e8368-664b-11e8-8455-f11602c41dfe.png" width="25"> Windows

If you are user of Windows you need to know how integrate PsySH without troubles and other [headeaches](https://github.com/bobthecow/psysh/issues/428).

PsySH can be used in some terminal emulators, shells, Unix-like environments, this is a list of all knowed:

## [Cygwin](https://linkify.me/eUG4KbB)

Cygwin works correctly with PsySH if you use the correct PHP binary(doesn't work with the PHP binary for Windows), please install this binary from [cygwin package's](https://cygwin.com/cgi-bin2/package-grep.cgi?grep=php&arch=x86_64).

You can use the setup installer to search and install the PHP or use [apt-cyg](https://github.com/transcode-open/apt-cyg) the Cygwin package manager.

![PsySH in Cygwin](https://i.imgur.com/jypDx0C.png)

**Remember** install other packages dependencies necessaries to work:

```$ apt-cyg install php_mbstring php_json php_tokenizer php_posix```

## [Cmder](http://cmder.net/)

Cmder is different to Cygwin because works with the PHP binary to Windows without problems.

![PsySH in Cmder](https://i.imgur.com/C0fAbvY.png)

## [Babun](http://babun.github.io/)

This project is based on Cygwin and the steps to run PsySH are the same but you need to use the package manager `pact` to install the PHP binary and other dependencies:

`$ pact install php php_mbstring php_json php_tokenizer php_posix`

![PsySH in Babun](https://i.imgur.com/pCzROid.png)
