## The Attribution Process

As represented in the image below, there are four distinct methods to fetch the Store and the OEM.
<p align="center">
<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionTable.png"
 alt="Attribution Table"
style="margin: auto; text-align: center; width: 100%"
/>
</p>

When the App wants to know what store or OEM is eligible for rewards it will follow the four steps sequentially. This means that the App will try the first method (Android DB + MAP) to get the the eligible store, if it fails, it then will try the second method (Install Broadcast) and so on. The same is applied to OEM.

### Available methods:

#### 1. Android DB + MAP
This method, The App with request either the Local storage or the design oprating system (data base) for the assign Store.

#### 2. Android DB + MAP
This method, The App with request either the Local storage or the design oprating system (data base) for the assign Store.

#### 3. Android DB + MAP
This method, The App with request either the Local storage or the design oprating system (data base) for the assign Store.

#### 4. Android DB + MAP
This method, The App with request either the Local storage or the design oprating system (data base) for the assign Store.

<p align="center">
<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionOEMFlow.png"
 alt="Attribution OEM Flow"
 align="center"
width="100%"
/>
</p>