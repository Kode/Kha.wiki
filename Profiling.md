Your app is running slow or allocates ton's on memory, well it's time to profile it!

## Flash target
### Adobe Scout
  * Get it here: https://www.adobe.com/products/scout.html, it's free but requires registration on the Adobe site

#### Setup
Make sure port 7934 is open and unused. For basic instrumentation (Framerate, cpu usage, ...) no further setup is required. For more advanced instrumentation (Memory (de)allocation, Stage3d captures) edit your khafile.js.

```js
project.addDefine('advanced-telemetry');
```

#### Profiling and further reading
Just start Scout, then start your swf and have fun!
Documentation on how to use scout is available on the net:
  * http://www.adobe.com/devnet/scout/articles/adobe-scout-getting-started.html

## Native target's (C++)
### hxScout
 * Get it here: http://hxscout.com, it's free and doesn't even need registration!

#### Setup
Make sure port 7934 is open and unused (f.ex. you can't run both Scout and hxScout next to each other).

### Application setup
Install the https://github.com/jcward/hxtelemetry library

```haxelib install hxtelemetry```

Edit your khafile.js to include hxtelemetry.
```js
project.addLibrary('hxtelemetry');

// WARNING: project.addKoreDefine is not implemented yet, see the 'Further setup' paragraph for a workaround

// project.addKoreDefine('HXCPP_TELEMETRY');
// project.addKoreDefine('HXCPP_STACK_TRACE');
```
And edit your application's sourcecode to initialize hxtelemetry.
```haxe
class Main {
    static var hxt = new hxtelemetry.HxTelemetry();
    
    public static function main() {
        kha.System.init(..., system_initializedHandler);
    }
    
    static function system_initializedHandler() {
        kha.Scheduler.addFrameTask(hxt.advance_frame.bind(null), 0);
    }
}
```

#### Further setup
Because of https://github.com/KTXSoftware/khamake/issues/45 you have to adjust some prepocessor defines in your generated solution files afterwards
  * how to do this is platform/IDE dependent so won't be explained here for now
    * add 'HXCPP_TELEMETRY'
    * add 'HXCPP_STACK_TRACE'

#### Profiling and further reading
Start hxScout, then start your application and have fun!
Documentation on how to use hxScout is available on the net:
  * http://hxscout.com/guide.html
