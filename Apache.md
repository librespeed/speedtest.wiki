To expose the locally running service to the internet you need to configure a reverse proxy.
Depending on how you run the service (Docker, Go binary) you need to change the port in the config below.

You also need to obtain a SSL certificate from for example Let's Encrypt.

```
<VirtualHost *:443>
  ServerName librespeed.example.org
  Protocols h2 h2c http/1.1
  ProxyRequests Off
  ProxyPreserveHost On

  ErrorLog /dev/null
  CustomLog /dev/null combined

  SSLEngine On
  SSLCertificateFile /path/to/fullchain.pem
  SSLCertificateKeyFile /path/to/privkey.pem
  SSLCertificateChainFile /path/to/chain.pem

  <Location />
    ProxyPass http://127.0.0.1:<port>/
    ProxyPassReverse http://127.0.0.1:<port>/
  </Location>

</VirtualHost>
```