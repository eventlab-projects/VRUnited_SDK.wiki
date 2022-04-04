If you open the _VRUnited_Main_ project and open the _PhotonGameLogic_ scene, you will see a GameObject called _AddressablesManager_. It contains a component describing where to look for the adressables data, this is the contents of the **ServerData** folder that was created when building the addressable project. 

[[img/CustomDistribution/case1/00.png]]

By default, it contains 3 paths:
* **../AddressableProjects**: This path is used when [[locally testing|Local Test]] your _AddressableProjects_ in _Desktop_ platforms. 
* **../../AddressableProjects**: This path is used when [[locally testing|Local Test]] your _AddressableProjects_ in _Android_ based platforms. 
* **http://ramonoliva.com/vrunited**: This is the default remote public server used for VRUnited content distribution.

The order is important here. So the application looks for the first path containing a set of valid addressables and loads the addressable assets (avatars and scenes) from that path and the following paths are ignored. This is why on the [[local test section|Local Test#IMPORTANT!!!]], we say that you have to remove the _AddressableProjects_ folder after locally testing your projects, because as it is defined by default local paths have priority over remote paths. 

If you want to use your own server to store the data, simply change the entry corresponding to the remote server and set the URL of the remote root folder that will contain the **ServerData** of your Addressable Projects. As an example, here we show the structure of the default server.

[[img/CustomDistribution/case1/01.png]]

We have a folder for each _AddressableProject_. Also, we have to upload here the **discovercatalogs.php** file, which is basically a php script that looks for all the _AddressableProjects_ data in the remote server. This script is distributed along with the **VRUnited SDK**. 

[[img/CustomDistribution/case1/02.png]]

If we look at each _AddressableProject_ folder, we will see that it basically contains the contents of the local _ServerData_ folder. 

[[img/CustomDistribution/case1/03.png]]

So your remote server will require a similar structure. Also remember to add also the **discovercatalogs.php** script or it won't be possible to find the _AddressableProjects_. 
