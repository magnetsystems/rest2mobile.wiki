To generate REST code with Magnet rest2mobile, you use one of these:

* [rest2mobile plugin for Android Studio/IntelliJ IDEA][r2m-plugin-android]
* [rest2mobile plugin for Xcode][r2m-plugin-ios]
* [rest2mobile CLI (r2m)][r2m-cli]

rest2mobile takes various types of REST URL examples, tests the request, displays the response, and generates the code. The code handles all of the network and server tasks, and provides type safety for the received data. The download package also contains a command-line interface to the code generator.

For example, to generate the code for sending REST requests to Google Maps and getting back the distance between two addresses, all you need is an example URL, such as

`http://maps.googleapis.com/maps/api/distancematrix/json?origins=435+Tasso+Street+Palo+Alto+CA&destinations=Embarcadero+Street+San+Francisco+CA&sensor=false&mode=driving&language=en&units=imperial`

When you put this into the plugin, you can generate the native code that sends the request and puts the result into primitives and objects from which you can get individual pieces of data.

The [r2m-examples](https://github.com/magnetsystems/r2m-examples) GitHub repository contains several REST URL examples that access widely-used REST services. Try them out in the rest2mobile plugin to see the results:

* [rest2mobile plugin for Android Studio/IntelliJ IDEA][r2m-plugin-android]
* [rest2mobile plugin for Xcode][r2m-plugin-ios]

To use the examples with JavaScript, use the [rest2mobile CLI (r2m)][r2m-cli].

[website]: http://developer.magnet.com
[techdoc]: https://github.com/magnetsystems/rest2mobile/wiki
[r2m-plugin-android]:https://github.com/magnetsystems/r2m-plugin-android/
[r2m-plugin-ios]:https://github.com/magnetsystems/r2m-plugin-ios/
[r2m-cli]:https://github.com/magnetsystems/r2m-cli/
[license]: http://www.apache.org/licenses/LICENSE-2.0