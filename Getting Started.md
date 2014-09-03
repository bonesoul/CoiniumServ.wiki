## Requirements

CoiniumServ is an platform-agnostic software which can either run over [mono](http://www.mono-project.com/) or [.net](http://www.microsoft.com/net). To get CoiniumServ running, all you have to do is ensuring you do have either mono or .net installed on your system;

* Linux/Unix over [mono](http://www.mono-project.com/).
* MacOS over [mono](http://www.mono-project.com/).
* Windows over [.Net](http://www.microsoft.com/net).

Once you do have either mono/.net installed, you can then run CoiniumServ. You have basically two options; compiling from source or using a binary distribution.

## Binary Distribution

Check out the [releases](https://github.com/CoiniumServ/CoiniumServ/releases) page for latest release and download it your system. Our binary distributions can work on any platform including Windows, Linux and MacOS.

![](http://i.imgur.com/MDYxtOO.png)

Once you download the package, extract the contents to a suitable folder;

![](http://i.imgur.com/gnspINk.png)

Then you can simply run the **CoiniumServ.exe**

![](http://i.imgur.com/MhJkZxT.png)

Then you have to [configure](https://github.com/CoiniumServ/CoiniumServ/wiki/Configuration) the server to get it working.

## Compiling from source

If you like you can get the sources of the project and compile yourself.

### Requirements

* Windows - [Visual Studio](http://www.visualstudio.com/)
* Linux / MacOS - [mono](http://www.mono-project.com/)
* Git (optional - as you can also download the source files from releases page directly too)

### Getting sources

```bash
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
```

Once you got the sources, follow the appropriate guide below;

  * [Windows](https://github.com/CoiniumServ/CoiniumServ/wiki/Getting-Started:-Windows)
  * [Linux](https://github.com/CoiniumServ/CoiniumServ/wiki/Getting-Started:-Linux) - [Ubuntu](https://github.com/CoiniumServ/CoiniumServ/wiki/Getting-Started:-Ubuntu)
  * [MacOS](https://github.com/CoiniumServ/CoiniumServ/wiki/Getting-Started:-MacOS)

Then you have to [configure](https://github.com/CoiniumServ/CoiniumServ/wiki/Configuration) the server to get it working.