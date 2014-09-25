You need at least mono 3.x series to be able to build & run CoiniumServ.

###### Build process

```bash
sudo apt-get install git-core mono-complete
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
cd build/release
./build.sh
```

###### Ubuntu 14.04 (Trusty Tahr)

You can simply use our ubuntu installer script;

```bash
sudo apt-get install git-core mono-complete
```

###### Other Ubuntu versions

You have to install mono 3.x series first by following the instructions over [here](https://launchpad.net/~directhex/+archive/monoxid) and [here](http://software.opensuse.org/download/package?project=home:tpokorra:mono&package=mono-opt).

####### Ubuntu 13.10 (Saucy)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu saucy main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu saucy main 
sudo apt-get update
sudo apt-get install git-core mono-complete
```

####### Ubuntu 13.04 (Raring)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu raring main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu raring main 
sudo apt-get update
sudo apt-get install git-core mono-complete
```

####### Ubuntu 12.04 (Precise)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu precise main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu precise main 
sudo apt-get update
sudo apt-get install git-core mono-complete
```
####### Ubuntu 10.04 (Lucid)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu lucid main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu lucid main 
sudo apt-get update
sudo apt-get install git-core mono-complete
```