# 💾 Installation

Download the `psysh` phar to install.

```bash
wget https://psysh.org/psysh
chmod +x psysh
./psysh
```

It’s even awesomer if you put it somewhere in your system path (like `/usr/local/bin` or `~/bin`)!

Additional releases—including compatibility releases for PHP 5.4, and for PHP without `readline` or `iconv` or `mbstring`—[are available on GitHub](https://github.com/bobthecow/psysh/releases).

PsySH [is available via Composer](https://packagist.org/packages/psy/psysh), so you can use it in your project as well.

```bash
composer require psy/psysh:@stable
./vendor/bin/psysh
```

Or you can use it by checking out the the repository directly.

```bash
git clone https://github.com/bobthecow/psysh.git
cd psysh
composer install
./bin/psysh
```

Installation with PHIVE is also supported.

```bash
sudo phive install -g bobthecow/psysh
```

Homebrew users can install via Homebrew.

```bash
brew install psysh
```

## More installation info

 * [[📕 PHP manual installation|PHP manual]]
 * [[Windows|🤓 Windows]]