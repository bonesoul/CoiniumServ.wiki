[**config.json**](https://github.com/CoiniumServ/CoiniumServ/blob/develop/src/CoiniumServ/config/config-example.json) contains the generic configuration for the server. You have to first copy config-example.json as config.json and start editing it.

### Stack Configuration

Stack configuration hosts the settings for your pool stack.

```json
    "stack": {
        "name": "CoiniumServ.com",
        "nodes": [
            {
                "location": "eu",
                "address": "127.0.0.1",
                "default": true
            }
        ]
    }
```

* **name**:  Name of the pool stack, that will be rendered over various places in your frontend.

#### nodes

Contains the list of your stratum server nodes over different geographic locations.

* location