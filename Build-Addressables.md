Once you have defined your addressable assets, it is time to build and distribute them, so they will be available by anybody using VRUnited. To do so, open the _Addressables Groups_ window, which is located at _Window > Asset Management > Addressables > Groups_. 

[[img/AddressableProjects/AddressableAssets/setup001.png]]

Now you have 2 options: either you [make a full build](#making-a-full-build) or [update a previous build](#making-an-update-build). 

## Making a full build

This method is recommended when you are locally testing the Addressables project, before distributing it. Take into account that each time you do a full build, first **you should manually remove the previous build data**, i.e., the contents of the folder _ServerData_, which is located at the root folder of the project. To do a full build, select _Build > New Build > Default Build Script_ on the Addressables groups window.

[[img/AddressableProjects/Build/00.png]]

Once it is finished, you will see that a new folder called **ServerData** has been created in the root of your project. And inside that folder, you will find the addressables build you have done for the current build platform. 

[[img/AddressableProjects/Build/01.png]]

## IMPORTANT!!!

Take into account that **Addressables are platform dependant**, so if you are supporting multiple platforms, you have to switch the platform in your Unity project and repeat the build process for the new platform. 
