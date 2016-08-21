## Setting Up Your Development Environment

### Setting up Kode Studio
[Kode Studio](https://github.com/KTXSoftware/KodeStudio/releases) is tailor made for Kha, no setup needed.

### Setting up HaxeDevelop
You can not create Kha projects right within [HaxeDevelop](http://haxedevelop.org) but if you run khamake
it will create a HaxeDevelop project inside the build subdirectory of your project for your chosen target
system. Load it into HaxeDevelop and you're ready to go.

### Setting up Sublime Text
Download and install [Sublime Text](http://www.sublimetext.com) and [Package Control](https://packagecontrol.io/installation).

Use Package Control to install the **Haxe** package.

To make autocomplete work, create a project with khamake, open the project directory in Sublime Text, expand the build folder, then right click the hxml file of your target and choose "Add haxe build file to project".