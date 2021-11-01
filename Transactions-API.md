# Transactions API

`https://api.filecoin.energy/filchain`

## Params:
* `from`
* `to`
* `block`
* `cid`
* `method`
* `limit       (default 500, max 500)`
* `offset     (default 0)`


## Example queries:

* `https://api.filecoin.energy/filchain?to=f0147496&block=500578&limit=1`

### response:
```
[
    {
        "CID": "bafy2bzacec73gpgfzr3qvtohcef2ewvxmxezajmdl7oi3mnqbj7hnkjifu2d6",
        "Block": "500578",
        "From": "f3vf3s6joxj7wxlhpgrdbiyyqdwyh5xpfpyg7m4h4uvpftmxsvw3c3yklzqe22tbl4mlvevfr4ddse2bhqbmoq",
        "To": "f0147496",
        "Nonce": "236363",
        "Value": "76777023280611162",
        "GasLimit": "37434495",
        "GasFeeCap": "6000000000",
        "GasPremium": "160861",
        "Method": 6,
        "Params": "iggaADoOfdgqWCkAAYLiA4HoAiAvtliYr3Od0kTo8ff6CjpVQ/+wo62iYS++WCa6RlmSJhoAB5bigBoAD6Ze9AAAAA==",
        "ExitCode": 0,
        "Return": "null",
        "GasUsed": "30009996",
        "Version": 0
    }
]
```

* `https://api.filecoin.energy/filchain?from=f3rytwuijshrehrzrqhy7qa2ayjgxvdoikqvrd6gh4achpr5gxld2msdqn77h7lp4hupj6ssanovsbbnshilwq`
* `https://api.filecoin.energy/filchain?to=f0147496&block=500578`
* `https://api.filecoin.energy/filchain?block=500574`
* `https://api.filecoin.energy/filchain?method=2`
* `https://api.filecoin.energy/filchain?cid=bafy2bzacedzyu7eclv2w3dcwojpfqwfjblqnfcpgsycoamj34sotalgebqff2`
* `https://api.filecoin.energy/filchain?block=500574&limit=100&offset=0`
* `https://api.filecoin.energy/filchain?block=500574&limit=100&offset=100`