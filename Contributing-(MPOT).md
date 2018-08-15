Just like the regular version, this is an open source project and you are free to make changes.

If you make changes to the speedtest worker or the server selector, these are the commands to rebuild the minified versions using [UglifyJS](https://github.com/mishoo/UglifyJS2):
```
uglifyjs -c -o speedtest_worker.min.js -- speedtest_worker.js
uglifyjs -c -o server_selector.min.js -- server_selector.js
```
