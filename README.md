# CQPweb-Packages

Ready-to-install packages of **CQPweb**, the web interface to the IMS Open Corpus Workbench, for servers and for desktops, on both x86_64 and ARM.

One package installs CQPweb and sets it up: it installs CWB and CWB-Perl (from [Linguista/CWB-Packages](https://github.com/Linguista/CWB-Packages)) and the system's own web server, PHP and database, creates CQPweb's database and its folders, writes its configuration, and makes every service start again after each reboot. The administrator's password is asked for during setup and never shown.

It can be installed on a server, or on your own computer to run CQPweb locally.

**Status: being set up. No packages have been released yet.** The table below shows what each release will contain; a cell becomes a download link once that package is built and tested.

## Packages

| System | Version | Format | x86_64 | ARM (aarch64) | Install command |
|---|---|---|---|---|---|
| Debian | 12, 13 | .deb | not yet built | not yet built | to come |
| Ubuntu | 22.04, 24.04, 26.04 | .deb | not yet built | not yet built | to come |
| Linux Mint | 21, 22 | .deb (Ubuntu's) | not yet built | not applicable | to come |
| Fedora | 43, 44 | .rpm | not yet built | not yet built | to come |
| RHEL, Rocky Linux, AlmaLinux | 9, 10 | .rpm | not yet built | not yet built | to come |
| openSUSE | Leap 16, Tumbleweed | .rpm | not yet built | not yet built | to come |
| Arch Linux | rolling | .pkg.tar.zst | not yet built | not yet built | to come |
| macOS | 13 and newer | Homebrew formula (services by brew services) | not yet built (Intel) | not yet built (Apple Silicon) | to come |
| Windows | 10, 11 | via WSL (the Ubuntu package, systemd on, started at logon) | not yet built | not yet built | to come |

Each release also lists every file's sha256.

## What setup does

1. Installs CWB and CWB-Perl, and the system's web server, PHP (with the extensions CQPweb needs) and MariaDB or MySQL, through the system's own package manager.
2. Creates CQPweb's database and database user.
3. Creates the data, registry, upload and temporary folders, owned by the web server's user.
4. Writes CQPweb's configuration and the web server's site configuration.
5. Enables the web server, PHP-FPM (where used) and the database to start at boot, and checks that each one is enabled.
6. Prints the address of the new CQPweb and the commands that test it.

## Licences

- CQPweb: GNU General Public License, version 2 (`licences/CQPweb-LICENCE.txt`). Its bundled jQuery (MIT), d3 (BSD) and Linux Libertine font (GPL v2 with font exception) keep their own licences.
- CWB and CWB-Perl: see [Linguista/CWB-Packages](https://github.com/Linguista/CWB-Packages).
- The packaging scripts in this repository: GNU General Public License, version 2 or newer.

Every release carries the exact source it was built from.

CQPweb is developed by Andrew Hardie and the CWB development team: <https://cwb.sourceforge.io/cqpweb.php>. These packages are maintained by Scott Sadowsky and are not an official release of the CQPweb project.
