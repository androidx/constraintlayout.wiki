# How do use Link the ConstraintLayout live inspector


This is a simple inspector utility that can connect to a running
application and inspect the current state. It is still in active development.
Please provide [feedback](https://github.com/androidx/constraintlayout/issues)

At the moment, this is only enabled for MotionLayout in Compose.
 
# How to

- This only works for JSON
- The JSON description should contain :
```JSON5
Debug: { name: 'somename' }
```
[(see example 19)](https://github.com/androidx/constraintlayout/blob/7f63d11b9aae3ab6e366505a34e5e582e89f3baf/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test.kt#L1416)
- Copy the [DebugServer.kt](https://github.com/androidx/constraintlayout/blob/main/constraintlayout/tools/src/main/java/androidx/constraintlayout/tools/LinkServer.kt) file in your app (Library coming soon)
- Make sure to setup an ADB tunnel: **`adb forward tcp:9999 tcp:9999`**
- Run your app and your phone or emulator and the live inspector app on your desktop

 