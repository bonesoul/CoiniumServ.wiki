## Daemon communication
```
{
    "id": 1401185930112,
    "method": "validateaddress",
    "params": [
        "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq"
    ]
}
{
    "error": null,
    "id": 1401185930112,
    "result": {
        "account": "nomp-wallet",
        "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
        "iscompressed": true,
        "ismine": true,
        "isscript": false,
        "isvalid": true,
        "pubkey": "0233638afa905e549afb53febc4aeb23dee9e906a38de894f0352c1e322a94c460"
    }
}
```

```
{
    "id": 1401185930113,
    "method": "getbalance",
    "params": []
}
{
    "error": null,
    "id": 1401185930113,
    "result": 7599.972
}
```

```
[
    {
        "id": 1401185930289,
        "method": "gettransaction",
        "params": [
            "06dd4c45546db3e5cf8d96c9ee466fd914f7312c90490f518dc8c8755d3d6ad9"
        ]
    },
    {
        "id": 1401185930289,
        "method": "gettransaction",
        "params": [
            "dcc1f4ca5589433fc80410062d2ca86a82549f31868e889b7121eb45c6f59631"
        ]
    },
    {
        "id": 1401185930292,
        "method": "gettransaction",
        "params": [
            "99ed11cf5265ba1e38e12360f1d0afbf1e88cc2da3c458ba836b1f8968a747d3"
        ]
    },
    {
        "id": 1401185930291,
        "method": "gettransaction",
        "params": [
            "64cc1c91ccb7e6fe07b572caab803797ec7eb1fa03a2411d5053741770c6a4b1"
        ]
    },
    {
        "id": 1401185930293,
        "method": "gettransaction",
        "params": [
            "06676753a908dd00cb68a133aed8acb8553b8663cac544a58c2a455e20fefbea"
        ]
    },
    {
        "id": 1401185930292,
        "method": "gettransaction",
        "params": [
            "821204aab4c37de543d702367b31dbb9475223339ca88e8ca55a264de22a999c"
        ]
    },
    {
        "id": 1401185930289,
        "method": "gettransaction",
        "params": [
            "20b589465aeca57d2c25503b30f313c59376c9234c7476d250f0c020bdf14088"
        ]
    },
    {
        "id": 1401185930288,
        "method": "gettransaction",
        "params": [
            "029c4cc1f1deedf1ca77637d5abf2598c350053be3bdba23a4b040fd4b6dd6ee"
        ]
    },
    {
        "id": 1401185930297,
        "method": "gettransaction",
        "params": [
            "595bcd735f29e573e853f41ec1242c8669a7ca3098aae4a6b951ddc7d71f5589"
        ]
    },
    {
        "id": 1401185930297,
        "method": "getaccount",
        "params": [
            "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq"
        ]
    }
]
[
    {
        "error": null,
        "id": 1401185930289,
        "result": {
            "amount": 0,
            "blockhash": "9d229f2bfbf2b47c41461ceadb123ace2d1923fce4319d9e171a785314f8a141",
            "blockindex": 0,
            "blocktime": 1401180633,
            "confirmations": 31,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.5,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.5,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401180633,
            "timereceived": 1401180648,
            "txid": "06dd4c45546db3e5cf8d96c9ee466fd914f7312c90490f518dc8c8755d3d6ad9"
        }
    },
    {
        "error": null,
        "id": 1401185930289,
        "result": {
            "amount": 0,
            "blockhash": "3bc7796f96a8778778f96c082dd1dc6ba857cc264c7bd18e85dadb7c58a4a71c",
            "blockindex": 0,
            "blocktime": 1401180648,
            "confirmations": 30,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.5,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.5,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401180648,
            "timereceived": 1401180651,
            "txid": "dcc1f4ca5589433fc80410062d2ca86a82549f31868e889b7121eb45c6f59631"
        }
    },
    {
        "error": null,
        "id": 1401185930292,
        "result": {
            "amount": 0,
            "blockhash": "91be7180ae0802d3251328bd642cdd57d364ecce0f2670ebad2627f1c4845f76",
            "blockindex": 0,
            "blocktime": 1401180654,
            "confirmations": 28,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.50099,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.50001,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401180654,
            "timereceived": 1401180690,
            "txid": "99ed11cf5265ba1e38e12360f1d0afbf1e88cc2da3c458ba836b1f8968a747d3"
        }
    },
    {
        "error": null,
        "id": 1401185930291,
        "result": {
            "amount": 0,
            "blockhash": "6a41a9500097fbfc19c23985e740f1ae9332c520e5087e71241b121fecda924f",
            "blockindex": 0,
            "blocktime": 1401180651,
            "confirmations": 29,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.5,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.5,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401180651,
            "timereceived": 1401180654,
            "txid": "64cc1c91ccb7e6fe07b572caab803797ec7eb1fa03a2411d5053741770c6a4b1"
        }
    },
    {
        "error": null,
        "id": 1401185930293,
        "result": {
            "amount": 0,
            "blockhash": "fbf278c08d17390db413d5d190add9ae963cc6341544b03cbc6c27f1e9e56bc7",
            "blockindex": 0,
            "blocktime": 1401179504,
            "confirmations": 38,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.5297,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.5003,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401179504,
            "timereceived": 1401179557,
            "txid": "06676753a908dd00cb68a133aed8acb8553b8663cac544a58c2a455e20fefbea"
        }
    },
    {
        "error": null,
        "id": 1401185930292,
        "result": {
            "amount": 0,
            "blockhash": "aec16b225e22d56f93986b172cae7cd197ce8570a0f0142854e1739cbc87700f",
            "blockindex": 0,
            "blocktime": 1401179557,
            "confirmations": 37,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.50099,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.50001,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401179557,
            "timereceived": 1401179562,
            "txid": "821204aab4c37de543d702367b31dbb9475223339ca88e8ca55a264de22a999c"
        }
    },
    {
        "error": null,
        "id": 1401185930289,
        "result": {
            "amount": 0,
            "blockhash": "4ca99f20b91baddbd0ac4c913a383c3428e3dfe9f1c44f90247b6c79510d7270",
            "blockindex": 0,
            "blocktime": 1401179617,
            "confirmations": 36,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.50198,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.50002,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401179617,
            "timereceived": 1401179635,
            "txid": "20b589465aeca57d2c25503b30f313c59376c9234c7476d250f0c020bdf14088"
        }
    },
    {
        "error": null,
        "id": 1401185930288,
        "result": {
            "amount": 0,
            "blockhash": "9afc03ad905207a855fa2396be5c83e83b2960478859cea40c753331371af6b9",
            "blockindex": 0,
            "blocktime": 1401180731,
            "confirmations": 26,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.5,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.5,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401180731,
            "timereceived": 1401180749,
            "txid": "029c4cc1f1deedf1ca77637d5abf2598c350053be3bdba23a4b040fd4b6dd6ee"
        }
    },
    {
        "error": null,
        "id": 1401185930297,
        "result": {
            "amount": 0,
            "blockhash": "8b39c0025c33185035d2439309cce51f554ded3ba6e501bc3cd740db71d2a933",
            "blockindex": 0,
            "blocktime": 1401185858,
            "confirmations": 1,
            "details": [
                {
                    "account": "nomp-wallet",
                    "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
                    "amount": 49.50099,
                    "category": "immature"
                },
                {
                    "account": "nomp-fee",
                    "address": "mrwhWEDnU6dUtHZJ2oBswTpEdbBHgYiMji",
                    "amount": 0.50001,
                    "category": "immature"
                }
            ],
            "generated": true,
            "time": 1401185858,
            "timereceived": 1401185892,
            "txid": "595bcd735f29e573e853f41ec1242c8669a7ca3098aae4a6b951ddc7d71f5589"
        }
    },
    {
        "error": null,
        "id": 1401185930297,
        "result": "nomp-wallet"
    }
]
```

