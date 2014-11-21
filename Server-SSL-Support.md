# Server SSL Support
Starting in version 0.1.7 King Phisher support serving pages over SSL. This is very helpful for both security as credentials are collected as well as making the site look more legitimate. To enable SSL, both the server and client configurations need to be updated.

## Server Configuration Changes
To enable SSL the server configuration file needs to have the following settings configured:
```
server:
  address:
    host: 0.0.0.0
    # set the port to 443, the default port for https
    port: 443
...
  # specify the path to the certificate file
  ssl_cert: /path/to/ssl.crt
  # specify the path to the SSL key file
  ssl_key: /path/to/ssl.key
```

## Client Configuration Changes
Each client using King Phisher will need to make changes to their configuration file. Open the client JSON configuration file in ```$HOME/.king_phisher.json``` and update the server_remote_port and server_use_ssl settings to reflect the values below:
```
    "server_remote_port": 443,
    "server_use_ssl": true,
```