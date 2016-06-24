##Getting Started

Kha supports multiple workflows:

* [Kode Studio](#kode-studio)
* [Haxelib](#haxelib)
* [Git](#git)

Using Kode Studio is the easiest way of getting started with Kha, followed by the haxelib workflow. Using git is more robust and recommended when starting an actual project with Kha.

#Kode Studio

[Kode Studio](https://github.com/KTXSoftware/KodeStudio) is a fork of [Visual Studio Code](https://code.visualstudio.com/). It is a portable cross-platform IDE optimized for Kha development that comes bundled with a version of Kha and useful extensions. It features debugging support based on VSCode's Chrome debugger, Haxe's JavaScript target, and a modified Kha HTML5 target.

To get started with Kha and Kode Studio, download the build supported by your operating system:

* [Linux (32-bit)](https://github.com/KTXSoftware/KodeStudio-linux32)
* [Linux (64-bit)](https://github.com/KTXSoftware/KodeStudio-linux64)
* [OSX](https://github.com/KTXSoftware/KodeStudio.app)
* [Windows (32-bit)](https://github.com/KTXSoftware/KodeStudio-win32)

From within Kode Studio, open an empty directory on your file system. Press `F1` to open the VSCode command palette, then search for and execute `Init Kha Project`. A project template should now be set up in your project directory.

To build the project, open up the command palette and execute `Compile Kha Project`. If everything was set up correctly in the previous steps an empty black window should open up. Congratulations, you have just built your first Kha project! The result should be located in the `build` directory at the root of your project folder. Note that Kode Studio builds HTML5 projects by default because its debugger is based on the HTML5 Kha target.

The version of Kha used by Kode Studio is located in `[Kode Studio]/resources/app/extensions/kha/Kha`. However, Kode Studio can be configured to use a different one. This is done by opening up Kode Studio user settings (`File > Preferences > User Settings`) and setting the `kha.khaPath` property to the path of your desired Kha library version.

#haxelib
haxelib comes with every regular install of Haxe. Install Kha using `haxelib install kha`.

To create a new Kha project run `haxelib run kha --init` inside of an empty directory. Now you can create some project files using for example `haxelib run kha` (will create a project for the system you're currently running) or `haxelib run kha html5` (html5 project compile and run very fast) or `haxelib run kha flash` (flash currently has the best debugging support). Project files are by default created inside of a build subdirectory.

When using Windows you will eventually have to install Microsoft's dxwebsetup.exe. This is included in Kha's Kore/Tools/krafix subdirectory.

#git
To use Kha's git based workflow you need [git](http://git-scm.com) and [node](http://nodejs.org) (v4.0+). Calls to the build system looks slightly different, instead of `haxelib run kha` you will have to call `node Kha/make`. The `haxelib run kha --init` node equivalent is `node Kha/make --init`.

***Installing NodeJS***

You can get a copy of NodeJS on its site <a target="_blank" href="http://nodejs.org/">here</a> and install it.


***Update NodeJS***

If you have NodeJS already installed make sure it's updated!
You can do so with the following commands.
<pre lang="bash">
sudo npm cache clean -f
node --version
sudo npm install -g n
sudo npm stable
node --version
</pre>


***Starting with Kha***

Kha projects are usually handled using git submodules so that every dependency is properly versioned.
Even the Haxe compiler itself is just a submodule.

If you want to add Kha as a submodule for your git project just use
<pre lang="bash">
git submodule add https://github.com/KTXSoftware/Kha
git submodule update --init --recursive
</pre>

You can also clone the [Empty project](https://github.com/KTXSoftware/Empty) and start from it!
<pre lang="bash">
git clone --recursive https://github.com/KTXSoftware/Empty.git
</pre>


***Using Kha from one place***

If you want to use only one clone of the Kha repository for all of your projects, you can clone Kha in a place in your system, and use this path when use Kha, like `node <kha-path>/make`. To get things easier, create a batch file or script with the complete command.  
In Windows, this can be a .bat file on the windows folder with this:
```
@echo off
node <kha-path>\make %*
```
Or on linux, a shell script:
```
#!/bin/bash
node /<kha-path>/make $@
```


***Updating Kha***

If you want to update the Kha submodules in your repository you can do it with just this command!

<pre>
git submodule foreach --recursive git pull origin master
</pre>

If you are using Kha from a separate place, use the above command in your Kha directory, and after this use this command to update Kha itself:

<pre>
git pull origin master
</pre>
otherwise only the submodules of Kha would be updated. 