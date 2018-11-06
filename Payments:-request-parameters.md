[![Gitter chat](https://badges.gitter.im/gitterHQ/gitter.png)](https://gitter.im/AppCoinsProject/Lobby)

## HTTP (web) Intent

The gateway URL:

`https://apichain.blockchainds.com/payment/<TRANSACTION_TYPE>?value=XXX&to=XXX&product=XXX&domain=XXX&data=XXX&callback_url=XXX`

## Request parameters

| Parameter | Type | Description | Static | Optional | Example |
| :--- | :---- | :--- | :---: | :---: | :--- |
| TRANSACTION_TYPE | String | The type of the transaction. | Y | N | *inapp*, *inapp-unmanaged* or *donation* |
| value | Double | The value in APPC (AppCoins) of the transaction. In Weis. | N | Y | *2.5* |
| to | String | The wallet address of the receiver of the transaction. It can be overridden if does not match with the address defined for the given **domain**. | Y | Y | *0xda99070eb09ab<br>6ab7e49866c390b<br>01d3bca9d516* |
| product | String | The id of the item being bought. | Y | Y | *sword.001* |
| domain | String | The application id, also known as package name. | Y | Y | *com.mygamestudio.game* |
| data | String | Additional information to be sent if needed. | N | Y | *100 Gems* |
| callback_url | String | The URL to be called after the transaction is completed. The URL is afterwards completed with additional parameters for purchase validation. | N | Y | `https://mygamestudio.com/`<br>`appcoins?out_trade_no=1234` |

## Callback URL

The composition of the callback URL can contain as query string any parameter relevant to the transaction so the it can be handled on the developer's side. As an example the following url beside the endpoint contains also a transaction id relevant to the developer.

`https://www.mygamestudio.com/v1/appcoins_ipn.php?out_trade_no=2082389608326064`
