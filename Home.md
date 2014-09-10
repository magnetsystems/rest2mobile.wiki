# Magnet rest2mobile

<img src="http://developer.magnet.com/tmp/img/logo_r2m_main.png"
 alt="rest2mobile logo" title="rest2mobile" align="right" />

Welcome to the Magnet rest2mobile wiki.

*What is rest2mobile?*
Magnet rest2mobile generates native code for mobile apps from REST-JSON APIs. It turns actual REST requests and responses into source code (Objective-C, Android, and JavaScript) that you can call from your mobile app. The source code automatically handles:

* server connections
* marshaling and unmarshaling JSON data
* JSON data conversion to the correct data types

In your mobile app code, you call the generated methods with type-safe entities and will receive a response object.

## rest2mobile Plugins

rest2mobile provides plugins for Android Studio/IntelliJ IDEA and Xcode. To download the plugins:

* [rest2mobile plugin for Android Studio/IntelliJ IDEA][r2m-plugin-android]
* [rest2mobile plugin for Xcode][r2m-plugin-ios]

To learn more about R2M, see the following topics:
* [[Generating REST code by example (a 30-second view)|RESTByExampleCode]]
* [[Installing r2m | InstallingR2M]]
  * [[Prerequisites | InstallingR2M#Prerequisites]]
  * [[Obtaining the R2M plugin | InstallingR2M#Obtaining the r2m Plugin ]]
  * [[Verifying the Installation | InstallingR2M#Verifying the Installation ]]
* [[Developing an App with r2m|DevelopingWithR2M]]
  * Running the Plugin
  * Updating the Build File
  * Sending a REST Request
  * Accessing the JSON data
* Feedback

[website]: http://developer.magnet.com
[techdoc]: https://github.com/magnetsystems/r2m/wiki
[r2m-plugin-android]:https://github.com/magnetsystems/r2m-plugin-android/
[r2m-plugin-ios]:https://github.com/magnetsystems/r2m-plugin-ios/
[r2m-cli]:https://github.com/magnetsystems/r2m-cli/
[license]: http://www.apache.org/licenses/LICENSE-2.0