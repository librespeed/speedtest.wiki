This speedtest supports several configurations.
* [PHP](https://github.com/adolfintel/speedtest/wiki/Installation-(PHP))
  * [With docker](https://github.com/adolfintel/speedtest/wiki/Installation-(PHP-Docker))
  * [CentOS 7 with PHP7](https://github.com/adolfintel/speedtest/wiki/Installation-(CentOS-7-with-PHP7))
* [Node.js](https://github.com/adolfintel/speedtest/wiki/Installation-(Node.js))
* [Without a backend](https://github.com/adolfintel/speedtest/wiki/Installation-(No-backend))

### Ipinfo.io
If you expect to serve more than ~500 tests per day, you will need to sign up to [ipinfo.io](https://ipinfo.io) and edit `getIP_ipInfo_apikey.php` to set your access token.

### Important notice on backwards compatibility
__Do NOT link any file from github or fdossena.com directly into your HTML file.__

A lot of web developers think that referring to the latest version of a library in their project is a good thing. It is not.  
Things may change and I don't want to break your project, so do yourself a favor, and keep all files on your server.  
You have been warned.
