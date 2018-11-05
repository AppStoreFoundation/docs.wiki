[![Gitter chat](https://badges.gitter.im/gitterHQ/gitter.png)](https://gitter.im/AppCoinsProject/Lobby)

## HTTP Intent example

The URL data sample:

| Parameter | Value | Description |
| :--- | :---- |  :---- |
| TOKEN_ADDR | 0xab949343e6c369c6b17c7ae302c1debd4b7b61c3 | Token smart contract address. Doesn't change.  | 
| CHAIN_ID | 1 | Ethereum main net. Doesn't change. |
| METHOD | buy | Smart contract method. Doesn't change.  |
| value | 100000000000000000 | Value of the purchase, in Weis. May change in each request. |
| address | 0xda99070eb09ab6ab7e49866c390b01d3bca9d516 | Address. Doesn't change.  |
| iab_contract_address | 0xc885a478907e144a79e0b1d621391100b439e528 | IAB smart contract Address. Doesn't change.  |
| data | {“domain”:”com.igg.android.lordsmobile","payload":"100 Gems”,"skuId":"generic","type":"INAPP","mode":"ONE-STEP"} | Hexadecimal encoded resulting in: 7b201c646f6d61696e201d3a201d636f6d2e6967672e616e64726f69642e6c6f7264736d6f62696c65222c227061796c6f6164223a223130302047656d73201d2c22736b754964223a2267656e65726963222c2274797065223a22494e415050222c226d6f6465223a224f4e452d53544550227d | 


The URL sample

`https://apichain.blockchainds.com/payment/0xab949343e6c369c6b17c7ae302c1debd4b7b61c3/1/buy?value=100000000000000000&address=0xda99070eb09ab6ab7e49866c390b01d3bca9d516&data=0x7b201c646f6d61696e201d3a201d636f6d2e6967672e616e64726f69642e6c6f7264736d6f62696c65222c227061796c6f6164223a223130302047656d73201d2c22736b754964223a2267656e65726963222c2274797065223a22494e415050222c226d6f6465223a224f4e452d53544550227d&iab_contract_address=0xc885a478907e144a79e0b1d621391100b439e528 `