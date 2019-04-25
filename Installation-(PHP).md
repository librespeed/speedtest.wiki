## Requirements
* A server with a fast connection (at least 100 Mbps recommended)
* Apache 2 or IIS (also reported working with nginx but untested), configured to accept large POST requests (up to 20 megabytes). Default settings are fine.
* PHP 5.4 or newer (works with PHP 7). OpenSSL and its PHP module must also be installed. This is usually done automatically when PHP is installed. 
* If you want to use telemetry, some type of database is required. Options for this are be discussed in the [telemetry section](https://github.com/adolfintel/speedtest/wiki/Telemetry-(PHP-only)).
* If you want to use the results sharing feature, FreeType2 and its PHP module must also be installed, if it's not already installed by your distro

## Quick installation videos
* [Debian 9.0 with Apache](https://fdossena.com/?p=speedtest/quickstart_deb.frag)
* [Windows Server 2016 with IIS](https://fdossena.com/?p=speedtest/quickstart_win.frag)

## Installation
First, download the speedtest. You can either download the zip file and extract it, or clone this git repository: ```https://github.com/adolfintel/speedtest.git```

To install the test on your server, upload the following files to it:

* `speedtest_worker.min.js`
* `garbage.php`
* `getIP.php`
* `empty.php`
* one of the examples

__Important:__ keep all the files together; all paths are relative to the js file

__Important:__ If you expect to serve more than ~500 tests per day, you will need to sign up to [ipinfo.io](https://ipinfo.io) and edit `getIP_ipInfo_apikey.php` to set your access token. IpInfo.io has kindly offered free access to their APIs for users of this project; if you're interested, contact me at [info@fdossena.com](mailto:info@fdossena.com) and provide a description of what you intend to do with the project, and you'll get the API key. This is only required if you intend to use ISP and distance detection.

__Important:__ Make sure PHP is allowed to write to the directory where you're instaling the speedtest because getIP.php needs to create a cache file to improve performance.