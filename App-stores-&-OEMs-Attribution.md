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
This method, The App with request either the Local storage or operating system (data base) for the assign Store.

#### 2. Install Broadcast
When the app is installed, it broadcasts the store and the OEM. This methods fetchs those values.

#### 3. Device file
This method will check if there is a assigned Store or OEM in the device file.

#### 4. APK File
This method will check the installed APK file for the store and the OEM.

The attribution flow can be represented in the following image:

<p align="center">
<img
 src="https://raw.githubusercontent.com/wiki/AppStoreFoundation/docs/imgs/AttributionOEMFlow.png"
 alt="Attribution OEM Flow"
 align="center"
width="100%"
/>
</p>