# Server SSL Support
Starting in version 0.1.7 King Phisher support serving pages over SSL. This is very helpful for both security as credentials are collected as well as making the site look more legitimate. To enable SSL, the server needs some configuration changes to be made.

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
When the client logs in to the King Phisher server they will need to specify the HTTP port and enable SSL in the login dialog. The HTTP port will be the same value as was specified in the server's configuration file under the address section.