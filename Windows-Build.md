## Windows Build Instructions

### Pre-requisites
* You'll need Visual Studio 2013.  [Community Edition](https://www.visualstudio.com/en-us/news/releasenotes/vs2013-community-vs) will suffice.
* 1GB of free space available
* git tools - [command line](https://git-scm.com/download/win) and/or [TortoiseGit](https://tortoisegit.org/download/)
* Zeranoe FFMpeg build - download from [here](https://ffmpeg.zeranoe.com/builds/).  You'll need the "Shared" and "Dev" zip files.  Extract those to a folder of your choice and create an environmnet variable FFMPEG_DIR that points to that folder.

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