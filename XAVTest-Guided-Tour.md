[Mad Style TV Wiki Home](https://github.com/freeflyclone/madstyletv/wiki/Home)

The XAVTest example program demonstrates the use of the FFmpeg libraries to render a multimedia file in the 3D world.  It's a basic program, designed to demonstrate functionality without a lot of distraction, ie: a good starting point.

## Features
* **Supported Formats** - Any FFmpeg supported container format will likely work, provided that the codecs of the elementary streams are supported by a site's installation of FFmpeg.
* **Fully Multithreaded** - The typical _Producer/Consumer_ design pattern is implemented, freeing an instance of a multimedia to run completely of the main rendering thread.
* **Audio & Video streams** - Video is rendering is provided by OpenGL, audio rendering by OpenAL.

The output of the FFmpeg decoders are dumped into circular buffer queues by the respective stream decoding thread(s), and rendered by corresponding presentation threads in the application.

