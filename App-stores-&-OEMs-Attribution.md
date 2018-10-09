## The Attribution Process

As represented in the image below, there are four distinct methods to fetch the Store and the OEM.

![Attribution Table](https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionTable.png)
<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionTable.png"
 alt="Attribution Table"
/>
**When the App wants to know what store or OEM is eligible for rewards it will follow the four steps sequentially. This means that the App will try the first method (Android DB + MAP) to get the the eligible store, if it fails, it then will try the second method (Install Broadcast) and so on. The same is applied to OEM.**

#### The four available methods are:

#### 1. Android DB + MAP
This method

![Attribution OEM Flow](https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionOEMFlow.png)
<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionOEMFlow.png"
 alt="Attribution OEM Flow"
/>