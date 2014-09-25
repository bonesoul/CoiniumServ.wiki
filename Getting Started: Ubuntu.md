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

###### More

For detailed installation instructions check;
* http://www.mono-project.com/download/#download-lin
* https://launchpad.net/~directhex/+archive/monoxid