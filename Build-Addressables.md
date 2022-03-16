Once you have defined your addressable assets, it is time to build and distribute them, so they will be available by anybody using VRUnited. To do so, open the _Addressables Groups_ window, which is located at _Window > Asset Management > Addressables > Groups_. 

[[img/AddressableProjects/AddressableAssets/setup001.png]]

Now you have 2 options: either you [make a full build](#making-a-full-build) or [update a previous build](#making-an-update-build). 

## Making a full build

This method is recommended when you are locally testing the Addressables project, before distributing it. Select _Build > New Build > Default Build Script_ on the Addressables groups window.

[[img/AddressableProjects/Build/00.png]]

Once it is finished, you will see that a new folder called **ServerData** has been created in the root of your project. And inside that folder, you will find the addressables build you have done for the current build platform. 

[[img/AddressableProjects/Build/01.png]]

Take into account that, before making a full build, first **you should manually remove the previous build data** (if any), i.e., the contents of the _ServerData_ folder. 

## Making an update build

This solution makes more sense when you have already deployed your Addressable Project in VRUnited. An **update build** is basically a differential build of the previous one. This way, the required data to be downloaded by the client is significantly reduced. To perform an update build, it is necessary that you have done a full build at least once. Select _Build > Update a Previous Build_. 

[[img/AddressableProjects/Build/02.png]]

Locate the _addressables_content_state.bin_ file produced by the build you are updating. The default location is in your _Assets/AddressableAssetsData/TargetPlatform_ folder.

[[img/AddressableProjects/Build/03.png]]

## IMPORTANT!!!

Take into account that **Addressables are platform dependant**, so if you are supporting multiple platforms, you have to switch the platform in your Unity project and repeat the build process for the new platform. 
