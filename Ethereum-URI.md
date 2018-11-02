
## Android Intent

If an Android App is sure that a compatible AppCoins wallet is installed, it can use an Android intent directly calling the wallet instead of a HTTP URL. 

An EIP681A-compliant URI intent that triggers the payment of an in-app item has the structure shown below.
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
