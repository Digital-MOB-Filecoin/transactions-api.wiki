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

* `https://api.filecoin.energy/filchain?to=f0147496&block=500578`
* `https://api.filecoin.energy/filchain?from=f3rytwuijshrehrzrqhy7qa2ayjgxvdoikqvrd6gh4achpr5gxld2msdqn77h7lp4hupj6ssanovsbbnshilwq`
* `https://api.filecoin.energy/filchain?to=f0147496&block=500578`
* `https://api.filecoin.energy/filchain?block=500574`
* `https://api.filecoin.energy/filchain?method=2`
* `https://api.filecoin.energy/filchain?cid=bafy2bzacedzyu7eclv2w3dcwojpfqwfjblqnfcpgsycoamj34sotalgebqff2`
* `https://api.filecoin.energy/filchain?block=500574&limit=100&offset=0`
* `https://api.filecoin.energy/filchain?block=500574&limit=100&offset=100`