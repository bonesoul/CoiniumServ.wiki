You need at least mono 3.x series to be able to build & run CoiniumServ. To do so, follow the instructions over [here](http://software.opensuse.org/download/package?project=home:tpokorra:mono&package=mono-opt).

Additionally you'll need to install git-core package. Once done, you can issue the following build process;

```bash
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
cd build/extra
./build-mono-debug.sh 
```

We have also detailed guides for [ubuntu](https://github.com/CoiniumServ/CoiniumServ/wiki/Getting-Started:-Ubuntu).