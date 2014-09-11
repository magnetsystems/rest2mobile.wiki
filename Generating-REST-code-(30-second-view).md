To generate REST code with Magnet rest2mobile, you use one of these:

* rest2mobile plugin for Android Studio & IntelliJ IDEA
* rest2mobile plugin for Xcode
* rest2mobile CLI (r2m)

The UI for rest2mobile is an IDE plugin that takes various types of REST URL examples, tests the request, displays the response, and generates the code. The code handles all of the network and server tasks, and provides type safety for the received data. The download package also contains a command-line interface to the code generator.

For example, to generate the code for sending REST requests to Google Maps and getting back the distance between two addresses, all you need is an example URL, such as

`http://maps.googleapis.com/maps/api/distancematrix/json?origins=435+Tasso+Street+Palo+Alto+CA&destinations=Embarcadero+Street+San+Francisco+CA&sensor=false&mode=driving&language=en&units=imperial`

When you put this into the plugin, you can generate the native code that sends the request and puts the result into primitives and objects from which you can get individual pieces of data.

The [r2m-examples](r2m-examples) GitHub repository contains several REST URL examples that access widely-used web services. Try them out in the rest2mobile plugin to see the results. See [Calling Your Generated Code] to learn how to integrate the plugin results with a mobile app.

[r2m-examples]:https://github.com/magnetsystems/r2m-examples