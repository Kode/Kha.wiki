Kha has several samples available for you to try!

The git urls are as follows:
* [3D example](https://github.com/KTXSoftware/MeshLoader.git)
* [Blocks From Heaven](https://github.com/KTXSoftware/BlocksFromHeaven.git)
* [Shader](https://github.com/KTXSoftware/Shader.git)
* [Ploing](https://github.com/KTXSoftware/Ploing.git)
* [TPlayer](https://github.com/KTXSoftware/TPlayer.git)
* [Velvet Worm](https://github.com/KTXSoftware/VelvetWorm.git)

_git clone --recursive_ one of the projects -
or if you want a fresh start, type:
_git clone --recursive https://github.com/KTXSoftware/Empty.git_

If you use kha from haxelib it is sufficient to do a plain clone (without the --recursive option).

A complete clone can take a while, because it contains the complete source history of all used libraries. You can omit the history by adding the --depth=1 parameter.

Navigate to the directory and execute `node Kha/make flash` or `haxelib run kha flash`. This will create a FlashDevelop project file in a build subdirectory. You can load and build this project directly. Development is usually done in Flash due to the excellent debugging support in FlashDevelop. When everything is done, call khamake again with a different parameter to build your project for a different system.

To build from the command line, you can run `haxelib run kha --compile` (compiles only) or `haxelib run kha --run` to build and run.

Currently supported parameters for khamake are:
* windows
* linux
* android
* android-native
* windowsapp
* osx
* ios
* html5
* flash
* wpf
* xna
* java
* psm
* tizen
* unity

If you are not building for html5 or flash, a separate system-build directory will be created inside the build subdirectory, containing the translated sources and a project for the native IDE of the target (Visual Studio, XCode, Code::Blocks or Eclipse respectively).

khamake tries to encode all assets for you automatically but due to the mp3 and aac patent restrictions those encoders are not included. To let khamake use external encoders for that job, call it like this:

    node Kha/make flash --aac "/path/to/faac -o {out} {in}" --mp3 "/path/to/lame -S -h {in} {out}" --webm "/path/to/ffmpeg -i {in} {out}" --h264 "/path/to/ffmpeg -i {in} {out}"