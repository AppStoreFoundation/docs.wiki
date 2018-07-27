One of the use cases of the AppCoins Protocol is enabling in-app purchases (IAP) using Blockchain technology and the APPC token. By putting in-app purchases data in the Blockchain, developers can completely verify and validate purchases done by users in their apps. In addition, developers receive revenue generated from in-app purchases directly, thus avoiding the need for payment processing to be done by banks and by the app store, which means less fees and wait time.

## IAP Use Case Components
Below is the diagram of the IAP use case with the necessary components and interactions between them, which enable users to effectively pay for in-app items using APPC.

**INSERT DIAGRAM**

### Creating SKUs
While developing an app and integrating the App Store Foundation (ASF) SDK, the developer should create the SKUs and manage them inside the app. Since ASF is agnostic of third parties and is focused in developing the reference implementation of the AppCoins Protocol, there is no backend for managing SKUs and purchases. This means that both the definition and management of SKUs should be done inside the app and the ASF SDK.

You can check out the detailed guide to integrate the ASF SDK in its [official documentation](https://github.com/AppStoreFoundation/asf-sdk/wiki/In-App-Billing-(IAB)-SDK), but the interface to create SKUs is shown below.

``` 
  public static AppCoinsIab appCoinsSdk;

  private final String developerAddress = "0x4fbcc5ce88493c3d9903701c143af65f54481119";

  @Override public void onCreate() {
    super.onCreate();

    appCoinsSdk = new AppCoinsIabBuilder(developerAddress).withSkus(buildSkus())
        .withDebug(true)
        .createAppCoinsIab();
  }

  private List<SKU> buildSkus() {
    List<SKU> skus = new LinkedList<>();

    skus.add(new SKU(Skus.SKU_GAS_LABEL, Skus.SKU_GAS_ID, BigDecimal.valueOf(1)));
    skus.add(new SKU(Skus.SKU_PREMIUM_LABEL, Skus.SKU_PREMIUM_ID, BigDecimal.valueOf(2)));

    return skus;
  }
```

### Buying in-app items
When a user clicks in an in-app item to buy it, the ASF SDK interacts with the ASF Wallet for the payment to take place. The interface in the ASF SDK to start a payment in the ASF Wallet is the following:
```
appCoinsSdk.buy(SKU_GAS, this).subscribe(() -> {
      // In this case the buy process was triggered as expected.
}, throwable -> {
      // There was an error triggering the buy process.
});
```

This method abstracts the developer from the communication between the SDK and the Wallet, which is implemented while being compliant with the EIP681. Any Wallet or app compliant with it should be able to trigger a payment in the ASF Wallet. An EIP681-compliant URI that triggers the payment of an in-app item has the structure shown below.
```
ethereum:APPC_CONTRACT_ADDR@CHAIN_ID/buy?uint256=SKU_PRICE&address=DEV_ADDR&store_address=STORE_ADDR&oem_address=OEM_ADDR&data=SKU_ID&iabContractAddress=IAB_CONTRACT_ADDR
```

Its parameters are:

| Variable | Description | Possible Values |
|--------------------|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| APPC <br> Contract <br> Address | The smart contract <br> address of the APPC token | Mainnet --> 0x1a7a8BD9106F2B8D977E08582DC7d24c723ab0DB <br> Ropsten --> 0xab949343E6C369C6B17C7ae302c1dEbD4B7B61c3 |
| Chain <br> ID | The ID of the chain <br> to be used for the payment | Mainnet --> 1 <br> Ropsten --> 3 |
| SKU <br> Price | The price of the <br> in-app item in **Wei** | - |
| Developer <br> Address | The Ethereum address of the <br> developer's wallet that should receive <br> the corresponding share of the payment (85%) | Any Ethereum wallet address |
| App <br> Store <br> Address | The Ethereum address of the <br> app store's wallet that should receive <br> the corresponding share of the payment (10%) | Any Ethereum wallet address |
| OEM <br> Address | The Ethereum address of the <br> OEM's wallet that should receive <br> the corresponding share of the payment (5%) | Any Ethereum wallet address |
| SKU <br> ID | The ID of the SKU being <br> bought in hexadecimal | - |
| IAB <br> Contract <br> Address | The address of the  <br> smart contract handling IAP | Mainnet --> 0xb015D9bBabc472BBfC990ED6A0C961a90a482C57 <br> Ropsten --> 0xB040e69BD4b1025EF6dA958CAc7464730933dB71 |