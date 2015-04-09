## Installing Rspamd from packages

### Arch, CentOS, Debian, Fedora, openSUSE, SLE, Ubuntu

The recommended way to install Rspamd is using binary packages from [our project on the openSUSE build service](https://software.opensuse.org/download.html?project=home%3Acebka&package=rspamd) which is expected to always offer the best available version. See this page for installation instructions appropriate to your platform.

Rspamd is also available in Debian's [testing](https://packages.debian.org/source/testing/rspamd) and [unstable](https://packages.debian.org/source/unstable/rspamd) distributions and the universe repository in [some versions](http://packages.ubuntu.com/search?keywords=rspamd&searchon=names&suite=all&section=all) of Ubuntu.

### Other operating systems

FreeBSD users can install Rspamd from [ports](http://www.freshports.org/mail/rspamd/).

Users of NetBSD (and other systems with pkgsrc) can use [pkgsrc](http://pkgsrc.se/mail/rspamd).

OSX users can install from [MacPorts](https://trac.macports.org/browser/trunk/dports/mail/rspamd/Portfile).

## Running Rspamd

### Platforms with systemd (Arch, CentOS 7, Debian Jessie, Fedora, openSUSE, SLE)

To enable run on startup:
`systemctl enable rspamd.socket`

To start once:
`systemctl start rspamd.socket`

Rspamd will be started on-demand, so to simulate this you could run:
`rspamc stat`

### Ubuntu, Debian Wheezy

To enable run on startup:
`update-rc.d rspamd defaults`

To start once:
`/etc/init.d/rspamd start`

### CentOS 6

To enable run on startup:
`chkconfig rspamd on`

To start once:
`/etc/init.d/rspamd start`