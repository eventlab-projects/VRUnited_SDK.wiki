There are two main scenarios which requires you to create a custom VRUnited distribution:

* **[[Case 1:|Defining the Addressables server]]** You want to use your own server for content distribution, i.e., where the Addressables data generated is stored. This way, you manage which assets (Avatars and Scenes) the users using your distribution will have access to. 

* **[[Case 2:|Adding custom logic]]** You want to introduce custom scripts in your scenes. The main limitation of Unity's Addressables system is that scripts and dlls cannot be marked as Addressables. If the scene you are creating has custom scripts (other than the ones contained in the VRUnited SDK), those scripts need to be included in the main VRUnited project as well. 

Whichever is your specific case (or both), you need to do create **your own VRUnited distribution**. In the present moment, the VRUnited main project repo is private, and only invited members are allowed to access to it. If you are in that group, click on the [following link](https://github.com/eventlab-projects/VRUnited) and you will be redirected to the repo page. Then simply, clone the project into your computer. 

