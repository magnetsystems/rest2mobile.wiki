### Set Up Ant

To use the rest2mobile SDK with Android using Ant, update your Android project to use the SDK as a library project:

1. After cloning or downloading the Android SDK, unzip magnet-library/api/build/distributions/r2m-sdk-android-1.1.0.zip, and you will see magnet-library/api/build/distributions/magnetlib/magnetlib-1.1.0.
2. Put the <code>magnetlib-1.1.0</code> directory at the same level as your Android project 
   directory. For example, if your Android project has the following organization:
<pre>
workspace/
&nbsp;android_project/
</pre>
Put the rest2mobile SDK library in <code>workspace/magnetlib-1.1.0</code>: 
<pre>
workspace/
&nbsp;android_project/
&nbsp;magnetlib-1.1.0/
</pre>

2. Open a command prompt, then navigate to the directory that contains your Android project (android_project/).
3. Enter the following command:
<pre>
android_project$ android update project --path . --library ../magnetlib-1.1.0</pre>
Note: "--target" option is required for the "android" command for new projects. For more details, refer to Android Developer Guide, [Managing Project from Command Line] (http://developer.android.com/tools/projects/projects-cmdline.html).

This command updates your Android manifest and Ant build files to use the rest2mobile SDK.

Once you've run this command, re-build your app:
<pre>
$ ant clean debug</pre>
