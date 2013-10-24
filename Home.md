Kha is a complete and super portable software development platform. To get started, git clone --recursive one of the Kha example projects on the KTX github page, cd to the checkout directory and call Kha/Tools/hake/hake{.exe|-osx|-linux}. This will create a FlashDevelop project in a build subdirectory. To create a project for a different system than the one you are currently running, attach one of the following parameters to the hake call:

windows
linux
android
windowsrt
osx
ios
html5
flash
wpf
xna
java
psm
dalvik

If you are not building for html5 or flash, a separate system-build directory will be created inside the build subdirectory, containing the translated sources and a project for the native IDE of the target (Visual Studio, XCode, Code::Blocks or Eclipse respectively).