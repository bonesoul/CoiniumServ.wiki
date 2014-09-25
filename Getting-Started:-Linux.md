# Requirements

* mono __3.2.x+__
* git

### Mono

Follow the instructions over [here](http://www.mono-project.com/download/#download-lin) to install mono on your system.

### Getting the sources

Once you have mono installed, you can download the sources using git;

```bash
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
```

### Building

```bash
cd build/release
./build.sh
```bash