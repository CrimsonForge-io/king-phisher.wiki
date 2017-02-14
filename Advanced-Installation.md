#TLDR
## Linux Quick Install
For quick install on [Supported Linux Operating Systems](#install-script-supported-flavors)
```bash
wget -q https://github.com/securestate/king-phisher/raw/master/tools/install.sh && \
sudo bash ./install.sh
```
## Windows Installation
Download the [Latest Release Here][releases]

# Overview
The King Phisher Server is only supported on Linux. The King Phisher
Client is supported on both Windows and Linux. Windows installation executable are
available from the [releases page][releases].

An installation script is available to automate the process on supported
versions of Linux. Instructions on how it can be used are
[Linux Install Steps](#linux-install-steps) section. It is highly recommended
that users ensure that the system clock and timezone are set accurately on both
the client and server.

King Phisher uses a client server architecture. The ```KingPhisherServer```
application runs as a daemon on the phishing server. The ```KingPhisher```
client file is meant to connect to the daemon over SSH from a remote system. The
server must be running SSH and allow ports to be forwarded. The client after
connecting, communicates via RPC to the server through the encrypted SSH tunnel.

Additionally, the user logging in with the King Phisher Client will require a
valid local account on the King Phisher Server. The King Phisher Server provides
its own HTTP server and does not require an additional one such as Apache, or
Nginx. Running an additional server such as Apache or Nginx will likely result
in a conflict in when trying to bind to a default port.

### Recommended Minimum Requirements
It is recommended that King Phisher be run on a system which exceeds the host
operating systems minimum requirements. At this time a minimum of 2048 MB of RAM
and at least a CPU with 2 cores running at 1.5 GHz is sufficient. Furthermore
the hard disk should have additional space on top of the host OS recommendations
for the installation of required packages. For the client it is recommended that
the display support a minimum resolution of 1024x800.

Recommended Linux Flavors:
 * King Phisher Server - [Ubuntu Server LTS](http://www.ubuntu.com/download/server)
 * King Phisher Client - [Ubuntu GNOME](https://ubuntugnome.org/download/)

### Install Script Supported Flavors
| Linux Flavor | Client Support | Server Support |
|:-------------|:--------------:|:--------------:|
| BackBox      | yes            | yes            |
| CentOS       | no             | yes            |
| Debian       | yes            | yes            |
| Fedora       | yes            | yes            |
| Kali         | yes            | yes            |
| Ubuntu       | yes            | yes            |

## Linux Install Steps

The following steps walk through advanced steps of installing King Phisher on Linux into a
self contained directory. Installing King Phisher into ```/opt/king-phisher```
is recommended.

```bash
cd /opt/ # or your desired installation directory
git clone https://github.com/securestate/king-phisher.git
```

King Phisher comes with an install script for a convenient installation process.
It will handle installing all of the operating system dependencies, the required
Python packages, and basic configuration. The automated install scripts supports
a limited set of [Linux flavors][operating-systems]. To request that one be added, please open a
support ticket.

After cloning the repository run the install.sh script that is in the tools
directory as such: ```sudo tools/install.sh```. This will download all the
required packages and set up a default server configuration. The automated
installation process may take up to 20 minutes to complete depending on
the speed at which packages are downloaded. The ```tools/install.sh``` script has
[additional options](#install-script-options)

```bash
cd king-phisher
sudo tools/install.sh
```

**WARNING:** If installing the server component of King Phisher, the automated
install script will use the template configuration file which specifies SQLite
as the database backend. It is highly recommended that PostgreSQL be used over
SQLite to support future database upgrades. For more information on selecting
and configuring a database backend, please see the
[wiki][wiki].

### Install Script Options
The installation script supports a number of command line options. The latest of
which can be viewed by running `tools/install.sh --help`. These options can be
used to (for example) install King Phisher client or server components from
another automation tool such as Ansible.

Install only King Phisher Client
```bash
tools/install.sh --skip-server
```

Install only King Phisher Server
```bash
tools/install.sh --skip-client
```

#### Install Script Environment Variables
Certain environment variables can also be set to change the default behaviour of
the installation script. Command line options take priority over environment
variables.

| Variable Name               | Description                       | Default           |
|:----------------------------|:----------------------------------|:-----------------:|
| KING\_PHISHER\_DIR          | The base directory to install to  | /opt/king-phisher |
| KING\_PHISHER\_SKIP\_CLIENT | Skip installing client components | **NOT SET**       |
| KING\_PHISHER\_SKIP\_SERVER | Skip installing server components | **NOT SET**       |

Variables which are not set by default are flags which are toggled when defined.
For example to skip installing client components the following command could be
used: ```KING_PHISHER_SKIP_CLIENT=x tools/install.sh```


[beta-testing]: https://github.com/securestate/king-phisher/wiki/Updating-King-Phisher#beta-testing
[downloads-status]: https://img.shields.io/github/downloads/securestate/king-phisher/total.svg?style=flat-square
[minimum-req]: https://github.com/securestate/king-phisher/wiki/Advanced-Installation#recommended-minimum-requirements
[readme]: https://github.com/securestate/king-phisher/blob/master/README.md
[releases]: https://github.com/securestate/king-phisher/releases
[videos]: https://securestate.wistia.com/projects/laevqz2p29
[wiki]: https://github.com/securestate/king-phisher/wiki