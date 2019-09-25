
## Requirements
* A server with a fast connection (at least 100 Mbps recommended)
* nodeJS (tested with 8.10)
* npm or yarn

__Note__: [prebuilt packages](https://github.com/librespeed/speedtest/wiki/Using-prebuilt-NodeJS-Binaries) are available for Windows, macOS and Linux. No installation is required for these.

#### Linux:
1. Install git by executing `sudo apt install git`
2. Clone the repo and enter the directory: `git clone https://github.com/librespeed/speedtest.git && cd speedtest && git checkout node`
3. Install the node dependencies by executing `npm i` or `yarn` (depending on which Package Manager you use)
4. Start the Speedtest Server: `node Speedtest.js`

#### macOS
1. Start the Terminal
2. Install git via [brew](http://brew.sh): `brew install git` (If you have XCode installed, git should already be installed. Try `git --version`)
3. Clone the repo and enter the directory: `git clone https://github.com/librespeed/speedtest.git && cd speedtest && git checkout node`
4. Install the node dependencies by executing `npm i` or `yarn` (depending on which Package Manager you use)
5. Start the Speedtest Server: `node Speedtest.js`

#### Windows
1. Install git via [Git For Windows](https://gitforwindows.org/)
2. Open git bash
2. Clone the repo and enter the directory: `git clone https://github.com/librespeed/speedtest.git && cd speedtest && git checkout node`
3. Install the node dependencies by executing `npm i` or `yarn` (depending on which Package Manager you use)
4. Start the Speedtest Server: `node Speedtest.js`

## Next steps:
* [Using PM2 to keep the instance running](https://github.com/librespeed/speedtest/wiki/Using-PM2-to-keep-the-Node-Server-running)
