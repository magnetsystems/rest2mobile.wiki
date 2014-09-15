## License 
The Magnet Mobile Server SDK for Android is licensed under the terms of the [Magnet Software License Agreement](http://www.magnet.com/resources/tos.html). See [LICENSE](https://github.com/magnetsystems/magnet-sdk-android/blob/master/LICENSE) file for full details.

## Build Tools Supported

* Android Studio version 0.8.6 and later
* Eclipse
* Apache Ant

## Prerequisites:

* Java JDK 1.6 or later
* Android SDK version 4.1.2 (API Level 16) or later

## Building an Android App with the SDK, Using Eclipse
To use the rest2mobile Android SDK in Eclipse, you need to expose the SDK as a library project:

1. Select **File > Import** from the menu bar, then select **Android > Existing Android Code Into Workspace**.
2. Click **Next**, then click **Browse** to search for rest2mobile Android SDK folder.
3. Navigate to the folder where you downloaded the rest2mobile Android SDK, usually<br>
   <code>r2m-sdk-android/</code>. Select the <code>magnetlib-1.1.0</code> folder and click **Finish**.<br>
   This adds a new project called **magnetlib-1.0.0**.
4. In the **Package Explorer** view, right-click the **magnetlib-1.0.0** project folder, choose<br>
   **Properties**, select **Android** from the left pane, then in the right pane under **Library**, ensure that
   **Is Library** is checked. Click **OK** to finish.
5. In the **Package Explorer** view, right-click your project, choose **Properties**, select **Android** from
   the left pane, then in the right pane under **Library**, click **Add**.
6. Select *magnetlib-1.0.0*, click **OK** to accept the added library, then click **OK** again to close<br>
   the **Properties** dialog.

## Building an Android App with the SDK, using Ant
To build an Android app that uses the rest2mobile SDK using Ant, you need to update your Android project to use the SDK, using the **android** command-line tool that comes with the Android SDK. Put the <code>magnetlib-1.0.0</code> directory that comes with the download at the same level as your Android project directory. For example, suppose your Android project has the following organization:
<pre>
workspace/
    android_project/
</pre>
Put the rest2mobile SDK library in <code>workspace/magnetlib-1.0.0</code>: 
<pre>
workspace/
    android_project/
    magnetlib-1.0.0/
</pre>
**To set up your Android project to use the rest2mobile SDK library:**

1. Open a command prompt, then navigate to the directory that contains your Android project.
2. Enter the following command:<br>
<code>$ android update project --path . --library ../magnetlib-1.0.0</code><br>
For *target-id*, substitute the API level you're using for your Android project.

The command updates your Android manifest and Ant build files to use the rest2mobile SDK.

Once you've set up your Android project to use the SDK, build your app:
<pre>
$ ant clean debug
</pre>    
## Reference documentation
[Javadoc]
(https://magnetsystems.github.io/r2m-sdk-android/reference/com/magnet/android/mms/MagnetMobileClient.html)