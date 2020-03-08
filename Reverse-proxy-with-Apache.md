To expose the locally running service to the internet you need to configure a reverse proxy.
Depending on how you run the service (Docker, Go binary) you need to change the port in the config below.

You also need to obtain a SSL certificate from for example Let's Encrypt with [certbot](https://certbot.eff.org/instructions).

```
# IPv4
<VirtualHost Your.Public.IPv4.Address:443>
  ServerName librespeed.example.org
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


# IPv6
<VirtualHost [Your:Public:IPv6::Address]:443>
  ServerName librespeed.example.org
  ProxyRequests Off
  ProxyPreserveHost On

  ErrorLog /dev/null
  CustomLog /dev/null combined

  SSLEngine On
  SSLCertificateFile /path/to/fullchain.pem
  SSLCertificateKeyFile /path/to/privkey.pem
  SSLCertificateChainFile /path/to/chain.pem

  <Location />
    ProxyPass http://[::]:<port>/
    ProxyPassReverse http://[::]:<port>/
  </Location>
</VirtualHost>
```