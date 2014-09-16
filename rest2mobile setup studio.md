## Set Up Android Studio

To set up Android Studio for rest2mobile, download and install the Android studio plugin from Github, and update your app's build file to use the rest2mobile SDK library. These tasks are independent of each other, so you can do them in any order.

The plugin allows you to generate rest2mobile code without exiting or transferring from your Android IDE. In the plugin user interface, you enter a sample REST request and the JSON you expect to receive. The plugin responds by generating the code you need to send REST requests and retrieve JSON data. The Android Studio Plugin also supports IntelliJ IDEA.

The updates to the build file add rest2mobile repositories and dependencies. 

## Install the Plugin 

**To install the Android Studio plugin:**

1. Download the plugin <code>.zip</code> file from<br>
   <code>https://github.com/magnetsystems/r2m-plugin-android/releases</code>.
2. Run Android Studio.
3. From the menu bar, select **Android Studio > Preferences**.
4. Under **IDE Settings**, click **Plugins** and then click **Install plugin from disk**.
5. Navigate to the folder where you downloaded the plugin and double-click the <code>.zip</code> file. **Magnet
 rest2mobile** appears in the list of plugins. Click **OK**.
6. Restart Android Studio.

To confirm that the plugin is installed, look for a new **Magnet** item in the menu bar. When you click on this, the **REST Controller** menu item appears.

## Update the Build File


**Next:** [[Generate Code in Android Studio| rest2mobile-generate-code-studio ]]

[website]: http://developer.magnet.com
[techdoc]: https://github.com/magnetsystems/rest2mobile/wiki
[r2m-plugin-android]:https://github.com/magnetsystems/r2m-plugin-android/
[r2m-plugin-ios]:https://github.com/magnetsystems/r2m-plugin-ios/
[r2m-cli]:https://github.com/magnetsystems/r2m-cli/
[license]: http://www.apache.org/licenses/LICENSE-2.0