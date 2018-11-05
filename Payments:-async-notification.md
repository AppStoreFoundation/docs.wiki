## Async notification

On top of the synchronous response, EIP681A payments provides an asynchronous notification service allow you to sync AppCoins transactions with your own servers. The EIP681A notification service triggers a notification when a completed, canceled or failed event occurs. In order to use this service you **must set the callback_url** parameter at the EIP681A URI and prepare your server to receive a sign transaction resource as described bellow.

####  Method
POST

####  HTTP request example
https://www.mygamestudio.com/v1/appcoins_ipn.php?out_trade_no=2082389608326064

####  Parameters
| Type | Name | Description | Schema | Example |
| ------ | ------ | ------ | ------ | ------ |
| Body | signature | Transaction data signature| string | "0x7b87a3c4dd63bee43d4c88" |
| Body | transaction.uid | Unique ID for transaction resource | string | "ApGuj5aRILeWka8P" |
| Body | transaction.domain | Package name | string | "com.igg.android.lordsmobile" |
| Body | transaction.product | Product name (aka sku) | string | "sword.001" |
| Body | transaction.status | Transaction status | string | "COMPLETED" |
| Body | transaction.added | Transaction added timestmap | string | "2018-11-02 11:24:31.815136" |
| Body | transaction.modified | Transaction modified timestmap | string | "2018-11-02 11:26:46.043137" |
| Body | transaction.price.appc | Transaction price in AppCoins | string | "1" |
| Body | transaction.price.currency | Transaction price currency | string | "USD" |
| Body | transaction.price.value | Transaction price value | string | "0.1" |

####  Parameters values
| Name | Values |
| ------ | ------ |
| status | "COMPLETED", "CANCELED", "FAILED" |

####  Validate transaction resource
The transaction resource in the body will be signed with your wallet private key. In order to validate if the signature match to the transaction resource data, one of the following libraries can be used:
* (PHP) https://github.com/digitaldonkey/ecverify
* (JS / Node) [Javascript](https://github.com/AppStoreFoundation/docs/wiki/Payments:-JS-validation)