System defines help us write platform specific code while still using one code-base for all targets.

To get a target language, regular #if js/cpp/cs/... will work

To get a target platform, use #if kha_windows/kha_html5/kha_ios/...

To see if graphics4 or audio2 apis are supported, use #if kha_g4/kha_a2