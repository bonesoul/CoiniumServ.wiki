# Master Plan

In this document we'll be addressing the motivation behind CoiniumServ and present a basic road-map of the development process.

#### The motivation

So you'll be most likely asking the reasoning behind yet another pool-server when there exists lovely ones like [python-stratum](https://github.com/slush0/stratum-mining), [python-stratum-continued](https://github.com/Crypto-Expert/stratum-mining), [nomp](https://github.com/zone117x/node-open-mining-portal) and side-projects like [mpos](https://github.com/MPOS/php-mpos). First of all we already love those projects (especially Open Source ones that contributed the community) and using them.

Though for us today Bitcoin is just like the Internet in 1996, so we expect a huge evolution if in upcoming years. Said so, Bitcoins and alternative crypto currencies deserves a better pool-software that has a proper development model and plan.

[![Internet vs Bitcoin](http://img.youtube.com/vi/s0luLPVHkO4/hqdefault.jpg)](http://www.youtube.com/watch?v=s0luLPVHkO4)

##### The language choice - C\# 

Although python and javascript (node.js) are great choices, we feel they are a bit hacky and instead decided to go for a more conservative and dictative language - C#. With the [Rosyln](http://roslyn.codeplex.com/) and [.net native](http://blogs.msdn.com/b/dotnet/archive/2014/04/02/announcing-net-native-preview.aspx) on the horizon, we think C# has great potential that we can use within the project.

##### The framework - Mono vs DotNet

CoiniumServ is built from ground up with the idea of supporting both DotNet and Mono frameworks. Basically you can run CoiniumServ over any platform that has Mono or DotNet support; Windows, Linux, MacOS and so on.

###### LINQ usage

We want CoiniumServ to support as many possible platform as possible, so just in order to be able to target Mono 2.8, we strictly don't use LINQ. Even more as LINQ adds another layer of computing, this decision has performance-wise outcomes too.

##### Framework compatibility

##### Layered Architecture

##### Modularity

##### Protocols

##### Persistance & Storage

##### Multipool & Automatic Trading Support
