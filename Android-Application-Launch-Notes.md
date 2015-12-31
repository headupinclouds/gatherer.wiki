Sample using qmlvideofilter on Android:

Step 1:
```
./bin/build-android.sh
```

For qmlvideofilter we end up with an `QtApp-release-unsigned.apk`, which we can run like this...

Step 2:
```
./bin/launch_apk.sh _builds/android-ndk-r10e-api-19-armeabi-v7a-neon-Release/src/app/qmlvideofilter/bin/QtApp-release-unsigned.apk
```

You can also launch applications by specifying a `--target` option to the `polly` `build.py` utility.  This might look something like this:

```
build.py --toolchain android-ndk-r10e-api-19-armeabi-v7a-neon --verbose --fwd ANDROID=TRUE HUNTER_CONFIGURATION_TYPES=Release BUILD_QT=ON --config Release --jobs 8 --target qmlvideofilter-apk
```