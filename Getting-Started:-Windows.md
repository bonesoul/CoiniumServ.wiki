### Requirements

- [git](http://msysgit.github.io/)
- [Visual Studio 2013](http://www.visualstudio.com/)

### Getting the sources

You can download the sources using git;

```bash
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
```

### Building

Once you got the sources, you can compile on Windows using Visual Studio. First navigate to sources folder and open the CoiniumServ.sln in build\ folder.

![](http://i.imgur.com/yjtgmTW.png)

Set build mode to either _Debug_ or _Release_ though you are advised to use **Release** mode for production environments. Use the Build ~ Build Solution (F6) menu to start compiling the sources.

![](http://i.imgur.com/t3s9G7A.png)

You can find the executables in either bin\Release or bin\Debug folder (based on the mode you selected).

![](http://i.imgur.com/q3bKqN7.png)

Then you have to [configure](https://github.com/CoiniumServ/CoiniumServ/wiki/Configuration) the server to get it working.

#### Video Guide

Check the video guide below for installation instructions

[![](http://img.youtube.com/vi/9B3GoRzs3ww/sddefault.jpg)](http://www.youtube.com/watch?v=9B3GoRzs3ww)