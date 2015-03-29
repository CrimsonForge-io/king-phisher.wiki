## Keyboard Shortcuts
The King Phisher client offers a number of key board shortcuts for quick and
convenient access to useful operations. The latest keyboard shortcuts are
listed in the [technical documentation](http://king-phisher.readthedocs.org/en/latest/client/key_shortcuts.html)

## Text Tables
Tables of text are used throughout the client for displaying a variety of useful
information. Users can copy information out of the table by selecting the
desired row and using right click to open the context menu. Copying information
out of rows using ```Ctrl+C``` works as well.

## Setting An SFTP Client
The client can be configured to launch an external SFTP client which can be
helpful for uploading content to the King Phisher server. By default, Filezilla
is configured as the SFTP client and will be used if it is available. An
arbitrary SFTP program can be configured by setting the value of
```sftp_client``` in the client config file.

### SFTP Client Arguments
Variables are available for use in the command used to launch the SFTP client.
When used variables must be surrounded by brakets such as:
```filezilla sftp://{username}@{server}/```.

The following variables are available:

| Name     | Value                                    |
|----------|------------------------------------------|
| server   | The King Phisher server to connect to.   |
| username | The user that is logged into the server. |
| web_root | The web root directory on the server.    |
