# Generate r2m Code
The r2m plugin generates code from a REST example. The input is either a full, working REST URL, or the base URL, paths, query parameters, and HTTP headers for an actual REST URL. If you want, you can specify the expected JSON response, but you can also test the REST request in the plugin and then use the returned JSON as the expected response.

Even though you use an actual example for the request and the JSON, the generated code is parameterized. THe method signature for sending the REST request allows you to specify paths, query parameters, and HTTP headers at runtime. The code automatically unmarshals the JSON into Java objects for structured data and Java primitives for simple data.

## Enter REST request parameters
To generate the code, start by running the plugin and entering the REST request.

To run the plug, from the main menu select **Magnet > Rest Controller**.

This screenshot shows an example of the plugin running in the Mac OS X version of Android Studio:
![r2m plugin example](https://github.com/magnetsystems/r2m/images/r2m_plugin_screen.png)

The following table explains each field and control:

Item | Name | Use | Notes
--------------------------
1 | Class | Specifies a class prefix for the generated code. | Can encapsulate several REST URLs.
2 | Add Method control | Allows you to add a new method to the API Service class |
3 | Method name | The name for the newly-added method | A good naming scheme is to include the type of request and other unique identification
in the method name, such as getList or putItem.
4 | Specify URL Components | If selected, allows you to add each component of the URL separately. This feature allows you to use variables to programmatically
specify paths that make up the URL. | For example, you can specify <code>{maptype}</code> as a URL path component in the Argument name field (see number 9).
The code generator adds <code>maptype</code> as an argument to the method.
5 | URL or Base URL | If you want to use a full URL, enter it in URL. If you select Specify URL Components, enter the domain 
component of your REST URL in Base URL | If you select Specify URL components, the plugin displays the resulting REST URL as you add paths, query parameters, and headers. 
6 | Path component | One path component of the final REST URL. | Refers any single path specified between the BaseURL (see number 5) and the query delimiter "?". 
Path components must be specified in order from higher level to lower level. For example, to specify the path <code>maps/api/distancematrix</code>, 
you must specify <code>maps</code> as the first segment in the list, and <code>distancematrix</code> as the last segment in the list. Select **Variable?** to generate the request method with an argument for the path component. If you select this option, the plugin uses the actual path to test the REST request. The code is generated with the value of **Variable**. See the notes to item 4. In that example, the argument name is <code>{maptype}</code>. The resulting method has <code>maptype</code> as one of its arguments.
7 | Query | The key and value for a query parameter encoded on the URL. | The plugin doesn't provide an option to specify a query value as an argument, since the code generator automatically provides each key name as an argument to the generated request method. The value is used to test the REST request.
8 | Method type | The HTTP request type for this URL. | The plugin only supports the standard HTTP types: GET, POST, PUT, DELETE
9 | Header | An HTTP header key and value to use in the request | HTTP headers usually contain authentication and authorization information, such as API keys.
10 | JSON | When you click Test API, the plugin fills this field with the unmarshaled JSON response. If you want to specify other JSON key-value pairs that your REST example doesn't generate, you can edit this JSON. | The plugin uses the data in this field to generate code for the JSON response.
11 | Test API | Click to send the URL you've configured to the REST server. The plugin displays the resulting JSON in the JSON field (item 10).
12 | Save Method | Associates the REST and JSON example with the specified method. | No code is generated until you click **Generate Service**. 
13 | Remove Method | Removes the method that is currently showing |   
14 | Generate Service | Click to generate code. The generated classes appear in the <code>app/</code> directory for your project, 
in the subdirectory <code>src/main/java/*package_name*/controller/api/</code> and <code>src/main/java/*package_name*/model/beans/</code>.
