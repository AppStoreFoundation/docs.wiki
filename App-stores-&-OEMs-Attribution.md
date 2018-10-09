## The Attribution Process

As represented in the image below, there are four distinct methods to fetch the Store and the OEM.

<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionTable.png"
 alt="Attribution Table"
style="margin: auto; text-align: center; width: 100%"
align="center"
width="100%"
margin="20px"
/>
**When the App wants to know what store or OEM is eligible for rewards it will follow the four steps sequentially. This means that the App will try the first method (Android DB + MAP) to get the the eligible store, if it fails, it then will try the second method (Install Broadcast) and so on. The same is applied to OEM.**

#### The four available methods are:

#### 1. Android DB + MAP
This method

<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionOEMFlow.png"
 alt="Attribution OEM Flow"
 align="center"
width="100%"
margin="20px"
/>