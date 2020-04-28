Darwinia offchain worker is an offchain module based on [Substrate offchain worker](https://substrate.dev/docs/en/conceptual/core/off-chain-workers).

Darwinia uses a shadow service as a companion external service to serve the data request from offchain worker located in node runtime.

This document defines the spec of the shadow service for the offchain worker.

# JSON RPC 

There is a option to fallback the request with json format without codec and reuse most of the current code.

## Wtihout option, default SCALE encoding
### Request:
POST  with `application/json` payload
```
{
  id: 1,
  jsonrpc: "2.0",
  method: "shadow_getEthHeaderWithProofByNumber",
  params: {"block_num": 1000, "transaction": false}
}
```

### Response:
all value in response encoded by [SCALE Codec](https://substrate.dev/docs/en/conceptual/core/codec)
```
{
  "id":1,
  "jsonrpc":"2.0",
  "result": {
    "eth_header":  "0xd4e5 ...scale_encoded_str",
    "proof": "0xd4e5...scale_encoded_str"
  }
}
```

## With option, use current implementation without SCALE encoding
### Request:
POST  with `application/json` payload
```
{
  id: 1,
  jsonrpc: "2.0",
  method: "shadow_getEthHeaderWithProofByNumber",
  params: {"block_num": 1000, "transaction": false, "options": {"format": "json"}}
}
```

### Response:
The value is followed our current test
https://github.com/darwinia-network/darwinia-common/blob/master/frame/bridge/eth/offchain/src/tests.rs#L14
```
{
  "id":1,
  "jsonrpc":"2.0",
  "result": {
     "eth_header": {
            "author": "0x05FC5a079e0583B8A07526023A16E2022c4C6296",
            "difficulty": "0x234abd97",
            "extra_data": [100, 101, 56, 51, 48, 50, 48, 55, 48, 50, 56, 102, 53, 48, 54, 49, 55, 50, 54, 57, 55, 52, 55, 57, 50, 100, 52, 53, 55, 52, 54, 56, 54, 53, 55, 50, 54, 53, 55, 53, 54, 100, 56, 54, 51, 49, 50, 101, 51, 52, 51, 49, 50, 101, 51, 48, 56, 50, 54, 99, 54, 57],
            "gas_limit": "0x7a121d",
            "gas_used": "0x5be61f",
            "hash": "0x03558de481bd6bc7f38d03935bc90fb1333d6d72b2d2b217a32bb367ef4e8950",
            "log_bloom": "0x00040010004080040000000008000402800010100000040002088000108080020000008102404001002804400010000000000902000200000000000000000040108800000000000000020108010000400000000000000000000002000c00040000000000020020000c00000004100800400002200401100008040050110010001012480000002c0000000090020500000000048000000010000411000000000000000000080000000000410600040001000400000010080000000000000000040000000610000400296004020c8a0108000000010080480000000100010820100240010000800018100000800028020020010030000000006000008080002000",
            "number": 7575769,
            "parent_hash": "0xda6db2ef04f5f7ba97b16de78b3706b174926168e3e6b83d4923b19188a07e4f",
            "receipts_root": "0xe3b2454f74ec640c3eeb9fe1b1e181c2a91b8974c2921f69d628c1cfcb01a317",
            "seal": [
            	    [97, 48, 49, 99, 54, 49, 52, 100, 97, 51, 55, 97, 53, 98, 56, 51, 56, 97, 102, 52, 53, 100, 57, 52, 48, 56, 101, 53, 48, 53, 49, 55, 55, 102, 100, 99, 101, 99, 55, 99, 57, 54, 99, 98, 102, 50, 48, 49, 97, 51, 50, 50, 57, 53, 49, 98, 51, 101, 53, 99, 99, 97, 56, 53, 55, 56],
            	    [56, 56, 55, 56, 57, 98, 55, 48, 57, 102, 101, 53, 97, 97, 57, 52, 98, 55],
            "state_root": "0x273c41988cf142adff03b7b9ab8146574c0bcbd453cebefd5ef777ec1356dec6",
            "timestamp": 1584984734,
            "transactions_root": "0xfa985cdf3bd670a7b6c0349633c27f7823ef7d09b044dce53690e284fc00f4af",
            "uncles_hash": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347"
        },
    "proof": [
               {
			"dag_nodes": ["0xabcd...", "0xebcd..."],
			"proof":["0xbbcde...", "0xabcde..."]
               },
		{
			"dag_nodes": ["0xabcd...", "0xebcd..."],
			"proof":["0xcccde...", "0xbbcde..."]
               }, ...
         ]
  }
}
```