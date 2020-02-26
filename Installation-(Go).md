## Requirements

- Go 1.13+ (or use prebuilt binary)
- [A Go compatible platform](https://github.com/golang/go/wiki/MinimumRequirements)

*Note:* Prebuilt binaries are not available yet.

## Build from source

### Clone the repository

```
# Clone the repository
$ git clone https://github.com/librespeed/speedtest
$ cd speedtest
# Switch to `go` branch
$ git checkout -b go
```

### Build

The following example will use 64-bit Linux as the operating system. Use the correct `GOOS` and `GOARCH` value for your
OS and system architecture.

```
$ GOOS=linux GOARCH=amd64 go build -o speedtest-backend main.go
```

### Deploy

Copy the compiled binary `speedtest-backend` (or `speedtest-backend.exe` for Windows), `settings.toml` and the `assets` directory to the destination server/directory.

```
# Assume we will put the files under ~/speedtest
$ mkdir ~/speedtest
$ cp -r speedtest-backend settings.toml assets ~/speedtest
```

### Configure

Configure your LibreSpeed backend by editing the `settings.toml` file. Comments on each option and their default (sane) values are already given in the included file.

```
# bind address
bind_address="127.0.0.1"
# backend listen port
listen_port=8989
# download test chunks
download_chunks=4
# ipinfo.io API key, if applicable
ipinfo_api_key=""
# distance unit used in frontend, available options: M (miles), K (kilometers), N (nautical miles)
distance_unit="K"

# password for logging into statistics page
statistics_password="PASSWORD"
# redact IP addresses
redact_ip_addresses=false

# database type for statistics data, currently supports: bolt, mysql, postgresql
database_type="bolt"
database_hostname=""
database_name=""
database_username=""
database_password=""

# if you use `bolt` as database, set database_file to database file location
database_file="speedtest.db"
```

If you're planning to use PostgreSQL or MySQL as a telemetry result backend, make sure to create the corresponding database and import the schema file under `database/postgresql` or `database/mysql` directory.

For easier deployment, use BoltDB (`bolt`) should suffice.

### Run

After making changes to `settings.toml`, run the compiled binary:

```
$ cd ~/speedtest
$ ./speedtest-backend
```

The web server should listen on port `8989` by default. If you have changed `bind_address` or `listen_port` in the config, access the backend by the configured `address:port`.

### Test

You can now access the backend via `http://127.0.0.1:8989/example-singleServer-full.html` (or the address and port you have defined in `settings.toml`. 

If you plan to use another frontend example, make sure to add the server to the `Speedtest` object in JavaScript (inlined within the HTML examples), and put the resulting HTML into the `assets` directory.

If you want to access a default page via `http://127.0.0.1:8989/` directly (without the long filename), simply rename the default page to `index.html` and put it into the `assets` directory.

### Reverse proxy (Nginx, etc.)

If you plan to use a reverse proxy in front of the LibreSpeed backend, make sure you pass the real client IP to the backend (usually by `X-Real-IP`, `X-Forwarded-For` and friends), or else the client's IP on the speed test page would always be the address of your Nginx host.