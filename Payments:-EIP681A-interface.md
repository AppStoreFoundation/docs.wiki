[![Gitter chat](https://badges.gitter.im/gitterHQ/gitter.png)](https://gitter.im/AppCoinsProject/Lobby)

EIP681A simple payment can be triggered in two different ways: an internal Android intent that is only captured by AppCoins EIP681A wallets and by a Web URL that can be captured for browsers as well.
The advantage to use the Web URL is that if the wallet is not installed, the user will be redirected for an app store (Google Play, Aptoide). This method is then suggested.

## HTTP (web) Intent

EIP681A URI

`https://apichain.blockchainds.com/payment/<TOKEN_ADDR>/<CHAIN_ID>/METHOD?value=XXX&address=XXX&data=XXX&iab_contract_address=XXX`


### HTTP Intent example

The URL data sample:

* TOKEN_ADDR: 0xab949343e6c369c6b17c7ae302c1debd4b7b61c3
* CHAIN_ID: 3
* METHOD: buy
* value: 100000000000000000 
* address: 0xda99070eb09ab6ab7e49866c390b01d3bca9d516
* data: {“domain”:”com.igg.android.lordsmobile","payload":"100 Gems”,"skuId":"generic","type":"INAPP"} hexadecimal encoded resulting in: 0x7be2809c646f6d61696ee2809d3ae2809d636f6d2e6967672e616e64726f69642e6c6f7264736d6f62696c65222c227061796c6f6164223a223130302047656d73e2809d2c22736b754964223a2267656e65726963222c2274797065223a22494e415050227d
* iab_contract_address: 0xc885a478907e144a79e0b1d621391100b439e528

The URL sample

`https://apichain.blockchainds.com/payment/0xab949343e6c369c6b17c7ae302c1debd4b7b61c3/3/buy?value=100000000000000000&address=0xda99070eb09ab6ab7e49866c390b01d3bca9d516&data=0x7be2809c646f6d61696ee2809d3ae2809d636f6d2e6967672e616e64726f69642e6c6f7264736d6f62696c65222c227061796c6f6164223a223130302047656d73e2809d2c22736b754964223a2267656e65726963222c2274797065223a22494e415050227d&iab_contract_address=0xc885a478907e144a79e0b1d621391100b439e528 `





