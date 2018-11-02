[![Gitter chat](https://badges.gitter.im/gitterHQ/gitter.png)](https://gitter.im/AppCoinsProject/Lobby)

EIP681A simple payment can be triggered in two different ways: an internal Android intent that is only captured by AppCoins EIP681A wallets and by a Web URL that can be captured for browsers as well.
The advantage to use the Web URL is that if the wallet is not installed, the user will be redirected for an app store (Google Play, Aptoide). This method is then suggested.

## HTTP (web) Intent

EIP681A URI

`https://apichain.blockchainds.com/payment/<TOKEN_ADDR>/<CHAIN_ID>/METHOD?value=XXX&address=XXX&data=XXX&iab_contract_address=XXX`

## Technical Steps

* [Request Parameters](https://github.com/AppStoreFoundation/docs/wiki/Payments:-request-parameters)
* [Sync Response](https://github.com/AppStoreFoundation/docs/wiki/Payments:-sync-response)
* [Samples](https://github.com/AppStoreFoundation/docs/wiki/Payments:-samples)
* [Async Notification](https://github.com/AppStoreFoundation/docs/wiki/Payments:-async-notification)
* [Error Codes](https://github.com/AppStoreFoundation/docs/wiki/Payments:-error-codes)







