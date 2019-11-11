## Windows Build Instructions

In the following list of prerequisites, reference is made to "the folder of your choice".  I use C:\3rdParty as the root for *my* folder of choice, with each project residing therein with it's own folder.  For example: C:\3rdParty\ffmpeg.

The **Optional** prerequisites are exactly that.  The projects that depend on them will fail to build, those that don't will succeed when building the entire solution.

### Prerequisites
* You'll need Visual Studio 2013.  [Community Edition](https://www.visualstudio.com/en-us/news/releasenotes/vs2013-community-vs) will suffice.
* 1GB of free space available
* git tools - [command line](https://git-scm.com/download/win) and/or [TortoiseGit](https://tortoisegit.org/download/)
* glfw - [local fork with Visual Studio 2013 project files](https://github.com/freeflyclone/glfw) - clone to xclass/3rdParty/glfw
* dear imgui - [local fork with Visual Studio 2013 project files](https://github.com/freeflyclone/imgui) - clone to xclass/3rdParty/imgui
*  [Initialize git submodules](https://github.com/freeflyclone/madstyletv/blob/master/xclass/3rdParty/readme.txt) (possibly)
* Zeranoe FFMpeg for Windows - download from [here](https://ffmpeg.zeranoe.com/builds/).  You'll need the "Shared" and "Dev" zip files.  Extract those to a folder of your choice and create an environment variable FFMPEG_DIR that points to that folder.

### Optional
* OpenAL for Windows - download from [here](http://kcat.strangesoft.net/openal-binaries/openal-soft-1.18.1-bin.zip). Extract the zip file to a folder of your choice and create an environment variable OPENAL_DIR that points to that folder.
* OpenCV for Windows - download the self-extracting zip file from [Sourceforge](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/2.4.13/opencv-2.4.13.exe/download).  Run the self-extracting zip file (possibly as Administrator for success), specifying a folder of your choice.  Create an environment variable, OPENCV_DIR, that points to the "build" folder within the extract.  Set another environment variable, OPENCV_VERSION with the value of 2413, corresponding to version 2.4.13 of the library downloaded.
* PhysXSDK - To build the PhysX example, you'll need to get the PhysX SDK from NVidia.  To do that, you'll need to become a registered NVidia developer.  It's free and relatively painless.  See the build instructions at [[PhysX Build|PhysXSDK-Build]] for how to build it for Windows.

***

### Instructions
#### Clone the repository
Command line version:

    cd 'folder-of-your-choice'
    git clone https://github.com/freeflyclone/madstyletv.git

TortoiseGit version:
* Right click [here](https://github.com/freeflyclone/madstyletv.git) and choose your browser's equivalent of "Copy Link Location".
* Browse to the folder of your choice.
* Right click, choose "Git Clone...". You should see:

![TortoiseGit Clone Dialog](https://github.com/freeflyclone/madstyletv/blob/master/docs/tortoise-git-clone.png)

(*Directory:* will be YOUR directory)

* Left click the *OK* button