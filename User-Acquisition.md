User Acquisition mechanisms in production today in the mobile space, and more specifically in the Android space, don't focus in improving users' experience. Android app developers have a hard time reaching end users and increasing their user base.

The AppCoins Protocol proposes a different approach, where users are rewarded for installing and **actually using** apps, being this behaviour tracked by the blockchain. Developers can create campaigns in the protocol for their apps and every time an attribution takes place, the users are automatically rewarded. In order to prove that a user actually used the an app, the AppCoins Protocol proposes a Proof-of-Attention (PoA) mechanism, which states that the user spent at least 2 minutes using the app.

Different frontend solutions to display the available campaigns (offer walls) can be built on top of the protocol. An example **relying exclusively in the smart contract** managing campaign creation in the protocol can be seen [here](https://appstorefoundation.org/offer-wall).

## User Acquisition Artefacts

Below is a diagram showing the different artefacts that compose the User Acquisition use case in its most pure form (i.e. not relying on any third-party except for the Ethereum Blockchain), and the interactions between them that make possible that developers reward users for using their apps.

![AsIs](https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/UserAquisitionFlow.png) 

The artefacts from the AppCoins Project used in the User Acquisition use case are:

* ASF SDK ([official documentation](https://github.com/AppStoreFoundation/asf-sdk/wiki/User-Acquisition-SDK))
* ASF Wallet ([Google Play](https://play.google.com/store/apps/details?id=com.appcoins.wallet) & [Aptoide](https://appcoins-wallet.en.aptoide.com/?store-name=asf-store))
* AppCoins token smart contract ([Mainnet](https://etherscan.io/address/0x1a7a8bd9106f2b8d977e08582dc7d24c723ab0db#code) & [Ropsten](https://ropsten.etherscan.io/address/0xab949343E6C369C6B17C7ae302c1dEbD4B7B61c3#code))
* User Acquisition smart contract ([Mainnet](https://etherscan.io/address/0x2b3b93E6a7c56A90c6679da2e8E522Fb292f4B89#code) & [Ropsten](https://ropsten.etherscan.io/address/0x6dbF56Dde265e8E20C81Ac91F3a46cDf4B367104#code))


