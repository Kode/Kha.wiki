System defines help us write platform specific code while still using one code-base for all targets.

To get a target language, regular #if js/cpp/cs/... will work

To get a target platform, use #if sys_windows/sys_html5/sys_ios/...

To see if graphics4 or audio2 apis are supported, use #if sys_g4/sys_a2