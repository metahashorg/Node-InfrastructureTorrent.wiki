Please pay attention that this package can **ONLY** be installed on devices running **UBUNTU 18**.

In order to run Infrastructure torrent node you have to do the following:
1. `apt install libgoogle-perftools4` (this library is required for installing this particular deb package)
2. `wget LINK` (Please, put in here the link to the latest [released](https://github.com/metahashorg/Node-InfrastructureTorrent/releases) version. For version 1.0 [LINK](https://github.com/metahashorg/Node-InfrastructureTorrent/releases/download/v1.0/metahash-torrent_1.0.deb))
3. `dpkg i- NAME OF THE FILE` (NAME OF THE FILE - the deb package’s current name , for v 1.0: `metahash-torrent_1.0.deb`)
4. `cd /opt/torrent`
5. `./torrent.sh start`

Core functions of the torrent.sh script: 

`./torrent.sh start`

`./torrent.sh stop`

`./torrent.sh status`

How to view Infrastructure torrent node’s log file:

`cd /opt/torrent`

`tail -f torrent.log`