# Generating Code By Example
The UI for r2m is an IDE plugin that takes various types of REST URL examples, tests the request, displays the response, and generates the code. The code handles all of the network and server tasks, and provides type safety for the received data. The download package also contains a command-line interface to the code generator.

For example, to generate the code for sending REST requests to Google Maps and getting back the distance between two addresses, all you need is an example URL, such as

`http://maps.googleapis.com/maps/api/distancematrix/json?origins=435+Tasso+Street+Palo+Alto+CA&destinations=Embarcadero+Street+San+Francisco+CA&sensor=false&mode=driving&language=en&units=imperial`

If you put this into the plugin, you can generate the native code that sends the request and puts the result into primitives and objects from which you can get individual pieces of data.

The r2m GitHub repository contains several REST URL examples that access widely-used web services. Try them out in the rest2mobile plugin to see the results. See [Calling Your Generated Code] to learn how to integrate the plugin results with a mobile app.

[Calling Your Generated Code]