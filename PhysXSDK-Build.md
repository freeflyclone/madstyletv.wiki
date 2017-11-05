## Building PhysX-3.3/PhysXSDK

* Clone the PhysX-3.3 repository from NVidia's github account
* The default C runtime model for PhysX is static linking, switch it to DLL by downloading and running [this patch](https://raw.githubusercontent.com/freeflyclone/madstyletv/master/patches/0001-Change-all-projects-to-DLL-runtime.patch) in the root of the PhysX-3.3 directory
* Browse with file explorer into **PhysX-3.3\PhysXSDK\Source\compiler\vc12win64**
* Double click on **PhysX.sln** - it should start VS 2013 with the solution
* Select the configuration (Debug|Release) you desire.  (Actually, seems like they both get built)
* Choose **Build Solution** from the **Build** menu
* When the build completes, copy **PhysX-3.3\PhysXSDK\Bin\vc12win64\\*.dll** to madstyletv\bin
* Set an environment variable, **PHYSX_DIR** to **PhysX-3-3\PhysXSDK** as an absolute path. In my case: *C:\Users\evan\src\PhysX-3.3\PhysXSDK*

This should be the complete sequence necessary to prepare for building the PhysXTest project.

Note that these instructions build the 64-bit version of PhysX SDK, thus you will need to ensure that the Solution Platform setting in VS 2013 is set to "x64" when building the MadStyleTV PhysXTest project, as well as the xclass project:

![Solution Platform x64](https://github.com/freeflyclone/madstyletv/blob/master/docs/solution-platform.png)

