#### Ubutu

You at least need mono 3.x series to be able to build & run CoiniumServ.

###### Build process

```
sudo apt-get install git-core mono-complete
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
cd build
./build-mono.sh 
```

###### Ubuntu 14.04

You can simply use our ubuntu installer script;

```
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/assets/installer/ubuntu.sh | bash
```

Alternatively you can  follow these steps manually;