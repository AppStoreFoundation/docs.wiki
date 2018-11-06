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


## Use cases Rules/Restrictions

For each transaction type there are some ground rules that need to be taken in consideration, regarding the parameter combination, when building the URL to call the wallet.

### Transaction with product management (inapp)
A transaction with product management requires at least the product identification and the the package name of the application as below:

`https://apichain.blockchainds.com/payment/inapp?product=product_name&domain=com.developers.mygame`

For this type of transaction any combination is possible to be set, when it comes to the parameters definition, as long as the **product** identification and the **domain** are part of the url.

### Transaction without product management (inapp-unmaneged)
A transaction without product management requires at least the value for the transaction and the the package name of the application as below:

`https://apichain.blockchainds.com/payment/inapp-unmanaged?value=1.50&domain=com.developers.mygame`

**Parameters possible combinations**

| value | product | domain | callback_url |
| :---: | :---: | :---: | :---: |
| :heavy_check_mark: |  |  :heavy_check_mark: |  | 
| :heavy_check_mark: |   | :heavy_check_mark: |  :heavy_check_mark: |
|  |  :heavy_check_mark: | :heavy_check_mark: |  |
|  |  :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |

*Note: Both the **to** and the **data** parameters are optional. In the case of the value set in the **to** parameter, if does not match the value defined as the wallet address for the given **domain**, the value is replaced with the later.*

### Donation (donation)
A donation transaction requires at least the value for the transaction the the package name of the application to which we are donating to and the data filled with the username that is donating, as shown below:

`https://apichain.blockchainds.com/payment/donation?value=1.50&domain=com.developers.mygame&data=myUserName`

*Note: The **to**, **product** and **callback_url** parameters are optional. In the case of the value set in the **to** parameter, if does not match the value defined as the wallet address for the given **domain**, the value is replaced with the later.*