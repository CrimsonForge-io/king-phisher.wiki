# Getting Started
## Installing King Phisher
See the [INSTALL file](/securestate/king-phisher/blob/master/INSTALL.md) for
instructions on setting up both the King Phisher client and server.  Windows
executables are available from the GitHub
[releases page](https://github.com/securestate/king-phisher/releases).

## Post Install
After King Phisher has been installed, the server must be started before the
client can connect. The King Phisher client connects over SSH to the server for
communication. The SSH service must be installed, configured and started
independently of the provided King Phisher install script. When the client
is started it will prompt the user for credentials. These credentials are the
same as the user would use to authenticate to the server using SSH.

### SSH Keyed Authentication
The King Phisher client will automatically use an SSH key that is available
from the users environment. If the user has multiple SSH keys then one can be
specified in the ```~/.king_phisher.json``` file under the
```ssh_preferred_key``` setting like:
```"ssh_preferred_key": "11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff:00",```

The command ```ssh-add -l``` can be used to list the available keys for the
current user.

### Database
The server needs to be configured to with a database connection which is used
store campaign information. Starting in version 0.1.6, postgresql is the
recommended backend. See the [[Database Wiki Page|Database]] for more
details.

## SMTP Server
In order for the King Phisher client to send emails it needs to be configured
with an SMTP server. This SMTP server should be an open relay that the client
can connect to. It is recommended that a private open relay be installed and
used for this purpose. The King Phisher client can be configured to connect to
a private SMTP server by using SSH port forwarding.
