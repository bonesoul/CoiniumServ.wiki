# Support & Issues

Do not create issue reports over our project page if you can't get it working. Please only use [issues](https://github.com/CoiniumServ/CoiniumServ/issues) page for actual bugs & feature requests.

If you can't get it working, try support methods [here](https://github.com/CoiniumServ/CoiniumServ#support) and remember that we also provide [paid support & consulting services](https://github.com/CoiniumServ/CoiniumServ#consulting).

# Introduction

This guide will help you get through configuring CoiniumServ server and getting it working. If you have still not installed it on your system, start by reading our [getting started](https://github.com/CoiniumServ/CoiniumServ/wiki/Getting-Started) guide. This guide assumes you already completed the steps related to getting the project & compiling.

# Configuration files

Once you got the project compiled, you have to first arrange configuration files. 

## Locating configuration files

Let's assume that you have downloaded CoiniumServ to 
```shell
/home/bonesoul/Desktop/CoiniumServ
```
Your config files will exist in one of the following locations based on the mode you compiled the project;
```shell
/home/bonesoul/Desktop/CoiniumServ/bin/Debug/config
/home/bonesoul/Desktop/CoiniumServ/bin/Release/config
```

![](http://i.imgur.com/mHcyNiQ.png)

## Global configuration

[Global configuration file](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/config-example.json) hosts common settings (stack, website and logging). First we have copy config-example.json as config.json

```shell
cd /home/bonesoul/Desktop/CoiniumServ/bin/Debug/config
cp config-example.json config.json
```

Then we have to open config.json with your favorite text editor (gedit, vim, pico etc..) and change it according to our needs.

![](http://i.imgur.com/DMQ6seu.png)

As configuration files host their own documentation for all sections & parameters, it's pretty self explanatory. 

## Per-pool configuration

As CoiniumServ can host multiple pools together, you have to also create per-pool configuration files. You need to create per-pool configuration files in;

```shell
/home/bonesoul/Desktop/CoiniumServ/bin/Debug/config/pools
```

By default, you'll see the following per-pool example files;

```shell
[/home/bonesoul/Desktop/CoiniumServ/bin/Debug/config/pools/advanced-example.json](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/pools/advanced-example.json)
[/home/bonesoul/Desktop/CoiniumServ/bin/Debug/config/pools/default-example.json](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/pools/default-example.json)
[/home/bonesoul/Desktop/CoiniumServ/bin/Debug/config/pools/example.json](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/pools/example.json)
```

![](http://i.imgur.com/LrFCHHM.png)
