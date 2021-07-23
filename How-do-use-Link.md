# How do use Link the ConstraintLayout live inspector


This is a simple inspector utility that can connect to a running
application and inspect the current state. It is still in active development.
Please provide [feedback](https://github.com/androidx/constraintlayout/issues)

At the moment, this is only enabled for MotionLayout in Compose.
 
# How to

1. Write a Compose app using ConstraintLayout or MotionLayout. Defining its Constraint in JSON.
2. Add the the Header: element to the JSON file:

```JSON5
Header: { exportAs: 'somename' }
```
[(see example 19)](https://github.com/androidx/constraintlayout/blob/7f63d11b9aae3ab6e366505a34e5e582e89f3baf/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test.kt#L1416)

3. Copy the [DebugServer.kt](https://github.com/androidx/constraintlayout/blob/main/constraintlayout/tools/src/main/java/androidx/constraintlayout/tools/LinkServer.kt) file in your app (Library coming soon)
4. Install application onto your phone or emulator (This would be done using adb)
5. Tunnel a port 9999 to your device using the command **`adb forward tcp:9999 tcp:9999`** (adb is part of Android sdk Android/Sdk/platform-tools)
6. Run your app and your phone or emulator and the live inspector app on your desktop
7. Download Compile and run the [Link Desktop App](https://github.com/androidx/constraintlayout/tree/main/desktop/ConstraintLayoutInspector). Note. uses Kotlin and Java
 