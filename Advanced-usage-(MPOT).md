Consider this section as an extension of the Advanced usage section in the regular speedtest documentation.  
Here we'll focus mostly on how the server selector can be used if you want to make a custom frontend instead of adapting one of the examples.

### Server selector
First, import the server selector.
```html
<script type="text/javascript" src="server_selector.min.js"></script>
```

Then, declare your list of servers like in the previous section:
```js
var SPEEDTEST_SERVERS=[
	{
		name:"Backend 1",
		server:"http://backend1.myspeedtest.net/",
		dlURL:"garbage.php",
		ulURL:"empty.php",
		pingURL:"empty.php",
		getIpURL:"getIP.php"
	},
	{
		name:"Backend 2",
		server:"http://backend2.myspeedtest.net/",
		dlURL:"garbage.php",
		ulURL:"empty.php",
		pingURL:"empty.php",
		getIpURL:"getIP.php"
	}
];
```

Now call the server selector and prepare the speedtest:
```js
var speedtestSettings={
	//optional: add additional speedtest settings here
};
fastSelectServer(SPEEDTEST_SERVERS,function(server){
	if(server!=null){ //found a server
		//configure speedtest to use the specified server
		speedtestSettings.url_dl=server.server+server.dlURL;
		speedtestSettings.url_ul=server.server+server.ulURL;
		speedtestSettings.url_ping=server.server+server.pingURL;
		speedtestSettings.url_getIp=server.server+server.getIpURL;
		speedtestSettings.telemetry_extra=JSON.stringify({server:server.name}); //add server name as extra data in the telemetry
		//update the UI
	}else{ //all servers were unreachable
		//show an error
	}
});
```
The callback function is called with a `server` parameter. This parameter is either one of the servers in your list or `null` if all of them were down.

___Note___: the function `selectServer` can also be used, but `fastSelectServer` is generally better because it's parallel.

Finally, start the speedtest (possibly in response to the user pressing a start button):
```js
w.postMessage('start '+JSON.stringify(speedtestSettings));
```
Where w is the speedtest worker, already configured as explained in the documentation for the regular version of the speedtest.

### New parameters for the speedtest worker
In addition to all the test parameters of the regular version, the MPOT version has 1 additional advanced setting that should not be changed (yet).

* ___xhr_ul_sendPostRequestBeforeStartingTest___: if set to true, an empty POST request is sent before starting the upload test. This works around some bugs related to CORS headers in some browsers, but the upload test will take slightly longer to start.
	* Default: `true`
