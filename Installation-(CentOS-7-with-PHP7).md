# Prerequisites
## Apache
1. Install the Apache2 package: `yum install httpd`

## PHP
CentOS 7 ships with PHP 5.4 out of the box. If you want or need to use a newer PHP version, you can install it from an external repo such as the [IUS repository](https://ius.io/GettingStarted). In this example we'll install PHP 7.2, other versions are available in the same repo if needed.

1. Install the EPEL repository: yum install epel-release
2. Subscribe to the IUS repository by installing the repo RPM: `yum install https://centos7.iuscommunity.org/ius-release.rpm`
4. Install the PHP packages: `yum install -y php72u-cli php72u-common php72u-json mod_php72u`
5. Restart Apache to use the new PHP: `systemctl restart httpd`
6. Verify the correct PHP version is being used: `php -v`

Newer versions of Apache can also be installed from IUS if desired.

**NOTE**: the IP address display feature will not function if `php72u-json` is not installed!

# Installation
1. Download the zip file and extract it, or clone the git repository: https://github.com/adolfintel/speedtest.git
2. Create a folder `speedtest` in `/var/www/html/` and copy the following files there:
```
speedtest_worker.min.js
garbage.php
getIP.php
empty.php
example-basic.html   # or whichever example file you want
```
3. Rename the example file in `/var/www/html/speedtest` to `index.html`
4. If firewalld is enabled, you may need to add an exception (don't forget to reload!):
```
firewall-cmd --add-service=http --permanent --zone=public
firewall-cmd --reload
```
5. Browse to `http://<your-server-ip>/speedtest`