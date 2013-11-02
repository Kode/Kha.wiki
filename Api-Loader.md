# Loader

The Loader keeps track of all available assets of your project. The assets are managed using a [project.kha](project.kha) file and organized in named rooms which can be loaded at runtime. A subclass of Game called LoadingScreen is part of Kha and can be used to easily show a loading screen while the Loader is busy. It can also be used as an example to implement a custom loading screen.