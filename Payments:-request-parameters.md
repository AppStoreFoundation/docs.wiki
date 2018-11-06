[![Gitter chat](https://badges.gitter.im/gitterHQ/gitter.png)](https://gitter.im/AppCoinsProject/Lobby)

## HTTP (web) Intent

The gateway URL:

`https://apchain.blockchainds.com/payment/<TRANSACTION_TYPE>?value=XXX&to=XXX&product=XXX&domain=XXX&data=XXX&callback_url=XXX`

## Request parameters

| Parameter | Type | Static | Optional | Example | Description |
| :--- | :---- | :--- | :---: | :---: | :--- |
| TRANSACTION_TYPE | String | Y | N | *inapp*, *inapp-unmanaged* or *donation* | The type of the transaction. |
| value | Double | N | Y | *2.5* | The value in APPC (AppCoins) of the transaction. In Weis. |
| to | String | Y | Y | *0xda99070eb09ab<br>6ab7e49866c390b<br>01d3bca9d516* | The wallet address of the receiver of the transaction. It can be overridden if does not match with the address defined for the given **domain**. |
| product | String | Y | Y | *sword.001* | The id of the item being bought. |
| domain | String | Y | Y | *com.mygamestudio.game* | The application id, also known as package name. |
| data | String | N | Y | *100 Gems* | Additional information to be sent if needed. |
| callback_url | String | N | Y | `https://mygamestudio.com/`<br>`appcoins?out_trade_no=1234` | The URL to be called after the transaction is completed. The URL is afterwards completed with additional parameters for purchase validation. |

## Callback URL

The composition of the callback URL can contain as query string any parameter relevant to the transaction so the it can be handled on the developer's side. As an example the following url beside the endpoint contains also a transaction id relevant to the developer.

`https://www.mygamestudio.com/v1/appcoins_ipn.php?out_trade_no=2082389608326064`
