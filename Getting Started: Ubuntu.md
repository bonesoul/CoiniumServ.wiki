You need at least mono 3.x series to be able to build & run CoiniumServ.

###### Build process

```bash
sudo apt-get install git-core mono-complete
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
cd build/extra
./build-mono-debug.sh 
```

###### Ubuntu 14.04 (Trusty Tahr)

You can simply use our ubuntu installer script;

```bash
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/contrib/installers/ubuntu.sh | bash
```

###### Other Ubuntu versions

You have to install mono 3.x series first by following the instructions over;
* https://launchpad.net/~directhex/+archive/monoxide
* http://software.opensuse.org/download/package?project=home:tpokorra:mono&package=mono-opt

####### Ubuntu 13.10 (Saucy)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu saucy main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu saucy main 
```

Then follow the steps
```bash
sudo apt-get update
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/contrib/installers/ubuntu.sh | bash
```

####### Ubuntu 13.04 (Raring)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu raring main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu raring main 
```

Then follow the steps
```bash
sudo apt-get update
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/contrib/installers/ubuntu.sh | bash
```

####### Ubuntu 12.04 (Precise)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu precise main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu precise main 
```

Then follow the steps
```bash
sudo apt-get update
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/contrib/installers/ubuntu.sh | bash
```

####### Ubuntu 10.04 (Lucid)

Add repository to /etc/apt/sources.list
```
deb http://ppa.launchpad.net/directhex/monoxide/ubuntu lucid main 
deb-src http://ppa.launchpad.net/directhex/monoxide/ubuntu lucid main 
```

Then follow the steps
```bash
sudo apt-get update
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/contrib/installers/ubuntu.sh | bash
```