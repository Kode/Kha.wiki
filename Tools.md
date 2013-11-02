Kha is accompanied by a small collection of tools to help you build your project.

## Haxe
[Haxe](http://haxe.org), the programming language used in Kha, is a strongly typed, curly-braced language similar to ActionScript. It's defining feature is that it can be compiled to several target languages. Kha makes extensive use of that.
Haxe is a well documented open source project - before getting startet with Kha, please have a closer look at the [official Haxe documentation](http://haxe.org/doc).

## kfx
[kfx](https://github.com/KTXSoftware/kfx) is a GLSL transcompiler, which outputs different kinds of GLSL and HLSL. It is based on Google's [ANGLE](https://code.google.com/p/angleproject).

## hake
[hake](https://github.com/KTXSoftware/hake) is Kha's build and asset encoding tool. It creates FlashDevelop project files and calls other tools like kfx and kake as needed.

## kake
[kake](https://github.com/KTXSoftware/kake) is a C++ build tool and is used by hake to create project files for Visual Studio, XCode or Code::Blocks for all native targets.