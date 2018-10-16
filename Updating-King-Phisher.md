## How To Update From Git
King Phisher uses the git version control system which is also the preferred method for updating. The following example will update users in between stable releases.

***Note*** If everything is up to date, the ```git pull``` command will exit with the message "Already up-to-date." and no further action is required.

### Version 1.11 and below

From the directory where King Phisher is installed:
```shell
[user@localhost king-phisher]$ git fetch origin
[user@localhost king-phisher]$ git pull
[user@localhost king-phisher]$ sudo python3 -m pip install -r requirements.txt
```

### Upgrading from version 1.11 to 1.12
In version 1.12 King Phisher has implemented `pipenv` to create a virtual python environment for King Phisher to run in. These changes require King Phisher to be reinstalled to install new dependency and update the King Phisher Server `systemd` service file.

From the directory where King Phisher is installed:
```shell
[user@localhost king-phisher]$ git fetch origin
[user@localhost king-phisher]$ git pull
[user@localhost king-phisher]$ sudo tools/install.sh
```

### Version 1.12 and up
After upgrading from 1.11 to 1.12 and you are already running in a `pipenv` for King Phisher.

```shell
[user@localhost king-phisher]$ git fetch origin
[user@localhost king-phisher]$ git pull
[user@localhost king-phisher]$ sudo ./KingPhisher --env-update
```

## Version Compatibility
For best results, both the client and server should be updated at the same time to ensure RPC API compatibility. If only one is updated, the client may display a dialog that the versions are incompatible if a major change has been introduced. Changes which break version compatibility exist but are not very common.

## Server Configuration
After updating the server component, additional settings may be required in the
configuration. The current configuration file can be validated using the command
`sudo ./KingPhisherServer --verify-config server_config.yml`. Required options
that are missing from the configuration will be listed in the output. Examples
of the required options can be found in the template [server configuration][1]
file. Edit the existing configuration file to add the missing settings.

### The GeoIP Database
The server uses the MaxMind GeoIP database for location lookups. This database
is not automatically updated and needs to be done manually to ensure that the
server has the latest and most accurate information. It is recommended to use a
GeoIP database that is no older than 4 to 8 weeks before running a new campaign.

To update the GeoIP database:
```shell
# stop the King Phisher server (if it is running)
[user@localhost king-phisher]$ sudo systemctl stop king-phisher.service
# run the server with the `--update-geoip-db` option
[user@localhost king-phisher]$ sudo ./KingPhisherServer --update-geoip-db server_config.yml
# restart the server with
[user@localhost king-phisher]$ sudo systemctl start king-phisher.service
```

## Beta Testing
King Phisher releases it's latest stable versions to the master branch however
this is done relatively infrequently to ensure stability. Public changes and
updates are generally staged in the dev branch for a period of testing. Users
that are interested in beta-testing the latest features, the dev branch 
should be checked out instead. Any issues found with the dev branch should be
reported by opening an [issue][2].

Due to the nature of the dev branch being used as a staging area for public
testing, it is likely to have minor issues. Please be patient as they are
addressed. Thoroughly testing King Phisher is an important part of releasing
stable versions.

*Thank you for beta testing!*

The procedure to checkout the dev branch for the first time is:
```shell
[user@localhost king-phisher]$ git fetch origin
[user@localhost king-phisher]$ git checkout -b dev origin/dev
# if installing for the first time or going from version <= 1.11 to dev run the tools/install.sh script
# else run KingPhisher --env-update to update the pipenv
[user@localhost king-phisher]$ sudo ./KingPhisher --env-update
```

After the dev branch has been checked out, it can be updated using the same
procedure described in the updating from
[[git section|Updating-King-Phisher#how-to-update-from-git]].

The changes in the beta branch are generally merged into the master branch every
2 to 6 weeks.

### Switching Back From Beta Testing
The procedure to switch back to the master branch is:
```shell
[user@localhost king-phisher]$ git checkout master
# at this point the master branch is in use but needs to be updated
[user@localhost king-phisher]$ git pull
[user@localhost king-phisher]$ sudo ./KingPhisher --env-update
```

[1]: https://github.com/securestate/king-phisher/blob/master/data/server/king_phisher/server_config.yml
[2]: https://github.com/securestate/king-phisher/issues
