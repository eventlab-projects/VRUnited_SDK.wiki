You can locally test your **Addressable Project** in VRUnited before uploading it to the server where it will be publicly accessible. This only works on the **desktop platform** (with or without VR). To do so, proceed as follows:

1. First of all, your addressable projects needs to be contained in a folder named **AddressableProjects**. 

2. Download the latest [VRUnited build](https://github.com/eventlab-projects/VRUnited_Builds/releases/) and copy the build corresponding to your system in the root folder containing the **AddressableProjects** folder.  

[[img/AddressableProjects/LocalTest/00.png]]

Now simply execute the VRUnited build. If everything has been done correctly, you will see that you can unlock your new avatars (if any has been defined in the project) by introducing the corresponding avatar code in the _Avatar Selector_ screen:

[[img/AddressableProjects/LocalTest/01.png]]

If you proceed to create a room, you will see that now you are able to select the new scene that you have added. 

[[img/AddressableProjects/LocalTest/02.png]]

And if you select that scene, the scene should load and the avatar should appear on the first spawning point, with the given position and rotation. 

[[img/AddressableProjects/LocalTest/03.png]]

If your avatar and/or scene does not appear, doublecheck that you have setup your Addressable Project correctly. Also check if there is any information in the [log file](https://docs.unity3d.com/Manual/LogFiles.html) that could help you to find the source of the error. 

