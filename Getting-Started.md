## Getting Started

Kha supports multiple workflows:

* [Kode Studio](#kode-studio)
* [Git](#git)

Using Kode Studio is the easiest way of getting started with Kha, followed by the haxelib workflow. Using git is more robust and recommended when starting an actual project with Kha.

# Kode Studio

[Kode Studio](https://github.com/Kode/KodeStudio) is a fork of [Visual Studio Code](https://code.visualstudio.com/). It is a portable cross-platform IDE optimized for Kha development that comes bundled with a version of Kha and useful extensions. It features debugging support based on VSCode's Chrome debugger, Haxe's JavaScript target, and a modified Kha HTML5 target.

To get started with Kha and Kode Studio, download the build supported by your operating system:

[Download Kode Studio](https://github.com/Kode/KodeStudio/releases)

From within Kode Studio, open an empty directory on your file system. Press `F1` to open the VSCode command palette, then search for and execute `Init Kha Project`. A project template should now be set up in your project directory.

To build and run the project hit `F5`. If everything was set up correctly in the previous steps an empty black window should open up. Congratulations, you have just built your first Kha project! The result should be located in the `build` directory at the root of your project folder. Kode Studio contains two debuggers, an HTML5 based debugger which is used by default and the Krom debugger which is more advanced but not yet as stable. You can switch the debugger in the debug panel which you can select on the left side. To build for any other target hit `Ctrl+Shift+B` which brings up a list of the available targets. You can also change which target is used for code completion via a small drop down menu at the bottom of the window (HTML5 is selected by default).

The version of Kha used by Kode Studio is located in `[Kode Studio]/resources/app/kodeExtensions/kha/Kha`. However, Kode Studio can be configured to use a different one. This is done by opening up Kode Studio user settings (`File > Preferences > User Settings > Extensions > Kha configuration`) and setting the `Kha Path` to the path of your desired Kha library version.

# git
To use Kha's git based workflow you need [git](http://git-scm.com) and [node](http://nodejs.org) (v8.9+).

To create a new Kha project run `node /path/to/Kha/make --init` inside of an empty directory. Now you can create some project files using for example `node /path/to/Kha/make` (which will create a project for the system you're currently running) or `node /path/to/Kha/make html5` (html5 projects compile and run very fast). Project files are by default created inside of a build subdirectory.

When using Windows and the Direct3D9 backend (by default it uses a Direct3D11 backend) you will eventually have to install Microsoft's dxwebsetup.exe. This is included in Kha's Kore/Tools/krafix subdirectory.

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
git submodule add https://github.com/Kode/Kha
git submodule update --init --recursive
</pre>

You can also clone the [Empty project](https://github.com/Kha-Samples/Empty) and start from it - but make sure to update Kha afterwards (see below).
<pre lang="bash">
git clone --recursive https://github.com/Kha-Samples/Empty.git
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

If you want to update the Kha submodule in your repository follow this procedure:

<pre>
cd Kha
git pull origin master
git submodule update --init --recursive
</pre>

You can alternatively use a shortcut to update each submodule to the latest commit on its respective branch:

<pre>
git submodule update --init --recursive --remote
</pre>

Note that due to the --remote parameter this is slightly different to the previous procedure - you will get the very latest version of every submodule within Kha itself instead of the versions Kha is pointing to. This can in rare cases break Kha when you get a module which was recently updated but not yet tested within Kha but most of the time Kha points to the latest revisions of all of its submodules anyway.

As a general safety measure please consider running `git status` in your Kha directory to see what's going on. This will also show when Kha's submodules are at different revisions than the ones Kha points to.

# Quick Setup
These are steps on using Kha from one directory & then pointing to it within Kode Studio. So we can use the most up to date version of Kha
* Install [**NodeJS**](https://nodejs.org) (this is optional and only required if you want to use Kha from the command line)
* Choose a location where you want Kha to install. This can be either somewhere public or kept hidden but the location needs to be writeable.
* Point your command line/terminal to your chosen folder
* Input this:
<pre lang="bash">
git clone --recursive https://github.com/Kode/Kha.git
</pre>
* Within [**Kode Studio**](https://github.com/Kode/KodeStudio), go to `Preferences > Settings`
* Type in the path to where Kha has been installed. Example:
<pre lang="bash">
"kha.khaPath": "/my/path/to/kha"
</pre>
Kode Studio will from now on use your manually downloaded version of Kha which you can keep up to date via the method described in the **Updating Kha** section above.