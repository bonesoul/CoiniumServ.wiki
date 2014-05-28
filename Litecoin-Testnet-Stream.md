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
{
    "method": "getblocktemplate",
    "params": [],
    "id": 1401185930439
}
{
    "result": {
        "version": 2,
        "previousblockhash": "8b39c0025c33185035d2439309cce51f554ded3ba6e501bc3cd740db71d2a933",
        "transactions": [
            {
                "data": "0100000005560a681726bcbf3a0c65c6c8b71f56d82da1b09311ccb00efe4aef126b9c5905000000006c49304602210096abe659a37b4d7243a77d2920719f06f19f899c4ab63e736f35ce75f24ecdf8022100b670cbafc48cce1ef27b7514919a901e8779e8a36ee5383835f1426907139265012103fb39192a863f6eec163eb11ec549cf223458574d4f2a44568536638686716a06ffffffffe47887bd7baf10b5ac145709bee25bf5a4e268b1989ce9bfd982b27f80f9687f000000006c493046022100d0fd2acc639369b50de0214e337e0220dde9f0d433e53e3cba3f7baed558249b022100f3321efacf937355255e6770571b3c4cfef92fab9a2d1e53f6ed76d23d7ca3e0012102f498a9bebad8e5b857713855c91997b9da8fcf98893e899db4bf3d45a7e61650ffffffffbd40634507e357c10ea4c6739b7ef28c0df4de9478ca37d0918ab9acfb0ec3af010000006b483045022100e8f33b187be2ba085e2b3ca6b69b4e70464df3655e397d292e76e38cf2eefbb102202cdef00ce7a175ad3590e34fb2f7f036cade68ec92b60c4ca24453e62903b889012102a631724c2c4180d79083d93ed6a01a2638017f750bf0245375e2f4b58156814affffffffef86516ad5a0fc6b1f740174b37adda178993301bb1e04f82936c7e9b4b52f82000000006a4730440220601fdcba231e1084efb5233ea3c9e5f184e8239ccf6e454098f3170d7e65db7f022030abc9253a64f551fe9fd05ffbc60a9e477c56c9c671b82a97e104b23e8de1d2012102379062ca316e73c1fb3dfee4991d1aabb0a475bb8aaf17b417f3e854a3a12055ffffffffc972b8244341dc49c57b3667146c7fb98d4b6133ef6cf9e699880cf584d75310000000006b4830450220798e38bcb47e733b293520ac1f62b46f3edac5ea64fda8dd1b22bc0bd5fe9db5022100fb94ada63d33c9c69a621cb8a0af887f1e094e472d75855644d522bd85516db2012103835ff0434bd8fa466553c6df98a0d59e81744839abeb76db8ba8bc71b8dc9617ffffffff0380969800000000001976a9142eb36e46660b6f14e726c8f489483efac5316f1f88aca0252600000000001976a91429cb43dc4cd61a0e76626ad7854dac09bbae830c88acc0d8a700000000001976a914c84c3e6315e1a2a220c406311b5f0a2209b9330a88ac00000000",
                "hash": "8c4a53e3b36457f2a2f82d72d567201356c866d03d6f42e7b2f40bb6e3a62dfd",
                "depends": [],
                "fee": 100000,
                "sigops": 3
            }
        ],
        "coinbaseaux": {
            "flags": "062f503253482f"
        },
        "coinbasevalue": 5000100000,
        "target": "0000007b58890000000000000000000000000000000000000000000000000000",
        "mintime": 1401184753,
        "mutable": [
            "time",
            "transactions",
            "prevblock"
        ],
        "noncerange": "00000000ffffffff",
        "sigoplimit": 20000,
        "sizelimit": 1000000,
        "curtime": 1401185931,
        "bits": "1d7b5889",
        "height": 283305
    },
    "error": null,
    "id": 1401185930439
}
```

```
{
    "method": "getblocktemplate",
    "params": [
        {
            "capabilities": [
                "coinbasetxn",
                "workid",
                "coinbase/append"
            ]
        }
    ],
    "id": 1401185930439
}
{
    "result": {
        "version": 2,
        "previousblockhash": "8b39c0025c33185035d2439309cce51f554ded3ba6e501bc3cd740db71d2a933",
        "transactions": [
            {
                "data": "0100000005560a681726bcbf3a0c65c6c8b71f56d82da1b09311ccb00efe4aef126b9c5905000000006c49304602210096abe659a37b4d7243a77d2920719f06f19f899c4ab63e736f35ce75f24ecdf8022100b670cbafc48cce1ef27b7514919a901e8779e8a36ee5383835f1426907139265012103fb39192a863f6eec163eb11ec549cf223458574d4f2a44568536638686716a06ffffffffe47887bd7baf10b5ac145709bee25bf5a4e268b1989ce9bfd982b27f80f9687f000000006c493046022100d0fd2acc639369b50de0214e337e0220dde9f0d433e53e3cba3f7baed558249b022100f3321efacf937355255e6770571b3c4cfef92fab9a2d1e53f6ed76d23d7ca3e0012102f498a9bebad8e5b857713855c91997b9da8fcf98893e899db4bf3d45a7e61650ffffffffbd40634507e357c10ea4c6739b7ef28c0df4de9478ca37d0918ab9acfb0ec3af010000006b483045022100e8f33b187be2ba085e2b3ca6b69b4e70464df3655e397d292e76e38cf2eefbb102202cdef00ce7a175ad3590e34fb2f7f036cade68ec92b60c4ca24453e62903b889012102a631724c2c4180d79083d93ed6a01a2638017f750bf0245375e2f4b58156814affffffffef86516ad5a0fc6b1f740174b37adda178993301bb1e04f82936c7e9b4b52f82000000006a4730440220601fdcba231e1084efb5233ea3c9e5f184e8239ccf6e454098f3170d7e65db7f022030abc9253a64f551fe9fd05ffbc60a9e477c56c9c671b82a97e104b23e8de1d2012102379062ca316e73c1fb3dfee4991d1aabb0a475bb8aaf17b417f3e854a3a12055ffffffffc972b8244341dc49c57b3667146c7fb98d4b6133ef6cf9e699880cf584d75310000000006b4830450220798e38bcb47e733b293520ac1f62b46f3edac5ea64fda8dd1b22bc0bd5fe9db5022100fb94ada63d33c9c69a621cb8a0af887f1e094e472d75855644d522bd85516db2012103835ff0434bd8fa466553c6df98a0d59e81744839abeb76db8ba8bc71b8dc9617ffffffff0380969800000000001976a9142eb36e46660b6f14e726c8f489483efac5316f1f88aca0252600000000001976a91429cb43dc4cd61a0e76626ad7854dac09bbae830c88acc0d8a700000000001976a914c84c3e6315e1a2a220c406311b5f0a2209b9330a88ac00000000",
                "hash": "8c4a53e3b36457f2a2f82d72d567201356c866d03d6f42e7b2f40bb6e3a62dfd",
                "depends": [],
                "fee": 100000,
                "sigops": 3
            }
        ],
        "coinbaseaux": {
            "flags": "062f503253482f"
        },
        "coinbasevalue": 5000100000,
        "target": "0000007b58890000000000000000000000000000000000000000000000000000",
        "mintime": 1401184753,
        "mutable": [
            "time",
            "transactions",
            "prevblock"
        ],
        "noncerange": "00000000ffffffff",
        "sigoplimit": 20000,
        "sizelimit": 1000000,
        "curtime": 1401185931,
        "bits": "1d7b5889",
        "height": 283305
    },
    "error": null,
    "id": 1401185930439
}
```

```
{
    "method": "getblocktemplate",
    "params": [
        {
            "capabilities": [
                "coinbasetxn",
                "workid",
                "coinbase/append"
            ]
        }
    ],
    "id": 1401185931453
}
{
    "result": {
        "version": 2,
        "previousblockhash": "8b39c0025c33185035d2439309cce51f554ded3ba6e501bc3cd740db71d2a933",
        "transactions": [
            {
                "data": "0100000005560a681726bcbf3a0c65c6c8b71f56d82da1b09311ccb00efe4aef126b9c5905000000006c49304602210096abe659a37b4d7243a77d2920719f06f19f899c4ab63e736f35ce75f24ecdf8022100b670cbafc48cce1ef27b7514919a901e8779e8a36ee5383835f1426907139265012103fb39192a863f6eec163eb11ec549cf223458574d4f2a44568536638686716a06ffffffffe47887bd7baf10b5ac145709bee25bf5a4e268b1989ce9bfd982b27f80f9687f000000006c493046022100d0fd2acc639369b50de0214e337e0220dde9f0d433e53e3cba3f7baed558249b022100f3321efacf937355255e6770571b3c4cfef92fab9a2d1e53f6ed76d23d7ca3e0012102f498a9bebad8e5b857713855c91997b9da8fcf98893e899db4bf3d45a7e61650ffffffffbd40634507e357c10ea4c6739b7ef28c0df4de9478ca37d0918ab9acfb0ec3af010000006b483045022100e8f33b187be2ba085e2b3ca6b69b4e70464df3655e397d292e76e38cf2eefbb102202cdef00ce7a175ad3590e34fb2f7f036cade68ec92b60c4ca24453e62903b889012102a631724c2c4180d79083d93ed6a01a2638017f750bf0245375e2f4b58156814affffffffef86516ad5a0fc6b1f740174b37adda178993301bb1e04f82936c7e9b4b52f82000000006a4730440220601fdcba231e1084efb5233ea3c9e5f184e8239ccf6e454098f3170d7e65db7f022030abc9253a64f551fe9fd05ffbc60a9e477c56c9c671b82a97e104b23e8de1d2012102379062ca316e73c1fb3dfee4991d1aabb0a475bb8aaf17b417f3e854a3a12055ffffffffc972b8244341dc49c57b3667146c7fb98d4b6133ef6cf9e699880cf584d75310000000006b4830450220798e38bcb47e733b293520ac1f62b46f3edac5ea64fda8dd1b22bc0bd5fe9db5022100fb94ada63d33c9c69a621cb8a0af887f1e094e472d75855644d522bd85516db2012103835ff0434bd8fa466553c6df98a0d59e81744839abeb76db8ba8bc71b8dc9617ffffffff0380969800000000001976a9142eb36e46660b6f14e726c8f489483efac5316f1f88aca0252600000000001976a91429cb43dc4cd61a0e76626ad7854dac09bbae830c88acc0d8a700000000001976a914c84c3e6315e1a2a220c406311b5f0a2209b9330a88ac00000000",
                "hash": "8c4a53e3b36457f2a2f82d72d567201356c866d03d6f42e7b2f40bb6e3a62dfd",
                "depends": [],
                "fee": 100000,
                "sigops": 3
            }
        ],
        "coinbaseaux": {
            "flags": "062f503253482f"
        },
        "coinbasevalue": 5000100000,
        "target": "0000007b58890000000000000000000000000000000000000000000000000000",
        "mintime": 1401184753,
        "mutable": [
            "time",
            "transactions",
            "prevblock"
        ],
        "noncerange": "00000000ffffffff",
        "sigoplimit": 20000,
        "sizelimit": 1000000,
        "curtime": 1401185932,
        "bits": "1d7b5889",
        "height": 283305
    },
    "error": null,
    "id": 1401185931453
}
```

# Stratum Connection
```
{
    "id": 0,
    "method": "mining.subscribe",
    "params": [
        "cgminer/3.7.2"
    ]
}
{
    "id": 0,
    "result": [
        [
            [
                "mining.set_difficulty",
                "deadbeefcafebabe0100000000000000"
            ],
            [
                "mining.notify",
                "deadbeefcafebabe0100000000000000"
            ]
        ],
        "38000000",
        4
    ],
    "error": null
}
{
    "id": 1,
    "method": "mining.authorize",
    "params": [
        "mn4jUMneEBjZuDPEdFuj6BmFPmehmrT2Zc",
        "x"
    ]
}
{
    "id": null,
    "method": "mining.set_difficulty",
    "params": [
        32
    ]
}
{
    "id": null,
    "method": "mining.notify",
    "params": [
        "1",
        "71d2a9333cd740dba6e501bc554ded3b09cce51f35d243935c3318508b39c002",
        "01000000010000000000000000000000000000000000000000000000000000000000000000ffffffff2703a95204062f503253482f048a66845308",
        "0d2f6e6f64655374726174756d2f000000000238840c27010000001976a914329035234168b8da5af106ceb20560401236849888ac68f4fa02000000001976a9147d576fbfca48b899dc750167dd2a2a6572fff49588ac00000000",
        [
            "fd2da6e3b60bf4b2e7426f3dd066c856132067d5722df8a2f25764b3e3534a8c"
        ],
        "00000002",
        "1d7b5889",
        "5384668b",
        true
    ]
}
{
    "id": 1,
    "result": true,
    "error": null
}
{
    "params": [
        "mn4jUMneEBjZuDPEdFuj6BmFPmehmrT2Zc",
        "1",
        "00000000",
        "5384668b",
        "2d230500"
    ],
    "id": 2,
    "method": "mining.submit"
}
{
    "id": 2,
    "result": true,
    "error": null
}
{
    "params": [
        "mn4jUMneEBjZuDPEdFuj6BmFPmehmrT2Zc",
        "1",
        "04000000",
        "5384668b",
        "35090600"
    ],
    "id": 3,
    "method": "mining.submit"
}
{
    "id": 3,
    "result": true,
    "error": null
}
```