You can set up the android-native target without Android Studio:

Install [Android SDK and NDK](https://developer.android.com/ndk/guides/)

Define environment variables [for Windows](https://stackoverflow.com/questions/39591551/how-to-set-ndk-environment-variable-in-windows) or for Unix:
```bash
export ANDROID_HOME=/YourPathToAndroid/sdk
export PATH=$ANDROID_HOME/platform-tools:$PATH
export PATH=$ANDROID_HOME/tools:$PATH
```
NDK should be inside `sdk/ndk-bundle` folder.

# Run and debug

Now you can use `adb` and other android tools. Connect your mobile device or emulator and run:
```bash
node Kha/make android-native --compile --debug --arch arm7
# or your custom app package
adb uninstall tech.kode.kore
# change __PROJECT_NAME__ to your khafile project name
adb install build/android-native-build/__PROJECT_NAME__/app/build/outputs/apk/debug/app-debug.apk
# if you want to see log in console:
adb logcat -s kore DEBUG
```
`arch` argument will build your app only for one architecture. Check possible arch options in `--help`.
With logcat output you can use [ndk-stack](https://developer.android.com/ndk/guides/ndk-stack) to get stack trace.

# Conditional Compilation

Be aware that [conditional compilation](https://haxe.org/manual/lf-condition-compilation.html) requires a special `kha_android` keyword.

```
#if android
    // This code will be discarded by android-native builds
#elseif kha_android
    // This code will be run by android-native builds
#end
```

# Signing app

In `--debug` mode, you do not need a signature for your device. But in order to build the release version, you need to sign apk.

Create a private signing keystore with single key:
```bash
keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

To have global keystore/password, open or create `USER_HOME/.gradle` folder and create `gradle.properties` file:
```bash
RELEASE_STORE_FILE=PathTo/my-release-key.keystore
RELEASE_KEY_ALIAS=my-key-alias
RELEASE_STORE_PASSWORD=<The password you choose earlier with the keytool>
RELEASE_KEY_PASSWORD=<The password you choose earlier with the keytool>
```

The path to the keystore file can only be relative. So you have to add a copy of the keystroke file to `build/android-native-build/__PROJECT_NAME__/app/` or add some number of `../` before path.

**Never publish a certificate or password to it!**

In addition, it is recommended to have one certificate for all your applications. Be careful, if you lose a keystore file or password to it, you will not be able to update your applications on Google Play without completely losing their data. Have a few backups of this file.
