---
title: Install PHP
category: Developer > Development Instructions > Continuous Integration Testing
---

In order to run the PHP Linter, Static Analysis, and PHPUnit tests locally 
you will need to have PHP installed on your host machine first.

### Linux & WSL:

*These commands install PHP 8.3 and its extensions.*

```bash
sudo apt-get update
sudo apt-get install -y php8.3 php8.3-curl php8.3-xml php8.3-mbstring
```

*On Ubuntu, if PHP 8.3 packages are unavailable, add the PHP PPA below and then rerun the install command above.*

```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

On Debian, if PHP 8.3 packages are unavailable, follow the [Sury PHP repository setup instructions](https://packages.sury.org/php/README.txt), then rerun the install command above. Submitty's setup uses this third-party repository.

### MacOS

```bash
brew install php
```
If you are missing extensions you can install them with `PECL` which will be 
installed automatically with PHP, but you should have everything required by 
default.

### Windows

Download [php 8.3](https://www.php.net/downloads.php?os=windows&osvariant=windows-downloads&version=8.3) as a zip file under the thread safe category. Then extract the contents of the zip to a folder, and add the path to that folder to your path system variable. It's suggested that one extracts the contents of the zip to a folder called `php`, which can be put at `C:\php` for simplicity. You can then add `C:\php` to your path system environment variable.

------------- 

Verify you have PHP installed correctly. Submitty's current setup uses PHP 8.3.

```bash
php -v
```
