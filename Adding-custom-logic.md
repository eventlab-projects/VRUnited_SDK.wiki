The main limitation of _Unity's Addressable_ system is that scripts and dlls cannot be marked as _Addressables_. The reason behind this is that all the code of a Unity application need to be compiled into assemblies and it is not possible to load compiled assemblies at runtime dinamically. This guarantees that an external user cannot include unwanted behaviour into your application. 

So in short, any new script introduced in your _AddressableProjects_ needs to be included also into your _VRUnited_ main project distribution. There are multile ways of doing this, you can just copy the scripts from your _AddressableProject_ to your _VRUnited_ main project, but in the official _VRUnited_ implementation, we create a new [custom Unity package](https://docs.unity3d.com/Manual/CustomPackages.html) for each _AddressableProject_ that will contain the code of that project. Let's see how it looks on the official _VRUnited_ distribution. 

Open the _VRUnited_ main project and, in the _Project_ window, in the _Packages_ section, you will see that there are several packages starting with **VRUnited.Custom...**.  

[[img/CustomDistribution/case2/00.png]]

If we look at the contents of these packages, we will see that they basically contain the new scripts corresponding to that specific _AddressableProject_. 

[[img/CustomDistribution/case2/01.png]]

In that specific case, the **VRUnited.Custom.Restaurant** is a very basic package that mainly contains the scripts needed to interact with the food on the table. But the logic and the scripts could be arbitrarily complex. Remember also that you will need to create one (or multiple) [assembly definition](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html), and you will need to define its dependencies on other packages, if any. For more information, please refer to the official Unity documentation on [custom packages](https://docs.unity3d.com/Manual/CustomPackages.html). 

[[img/CustomDistribution/case2/02.png]]

This package is also included in the corresponding _AddressableProject_. In order to be sure that both, the _AddressableProject_ and the _VRUnited_ main project have the same package version, the package (in that case **VRUnited.Custom.Restaurant**) is defined as a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) in both projects. We use [TortoiseGit](https://tortoisegit.org/) as a git client, as we find it very easy to use and intuitive, but it is up to you to decide which git client you want to use or you feel more confortable with. The important thing is that at the end, both projects contain the package as a git submodule and both are at the same git revision. 

[[img/CustomDistribution/case2/03c.png]]

As we have said it earlier, this is how we manage the _VRUnited_ main project will have the custom scripts introduced by the _AddressableProjects_ and that they are at the same version. But it is not mandatory to do it that way, you can simply copy the scripts from the _AddressableProjects_ to the _VRUnited_ main project and to manually keep track of the changes, but at the end, the idea is that any new script introduced by an _AddressableProject_ must be contained also in the _VRUnited_ main project.  