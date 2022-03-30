If you open the _VRUnited_Main_ project and open the _PhotonGameLogic_ scene, you will see a GameObject called _AddressablesManager_. It contains a component describing where to look for the adressables data, this is the contents of the **ServerData** folder that was created when building the addressable project. 

[[img/CustomDistribution/case1/00.png]]

By default, it contains 3 paths:
* **../AddressableProjects**: This one is used 
, one local, pointing to a folder at the same level than the VRUnited_Main project and one remote that it is pointing to the remote root folder where the ServerData is stored. 

The local path is used mainly in the development stage, when we are building and constructing the addressable project. Once we are happy and want to distribute it, we upload the ServerData to the remote server. 

So to test it locally, you have to copy the **ServerData** folder into a folder inside the **AddressableProjects**, as described in [[Local Test]].

If you want to use your own server to store the data, simply change the entry corresponding to the remote server (or add a new entry) and set the URL of the remote root folder that will contain the **ServerData** of your Addressable Projects.
