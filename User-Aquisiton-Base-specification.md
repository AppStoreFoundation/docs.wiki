User acquisition relies on campaigns created by developers wanting to promote their applications to users. As a user installs an application from an active user acquisition campaign, a Proof of attention starts to be computed. In this Section we will start by specifying the constitution of a Proof of attention and how it is computed, validated (through a smart contract) and how a user is rewarded. 

![AsIs](https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/UserAquisitionFlow.png) 

### User acquisition campaign creation
A developer interested in promoting his application through the User Acquisition mechanism is required to register a campaign in the blockchain. Thus, campaign registration can be done through a web frontend. An example **relying exclusively in the smart contract** can be seen [here](https://www.appstorefoundation.org/campaign).

In order to create a user acquisition campaign, a developer must provide the following information:

| Name | Description |
| --- | --- |
| Package name | Package name of the app promoted in the campaign |
| Start date | Date on which the campaign will start to be valid |
| End date | Date on which the campaign will no longer be valid |
| price | Value the developer is willing to pay for a single user acquisition |
| budget | Total value a developer is willing to pay for the campaign |
| App Vercode | Version codes of the app which are include in the user acquisition campaign |  
| Country list | Countries where the campaign is valid (For country encoding see [asf-contracts wiki](https://github.com/AppStoreFoundation/asf-contracts/wiki)) |

### Offer wall 

### Proof of attention specification
Considering a base specification for user acquisition, a proof of attention is computed through the [ASF SDK](https://github.com/AppStoreFoundation/asf-sdk), once a supported application is opened by a user for the first time. A proof of attention is computed during the time a user is using the application and ends it's computation after 2 minutes of continuous use of the application by the user. 

A proof of attention is inspired in Bitcoin's consensus mechanism [Proof-of-work](https://en.bitcoin.it/wiki/Proof_of_work), where a piece of data which is difficult to produce but easy to verify. In case of the proposed proof of attention, 12 timestamps spaced 10 seconds from each other and it's respective nonces need to be calculated in order to achieve a proof of attention.
Each nonce provides a correct part of the proof of attention, as long as the final hash starts with 4 leading zeros.
The following algorithm present an implementation on how to calculate a valid nonce: 

```python
def calculateNonce(packageName, timestamp):
    byteArray = packageName  
    byteArray += timestamp  
    hash = sha256(byteArray)

    nonce = 0
    while not sha256(byteArray+nonce).startwith('0000'):
        nonce += 1
   return nonce
```

A proof of attention is then specified as:

| Name | Description |
| --- | --- |
| bidId | Campaign id to which the proof of attention refers |
| Package name | Package name of the app promoted in the campaign |
| 12 nonces | List of nonces calculated using the above mentioned algorithm |
| 12 timestamps | List of timestamps used to calculate the corresponding nonces |

When submitting a proof of attention to the blockchain additional information is sent :

| Name | Description |
| --- | --- |
| Wallet Name | Campaign id to which the proof of attention refers |
| AppStore Address | Appstore who will receive appstore share of the proof of attention |
| OEM Address | OEM who will receive OEM share of the proof of attention |
| Country Code | Country from which the proof-of-attention was submitted |
 
Once the smart contract verifies the validity of the proof of attention, the amount of AppCoins defined for each installation will be transferred. When an error occurs validating the submitted proof of attention, the user will not be rewarded. The following events can be emitted by the smart contract as result of processing a proof of attention:

| Event Type | Message | Sumbmission Result |
| --- | --- | :---: |
| PoARegistered | bid , PackageName, 12 timestatmps, 12 nonces, walletName, countryCode | :heavy_check_mark: |
| Error | "registerPoA", "Registering a Proof of attention to a invalid campaign" | :x: |
| Error | "registerPoA", "Proof-of-attention should have exactly 12 proofs" | :x: |
| Error | "registerPoA", "Nounce list and timestamp list must have same length" | :x: |
| Error | "registerPoA", "Timestamps should be spaced exactly 10 secounds" | :x: |
| Error | "registerPoA", "Incorrect nounces for submited proof of attention" | :x: |
| Error | "registerPoA", "User already registered a proof of attention for this campaign" | :x: |