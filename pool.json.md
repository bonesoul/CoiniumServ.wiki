[**pool.json**](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/pools/pool.json) contains the configuration for the pools. You have to first copy pool.jsonand start editing it.

```json
"enabled": true
```
* **enabled**: Is the pool enabled?

### Coin configuration

Contains the configuration for the coin.

```json
"coin": "litecoin.json"
```

* **coin**: name of the coin configuration while which should exist in [/config/coins/](https://github.com/CoiniumServ/CoiniumServ/tree/develop/src/CoiniumServ/config/coins).

### Daemon configuration

Contains the settings for pool's daemon connection.

```json
    "daemon": {
        "host": "127.0.0.1",
        "port": 9333,
        "username": "user",
        "password": "password",
        "timeout": 5
    }
```

* **host**: ip/hostname of coin-daemon.
* **port**: the port coin daemon is listening on.
* **username**: username for rpc connection.
* **password**: password for rpc connection.
* **timeout**: timeout for rpc requests.