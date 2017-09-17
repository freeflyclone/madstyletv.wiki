## Building PhysX-3.3/PhysXSDK

* Clone the PhysX-3.3 repository from NVidia's github account
* Browse with file explorer into **PhysX-3.3\PhysXSDK\Source\compiler\vc12win64**
* Double click on **PhysX.sln** - it should start VS 2013 with the solution
* Select the configuration (Debug|Release) you desire.  (Actually, seems like they both get built)
* Choose **Build Solution** from the **Build** menu
* When the build completes, **PhysX-3.3\PhysXSDK\Bin\vc12win64\\*.dll** to madstyletv\bin
* Set an environment variable, **PHYSX_DIR** to **PhysX-3-3\PhysXSDK** as an absolute path. In my case: *C:\Users\evan\src\PhysX-3.3\PhysXSDK*

This should be the complete sequence necessary to prepare for building the PhysXTest project.