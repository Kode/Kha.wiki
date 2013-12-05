The project most similar to Kha is OpenFL. Like Kha it is a framework for/based on Haxe that provides support for many platforms.
We try to provide a list of the primary differences to Kha (comments are welcome):

OpenFL is based on the Flash APIs. Kha is not concerned with those and instead provides a new API that makes sense for current hardware. But if you are used to Flash, OpenFL will be an easier environment for you.

Kha supports more targets than OpenFL (like XNA, PlayStation Mobile or embeddable standard Java and C#).

Kha provides full 3D support on most targets using a new and easy API and GLSL (with the problem remaining that Adobe's GLSL compiler is not exactly mature - but we have some additional fixes compared to Adobe's latest version).

OpenFL is better supported inside the Haxe community with lots of libraries that build on it. Kha is relatively new.

Kha can easily work completely independent of haxelib. Just clone --recursive a Kha project and you have everything you need and everything is versioned. This improves robustness considerably. A haxelib version however will be provided, too.

Kha does not try to directly compile projects completely. Instead it creates project files for the most popular IDEs, allowing you to debug, profile, tweak, develop or just compile the project. This is a little less convenient but much more flexible.

Kha favors static compilation. By default no dynamically linked libraries are needed or created.

Kha includes a complete 2D game engine.