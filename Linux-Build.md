## GNU Make
The Linux version of the project uses hand-crafted Makefiles for building.  Specifically, GNU Make is used because it's available widely on Linux distributions, and for the BSD variants of Unix (which are not yet supported) it's available.  So be sure you have a complete GCC and GNU Make environment already set up.

It is assumed that the reader is already familiar with the prerequisites.

Work is in progress for automating the installation of all required prerequisites, it is not yet complete. At the moment, OpenCV and OpenAL are brought in as git submodules, but not automatically.  So after a clone of the repository, a one time initialization of the submodules is required.  See the [GitHub](https://github.com/blog/2104-working-with-submodules) documentation for details.

###  Prerequisites
* FFmpeg - Open source multimedia libraries
* OpenCV - Open source computer vision libraries
* OpenAL - Open source audio 3D positional libraries