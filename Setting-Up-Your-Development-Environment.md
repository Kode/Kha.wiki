## Setting Up Your Development Environment

### Setting up Kode Studio
[Kode Studio](https://github.com/KTXSoftware/KodeStudio/releases) is tailor made for Kha, no setup needed.

### Setting up FlashDevelop
[FlashDevelop](http://www.flashdevelop.org/) comes with Haxe support out of the box.
Also khamake creates FlashDevelop projects automatically in the build subdirectory of your project.

### Setting up SublimeText 3
First install Sublime Text 3 you can find it here: http://www.sublimetext.com/3

After installing it, you need the Package Control, you can find it here: https://packagecontrol.io/installation

Once you have it open the Package controller and install the following packages:
* 1337 Color Scheme
* Color Highlither
* Neon Color Scheme
* Haxe

To make autocomplete to work, create a project with khamake, open the project directory in sublime text, expand the build folder, then right click in the hxml file of your target and choose "Add haxe build file to project".