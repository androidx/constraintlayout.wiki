<p align="center">
[[images/constraintlayout-link.png]]
</p>

# Link: a ConstraintLayout live inspector

This is a lightweight inspector utility that can connect to a running
application, inspect and edit the current state of your layout.

Note: It is a prototype, in active development --
Please provide [feedback](https://github.com/androidx/constraintlayout/issues)!

At the moment, this is only enabled for ConstraintLayout and MotionLayout in Compose.

# Try it out

The simplest way to try it out is to get the github repository, open the [ComposeConstraintLayout](https://github.com/androidx/constraintlayout/tree/main/projects/ComposeConstraintLayout) project in Android Studio, and install the app on your phone or emulator.
 
Alternatively, if you want to test it with your own app:

1. Write a Compose app using ConstraintLayout or MotionLayout. Define its Constraints in JSON (see the [ComposeConstraintLayout](https://github.com/androidx/constraintlayout/tree/main/projects/ComposeConstraintLayout) for examples)
2. Make sure to add the the `Header` element to the JSON:

```JSON5
Header: { exportAs: 'somename' }
```
[(see example 19)](https://github.com/androidx/constraintlayout/blob/7f63d11b9aae3ab6e366505a34e5e582e89f3baf/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test.kt#L1416)

3. Copy the [LinkServer.kt](https://github.com/androidx/constraintlayout/blob/main/constraintlayout/tools/src/main/kotlin/androidx/constraintlayout/tools/LinkServer.kt) file in your app (or alternatively, compile the [constraintlayout-tools library](https://github.com/androidx/constraintlayout/blob/main/constraintlayout/tools) and include it in your project). Make sure to add the Internet permission to your manifest:
`<uses-permission android:name="android.permission.INTERNET" />`

4. Install the application onto your phone or emulator (This would be done using adb or studio)

# Getting Link application
This is available in [source code](https://github.com/androidx/constraintlayout/tree/main/desktop/ConstraintLayoutInspector) 

You can get a runnable jar file [Link.jar](https://github.com/androidx/constraintlayout/raw/main/desktop/ConstraintLayoutInspector/Link.jar)

The jar can  be run with `java -jar Link.jar`

# Run the ConstraintLayoutLink application 

1. Have the android application running on your device or emulator
2. Tunnel a port 9999 to your device using the command **`adb forward tcp:9999 tcp:9999`** (adb is part of Android sdk Android/Sdk/platform-tools)
3. Download, compile and run the [Link Desktop App](https://github.com/androidx/constraintlayout/tree/main/desktop/ConstraintLayoutInspector) (open the project in IntelliJ) 
4. Navigate to an activity containing your composable, and click on `Connect` to display a list of available layouts (the bold names show the latest layouts seen by the app)
5. Enjoy!
 
