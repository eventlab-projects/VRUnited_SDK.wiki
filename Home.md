The architecture of VRUnited is as follows: We have a main project **VRUnited_Main**, which basically contains the networking logic. The assets (mainly avatars and scenes) are distributed into different projects that make use of [Unity Addressables](https://docs.unity3d.com/Packages/com.unity.addressables@1.19/manual/index.html). For this reason, we will call those projects **Addressable Projects** (preceded with an @ in the accompaining figure). 

[[img/AddressableProjects/00.png]]

This architecture has many advantages on the scope of this project:
1. The main project only needs to be rebuilt and redistributed once there is a change on the main networking logic. 
2. Each addressable project is independent to the other ones and a change on a project only affects that project. 
3. It is a highly scalable architecture as people can add new addressable projects with custom avatars and scenes and use them in VRUnited, without the need of rebuilding and redistributing the main project. 

So the main way of extending VRUnited is by creating new **Addressable Projects**. 

