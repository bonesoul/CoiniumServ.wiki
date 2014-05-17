Here you find a list of technical documentation & stuff.

# Protocols

Pool servers and miner softwares support different mining-protocols. You can find an up to date list of them [here](https://en.bitcoin.it/wiki/Poolservers). Feel free to implement support for a protocol if CoiniumServ miss it.

## Getwork
* [Documentation](https://en.bitcoin.it/wiki/Getwork)
* [Developer's reference](https://github.com/sinisterchipmunk/bitpool/wiki/Bitcoin-Mining-Pool-Developer's-Reference)
* [Bitcointalk topic](https://bitcointalk.org/index.php?topic=51281.0)

## GetBlockTemplate
* [Documentation](https://en.bitcoin.it/wiki/Getblocktemplate)
* [BIP22 - blocktemplate](https://github.com/bitcoin/bips/blob/master/bip-0022.mediawiki)
* [BIP23 - blocktemplate extensions](https://github.com/bitcoin/bips/blob/master/bip-0023.mediawiki)

## Coin
* [Bitcoin Protocol Specification](https://en.bitcoin.it/wiki/Protocol_specification)

## Stratum
* [Documentation](http://mining.bitcoin.cz/stratum-mining)
* [Documentation](https://www.btcguild.com/new_protocol.php) [\[mirror\]](https://github.com/CoiniumServ/CoiniumServ/wiki/Stratum-Protocol)
* [Is it possible for miners to know mining-address?](http://bitcoin.stackexchange.com/a/20547/8899)
* [Full breakdown of stratum client communication](http://bitcoin.stackexchange.com/questions/22929/full-example-data-for-scrypt-stratum-client)

## XPT
* No official docs.
* In use by PrimeCoin/MemmoryCoin/BitShares based coins/pools.
* [Reference Implementation](https://github.com/jh000/xptProxy/blob/master/src/xptProxy/xptClient.cpp)

# Merkle Trees
* [Wikipedia article](http://en.wikipedia.org/wiki/Merkle_tree)
* [Bitcoin wiki](https://en.bitcoin.it/wiki/Protocol_specification#Merkle_Trees)
* [Article #1](http://blog.coinium.org/news/technical/technical-bitcoin-merkle-roots-merkle-trees/)
* [Article #2](http://chrispacia.wordpress.com/2013/09/02/bitcoin-mining-explained-like-youre-five-part-2-mechanics/)
* [Article #3](http://www.righto.com/2014/02/bitcoin-mining-hard-way-algorithms.html)
* [Video - Merkle roots and merkle trees](http://www.youtube.com/watch?v=gUwXCt1qkBU)

# Structures
* [TX](https://en.bitcoin.it/wiki/Protocol_specification#tx)
* [BlockHeader](https://en.bitcoin.it/wiki/Protocol_specification#Block_Headers)

# Difficulty
* https://en.bitcoin.it/wiki/Difficulty
* [Understanding nbits from stratum](http://stackoverflow.com/questions/22059359/trying-to-understand-nbits-value-from-stratum-protocol)

# Coinbase Transaction
* https://en.bitcoin.it/wiki/Transactions#Generation
* [What is coinbase?](http://bitcoin.stackexchange.com/a/4572/8899)
* [Format of coinbase transaction](http://bitcoin.stackexchange.com/questions/20721/what-is-the-format-of-coinbase-transaction)
* [How to decode coinbase transaction](http://bitcoin.stackexchange.com/questions/21557/how-to-fully-decode-a-coinbase-transaction)
* [Format of coinbase input scripts](http://bitcoin.stackexchange.com/questions/4990/what-is-the-format-of-coinbase-input-scripts)
* [Decision behind that the coinbase field can have arbitrary data](http://bitcoin.stackexchange.com/questions/11275/what-was-the-design-decision-behind-that-the-coinbase-field-can-have-arbitrary-d)


## Script
* https://en.bitcoin.it/wiki/Script

# Implementations
Here is some reference implementations mostly which .net & c# based grouped by categories.

## Bitcoin Clients
* [BitcoinSharp](https://code.google.com/p/bitcoinsharp/) [\[mirror\]](https://github.com/CoiniumServ/BitcoinSharp)
* [BitSharp](https://github.com/pmlyon/BitSharp)
* [NBitcoin](https://github.com/NicolasDorier/NBitcoin) [\[Guide\]](http://www.codeproject.com/Articles/768412/NBitcoin-The-most-complete-Bitcoin-port-Part-Crypt)
* [Fcoin](https://github.com/jkoberg/FCoin)
* [BitcoinCS](https://bitcoincs.codeplex.com/)
* [bitcoindotnet](http://bitcoindotnet.codeplex.com/)
* [BitcoinPCL](http://bitcoinpcl.codeplex.com/)

## Libraries & Wrappers
* [Bitcoin-Tool](https://github.com/mb300sd/Bitcoin-Tool)
* [BitcoinRpcSharp](https://github.com/BitKoot/BitcoinRpcSharp)
* [BitcoinLib](https://github.com/GeorgeKimionis/BitcoinLib)
* [Bitcoin.net](https://github.com/mb300sd/Bitcoin.NET)
* [WalletClient](https://github.com/chriswill/WalletClient)
* [Wallet.net](https://github.com/Glasswalker/Wallet.Net)
* [BitNet](http://sourceforge.net/p/bitnet/code/HEAD/tree/trunk/)
* [MonoBitcoind](https://github.com/nrjudson/MonoBitcoind)
* [xbt](https://github.com/williamsgary/xbt)
* [bitcoin-wrapper](https://github.com/LarsHoldgaard/bitcoin-wrapper)

## Miners
* [MultiMiner](https://github.com/nwoolls/MultiMiner)
* [SharpMiner](https://github.com/boussena/Sharp-Miner)
* [MinimalBitcoinMiner](https://github.com/lithander/Minimal-Bitcoin-Miner)
