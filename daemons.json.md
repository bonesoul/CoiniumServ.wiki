[daemons.json](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/daemons-example.json) contains configuration for extra daemon connections that can be used by auto-exchange module - which is still not in use.

Basically you can add extra payment daemons so that auto-exchange module can pay in a specific coin even if you don't run a pool for it.

### Daemons Configuration

Contains extra daemon connections as an array.

```json
    "daemons": [
        {
            "enabled": false,	
            "coin": "litecoin.json", 
            "daemon": {
                "host": "127.0.0.1",
                "port": 9333,
                "username": "user",
                "password": "password",
                "timeout": 5
            }
        }
    ]
```