Like the regular version, PHP is not mandatory for the backends, other backends can be written. Everything explained in the documentation for the regular version of the speedtest still applies, but in addition to that, it's mandatory for this version that the following CORS headers are sent by all the replacements:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST
```

The URLs for the replacements go in the `dlURL`, `ulURL`, `pingURL` and `getIpURL` fields in the list of test servers.
