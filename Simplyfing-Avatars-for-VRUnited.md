As _VRUnited_ is intended to be cross-platform, it is important to make sure that graphic resources are correctly optimized to work on a variety of platforms, from high end VR ready computers to VR mobile platforms. In that sense, we use [QuickLOD](https://github.com/eventlab-projects/com.quickvr.quicklod), a simplification tool that works on top of [Simplygon](https://www.simplygon.com/), the current standard in 3D content optimization for games. This page treats the specific case of simplifying an avatar created using the internal avatar creation tool from the _EventLAB_. 

So the first step is to install _QuickLOD_ on your project and make sure that the package is correctly working before moving on. Then simply create a new scene and import the avatar you want to simplify. 

[[img/SimplifyAvatars/00.png]]

Then on the upper menu, select _QuickVR > QuickLOD > MeshSplitter_, and in the _Sources_ field drag and drop the avatar you have just added in the scene. The sources field is an array, so you can add multiple avatars and they will be processed at once. Next simply click on _Process Fusce Character_ on that same window and wait for the process to end. It takes about 5 minutes to process each avatar. 

[[img/SimplifyAvatars/01.png]]

If everything goes right, you will end up with a new avatar on the scene with the same name of the original one and the suffix _SPLITTED_MERGED. This is your simplified avatar ready to use for _VRUnited_. You can set the avatars side to side and switch to _Shaded Wireframe_ view to make an idea of the simplification process performed. 

[[img/SimplifyAvatars/02.png]]