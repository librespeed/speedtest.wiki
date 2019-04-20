We have to distinguish between 2 types of servers:
* Frontend server: This is the server that hosts the test UI, the JS files, and optionally the telemetry and results stuff. There is only 1 of these and it's the server that your clients will first connect to. This web server doesn't need a fast CPU or internet connection, since it's only transferring a few kilobytes of data to run the test.
* Test backends: These are the servers that are used to perform the test. There can be 1 or more of these, and they only host the PHP files to run the test (or the replacements if you're not using PHP). These web servers must be as fast as possible. At least 100mbps of bandwidth is recommended.

PHP 5.4 or newer is required on all servers. OpenSSL and its PHP module must be installed on the backends. Some type of database (mysql/sqlite/postgresql) must be installed on the frontend server to use the telemetry. FreeType2 and its PHP module must be installed on the frontend to use results sharing.

### Download the latest version of the MPOT branch
The download contains 2 folders named `Frontend` and `Test backends`.

### Frontend server
To install the frontend for the speedtest, copy these files from the `Frontend` folder to your frontend server:
* `speedtest_worker.js`
* `server_selector.js`
* one of the examples
* the `telemetry` and `results` folders if you want to use telemetry

### Backend servers
Each backend server for the speedtest needs the following files from the `Test backends` folder:
* empty.php
* garbage.php
* getIP.php

If you expect to serve more than ~500 tests per day, you will need to sign up to [ipinfo.io](https://ipinfo.io) and edit `getIP_ipInfo_apikey.php` to set your access token.

Alternatively, if you're not using PHP, you'll need your replacements here.

### Configuring the frontend for your backend servers
The examples already contain everything you need to get started. All you have to do is remove the demo servers and replace them with your backends.

___Important___:
* You can't mix HTTP with HTTPS: if the frontend uses HTTP, you can only connect to HTTP backends; if the frontend uses HTTPS, you can only connect to HTTPS backends; you can't have some HTTP backends and some HTTPS backends
* If you're using HTTPS, all servers must have valid certificates or the browser will refuse to connect
* If your frontend supports both HTTP and HTTPS, declare your backends twice, once with HTTP and once with HTTPS

The examples contain a list of servers expressed as a JS object array called `SPEEDTEST_SERVERS`.  
The first thing to do is remove the demo servers (you'll see that there are 4 of them, 2 HTTP and 2 HTTPS) and put your own servers.

The list looks like this:
```js
var SPEEDTEST_SERVERS=[
	{...server1...},
	{...server2...},
	...
	{...serverN...}
];
```
Be very careful with the commas.

Each element in the list must have the following elements:
* `name`: a string with a user friendly name for this server. Example: `Milano, IT`
* `server`: the full URL to your server, ___with a / at the end___. Example: `http://backend1.myspeedtest.net/`
* `dlURL`: the path on your server where the download test can be performed. Default: `garbage.php`
* `ulURL`: the path on your server where the upload test can be performed. Default: `empty.php`
* `pingURL`: the path on your server where the ping test can be performed. Default: `empty.php`. This is also used by the server selector to check the ping to your server.
* `getIpURL`: the path on your server where the IP and optionally ISP info can be retrieved. Default: `getIP.php`

None of these parameters can be omitted in any of the servers or the test.

Example:
```js
{
	name:"Milano, IT",
	server:"http://backend1.myspeedtest.net/",
	dlURL:"garbage.php",
	ulURL:"empty.php",
	pingURL:"empty.php",
	getIpURL:"getIP.php"
}
```