```
[
    {
        "id": 1401185930424,
        "method": "validateaddress",
        "params": [
            "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq"
        ]
    },
    {
        "id": 1401185930426,
        "method": "getdifficulty",
        "params": []
    },
    {
        "id": 1401185930427,
        "method": "getinfo",
        "params": []
    },
    {
        "id": 1401185930430,
        "method": "getmininginfo",
        "params": []
    },
    {
        "id": 1401185930428,
        "method": "submitblock",
        "params": []
    }
]
[
    {
        "error": null,
        "id": 1401185930424,
        "result": {
            "account": "nomp-wallet",
            "address": "mk8JqN1kNWju8o3DXEijiJyn7iqkwktAWq",
            "iscompressed": true,
            "ismine": true,
            "isscript": false,
            "isvalid": true,
            "pubkey": "0233638afa905e549afb53febc4aeb23dee9e906a38de894f0352c1e322a94c460"
        }
    },
    {
        "error": null,
        "id": 1401185930426,
        "result": 0.00024414
    },
    {
        "error": null,
        "id": 1401185930427,
        "result": {
            "balance": 7599.972,
            "blocks": 283304,
            "connections": 8,
            "difficulty": 0.00024414,
            "errors": "",
            "keypoololdest": 1394110386,
            "keypoolsize": 101,
            "mininput": 0.00001,
            "paytxfee": 0,
            "protocolversion": 70002,
            "proxy": "",
            "testnet": true,
            "timeoffset": 1,
            "version": 80602,
            "walletversion": 60000
        }
    },
    {
        "error": null,
        "id": 1401185930430,
        "result": {
            "blocks": 283304,
            "currentblocksize": 1853,
            "currentblocktx": 1,
            "difficulty": 0.00024414,
            "errors": "",
            "generate": false,
            "genproclimit": -1,
            "hashespersec": 0,
            "networkhashps": 88078,
            "pooledtx": 1,
            "testnet": true
        }
    },
    {
        "error": {
            "code": -1,
            "message": "submitblock <hex data> [optional-params-obj]\n[optional-params-obj] parameter is currently ignored.\nAttempts to submit new block to network.\nSee https://en.bitcoin.it/wiki/BIP_0022 for full specification."
        },
        "id": 1401185930428,
        "result": null
    }
]
```

```
```
```
```
```
```
```