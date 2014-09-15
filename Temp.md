# License 
The Magnet Mobile Server SDK for Android is licensed under the terms of the [Magnet Software License Agreement](http://www.magnet.com/resources/tos.html). See [LICENSE](https://github.com/magnetsystems/magnet-sdk-android/blob/master/LICENSE) file for full details.

# Build Tools Supported

* Android Studio version 0.8.6 and later
* Eclipse
* Apache Ant

# Prerequisites:

* Java JDK 1.6 or later
* Android SDK version 4.1.2 (API Level 16) or later

# Building an Android App with the SDK, Using Eclipse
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

# Building an Android App with the SDK, using Ant
To build an Android app that uses the rest2mobile SDK using Ant from the command line, you need to configure the SDK as an Android library project and then update your Android project to use the SDK. You should ensure that the rest2mobile SDK library project is in a folder that's a direct child of the same folder that contains your Android project. For example, if your Android project is in the directory
<pre>
workspace/
    android_project/
</pre>
then you should set up the rest2mobile SDK library project to use the structure
<pre>
workspace/
    android_project/
    magnetlib-1.0.0/
</pre>

**To set up the rest2mobile
-
-    $ android update project --path . --library ../magnetlib-1.0.0 --target <target-id>
-
-For Windows:
-
-    $ android.bat update project --path . --library ..\magnetlib-1.0.0 --target <target-id>
-
-Note: "--target" option is required for "android" command for new projects. For more details, refer to Android Developer Guide, [Managing Project from Command Line] (http://developer.android.com/tools/projects/projects-cmdline.html).
-
-Build your app with ANT:
-
-    $ ant clean debug
-    
-### Document
-
-[Javadoc](https://magnetsystems.github.io/r2m-sdk-android/reference/com/magnet/android/mms/MagnetMobileClient.html)