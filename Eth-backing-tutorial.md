code

+ https://github.com/evolutionlandorg/common-contracts/blob/master/contracts/TokenBurnDrop.sol#L47
+ https://github.com/darwinia-network/darwinia-common/tree/master/frame/chainrelay/eth/backing


Note:
+ subkey的hex地址是32位byte(64位hex)，合约和data会在地址前加上一个prefix(42)，链上模块也会做相应parse。
+ This service return value does not have prefix. https://crab.subscan.io/api/tools/ss58/${subkey}/decode
+ https://github.com/paritytech/substrate/wiki/External-Address-Format-(SS58)