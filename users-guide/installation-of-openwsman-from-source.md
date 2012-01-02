# Installation of Openwsman from Source

Openwsman Source Repository

Openwsman uses GIT for Code version control. The Openwsman
repository is hosted at Sourceforge and provides read only access to
everyone and read/write access to developers. You can either view the
repository online on Sourceforge or using this site which keeps an
uptodate mirror of the SourceForge repository.

In order to access a GIT repository, you must install a special
piece of software called a GIT client. GIT clients are
available for most any operating system.

## GIT Access

This project's Sourceforge.net GIT repository can be checked
out through GIT with the following instruction set:

    git clone git://openwsman.git.sourceforge.net/gitroot/openwsman/openwsman

Information about accessing this GIT repository may be found
[[here|http://sourceforge.net/scm/?type=git&group_id=151841]]


## Browse the Subversion Tree

Though Subversion repositories are most commonly accessed using a
special piece of software called a Subversion client, we also provide
a web-based interface to view Subversion repositories. Browsing the
Subversion tree gives you a great view into the current status of this
project's code. You may also view the complete history of any file in
the repository.

[[Browse GIT Repository|http://openwsman.git.sourceforge.net/git/gitweb.cgi?p#openwsman/openwsman;a#tree]]

After checking out the project from GIT run

    ./bootstrap
in the Top directory and follow that by running

    ./configure <options>.
If you download a packaged version (a compressed tar), then there is
no need to run ./autoconfiscate and you will be able to run the
configuration script directly.

## Installation

After all packages are installed, compile the source and install (make
and then make install).

To be able to put the configuration files under `/etc/openwsman`, run
the configure script with the `--sysconfdir` option using the value
/etc. If this option is not used, the default will be under PREFIX
(/usr/local/etc ).
