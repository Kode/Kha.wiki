You need **node.js** for compiling to Windows, much like every system target. You will use [**khamake**](https://github.com/Kode/khamake) for building your project.

When compiling on windows with hxcpp, there are six supported Visual Studio versions: **vs2010**, **vs2012**, **vs2013**, **vs2015**, **vs2017**, or **vs2019** (default and recommended). You also have a large array of graphics APIs: **direct3d9**, **direct3d11** (default), **direct3d12**, **opengl** or **vulkan**.
You can specify a Visual Studio version by using the `-v` or `--visualstudio` command line arguments and you can specifiy a graphics API with `-g` or `--graphics`.

Example command to build a Windows project for Visual Studio 2019 with Vulkan:
```
node Kha/make -g vulkan -v vs2019
```
When your haxe code is built in cpp, use the corresponding version of Visual Studio for building the generated C++ code (_note : you need tools for building c++ code_).