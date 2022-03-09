To add a scene in VRUnited, start by selecting the scene you want to import. For example, I have created this very simple scene with a red cube and a blue sphere. Create a new **GameObject** and add the **VRUSpawnerPoints** component to it. Now you can start adding spawn points to it. A **Spawn Point** indicates the position and rotation where the participants will appear when they enter the room. In that case we have defined 2 spawn points. Mark the scene as **Addressable** in the inspector window. 

[[img/AddressableProjects/AddressableAssets/addScene000a.png]]

Next you have to Create a new **VRUSceneSettings** for this scene. To do so, select any Assets folder in your project, and then right click with your mouse and select Create > VRUnited > SceneSettings. This object will be automatically configured as an Addressable and will be added to the Addressable group with the corresponding label. 

The VRUSceneSettings basically exposes some required data for VRUnited to properly load the scene. You just need to configure the required settings for the scene you have previously added to the Addressables Groups:
* **Scene**: A reference to the addressable scene. 
* **Display Name**: A descriptive name of the scene. 
* **Thumbnail**: A preview image of the scene. 

[[img/AddressableProjects/AddressableAssets/addScene02.png]]