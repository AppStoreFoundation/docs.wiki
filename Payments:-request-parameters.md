[![Gitter chat](https://badges.gitter.im/gitterHQ/gitter.png)](https://gitter.im/AppCoinsProject/Lobby)

## HTTP (web) Intent

EIP681A URI composition.

`https://apichain.blockchainds.com/payment/<TOKEN_ADDR>/<CHAIN_ID>/METHOD?value=XXX&address=XXX&data=XXX&iab_contract_address=XXX&callback_url=<ENDPOINT>`

## Request parameters

| Parameter | Type | Description | Static | Optional | Example |
| :--- | :---- | :--- | :---: | :---: | :--- |
| TOKEN_ADDR | String | The address of the AppCoins token | Y | Y | *0xab949343e6c369c6b17<br>c7ae302c1debd4b7b61c3* |
| CHAIN_ID | Integer | The id of the network used in the payment | Y | N | *1* |
| METHOD | String | The method to be called on the token contract | Y | N | *buy* |
| value | Integer | The value in APPC (AppCoins) of the transaction. In Weis. | N | N | *100000000000000000* |
| address | String | The wallet address of the receiver of the transaction. It can be overridden if does not match with the address defined for the given **domain** . | Y | Y | *0xda99070eb09ab6ab7e4<br>9866c390b01d3bca9d516* |
| data | String | The additional data to be send as part of the transaction. Hexadecimal encoded. | N | N | *0x7be2809c646f6d61696...<br>6c6f7264736d6f62696c6* |
| iab_contract_address| String | The in app billing contract address | Y | Y | *0xc885a478907e144a79e<br>0b1d621391100b439e528* |
| callback_url | String | The URL to be called after the transaction is completed. The URL is afterwards completed with additional parameters for purchase validation.  | N | Y | `https://mygamestudio.com/appcoins?out_trade_no=1234` |

## Data fields

Data content before hexadecimal encode.

`{"domain":XXX,"payload":XXX,"skuId":XXX,"type":XXX,"mode":XXX}`

| Parameter | Type | Description | Static | Optional | Example |
| :--- | :---- | :--- | :---: | :---: | :--- |
| domain | String | The application id, also known as package name. | Y | Y | *com.igg.android.lordsmobile* |
| skuId | String | The id of the item being bought. | Y | Y | *sword.001* |
| type | String | The type of the transaction. | Y | Y | *INAPP* or *DONATION* |
| payload | String | Additional information to be information to be sent if needed | N | Y | *100 Gems* |
| mode | String | The mode used for the transaction | Y | N | *ONE-STEP* or *ADVANCED* |

## Callback URL

The composition of the callback URL can contain as query string any parameter relevant to the transaction so the it can be handled on the developer's side. As an example the following url beside the endpoint contains also a transaction id relevant to the developer.

`https://www.mygamestudio.com/v1/appcoins_ipn.php?out_trade_no=2082389608326064`
