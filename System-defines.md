System defines help us write platform specific code while still using one code-base for all targets.

To get a target language, regular #if js/cpp/cs/... will work

To get a target platform, use #if kha_windows/kha_html5/kha_ios/...
* `#if kha_windows`
* `#if kha_linux`
* `#if kha_html5`
* `#if kha_debug_html5`
* `#if kha_ios`
* `#if kha_android`

If using more than one at a time, you can use the `||` operator like so:
* `#if (kha_android || kha_ios)`
* `#if (kha_html5 || kha_debug_html5)`

You can also string them together using `#elseif` like so:
```
#if (kha_android || kha_ios)
///do some code for iOS/Android
#elseif kha_html5
///do some code for html5
#end
```

To see if graphics4 or audio2 apis are supported, use #if kha_g4/kha_a2