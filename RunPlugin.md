<h1>Generate r2m Code</h1>
The r2m plugin generates code from a REST example. The input is either a full, working REST URL, or the base URL, paths, query parameters, and HTTP headers for an actual REST URL. If you want, you can specify the expected JSON response, but you can also test the REST request in the plugin and then use the returned JSON as the expected response.

Even though you use an actual example for the request and the JSON, the generated code is parameterized. THe method signature for sending the REST request allows you to specify paths, query parameters, and HTTP headers at runtime. The code automatically unmarshals the JSON into Java objects for structured data and Java primitives for simple data.

<h2>Enter REST request parameters</h2>
To generate the code, start by running the plugin and entering the REST request.

To run the plug, from the main menu select <bold>Magnet > Rest Controller</bold>.

This screenshot shows an example of the plugin running in the Mac OS X version of Android Studio:
![r2m plugin example](https://github.com/magnetsystems/r2m/wiki/images/r2m_plugin_screen.png)

The following table explains each field and control:

<table>
<thead>
<tr>
    <td style="width: 10%; text-align:center;">Item</td>
    <td style="width: 20%;">Name</td>
    <td style="width: 35%;">Use</td>
    <td style="width: 35%">Notes</td>
</tr>
</thead>
<tbody>
<tr>
    <td>1</td>
    <td>Class</td>
    <td>Specifies a class prefix for the generated code.</td>
    <td>Can encapsulate several REST URLs.</td>
</tr>
<tr>
    <td>2</td>
    <td>Add Method control</td>
    <td>Allows you to add a new method to the API Service class</td>
    <td></td>
</tr>    
<tr>
    <td>3</td>
    <td>Method name</td>
    <td>The name for the newly-added method</td>
    <td>A good naming scheme is to include the type of request and other unique identification in the method name, such as getList or putItem.</td>
</tr>
<tr>
    <td>4</td>
    <td>Specify URL Components</td>
    <td>If selected, allows you to add each component of the URL separately. This feature allows you to use variables to programmatically specify paths that make up the URL.</td>
    <td>
        For example, you can specify <code>{maptype}</code> as a URL path component in the Argument name field (see number 6). The code generator adds <code>maptype</code> as an argument to the method.
    </td>
</tr>
<tr>
    <td>5</td>
    <td>URL or Base URL</td>
    <td>If you want to use a full URL, enter it in URL. If you select Specify URL Components, enter the domain component of your REST URL in Base URL</td>
    <td>If you select Specify URL components, the plugin displays the resulting REST URL as you add paths, query parameters, and headers.</td>
</tr>
<tr>
    <td>6</td>
    <td>Path component</td>
    <td>One path component of the final REST URL.</td>
    <td>
        Refers any single path specified between the BaseURL (see number 5) and the query delimiter "?". Path components must be specified in order from higher level to lower level. For example, to specify the path <code>maps/api/distancematrix</code>, you must specify <code>maps</code> as the first segment in the list, and <code>distancematrix</code> as the last segment in the list. Select <bold>Variable?</bold> to generate the request method with an argument for the path component. If you select this option, the plugin uses the actual path to test the REST request. The code is generated with the value of the <bold>Variable</bold> field. In the example for item 4, the argument name is <code>{maptype}</code>. The resulting method has <code>maptype</code> as one of its arguments.
    </td>
</tr>
<tr>
    <td>7</td>
    <td>Query</td>
    <td>
        The key and value for a query parameter encoded on the URL.
    </td>
    <td>
        The plugin doesn't provide an option to specify a query value as an argument, since the code generator automatically provides each key name as an argument to the generated request method. The value is used to test the REST request.
    </td>
</tr>
<tr>
    <td>8</td>
    <td>Method type</td>
    <td>The HTTP request type for this URL.</td>
    <td>The plugin only supports the standard HTTP types: <code>GET</code>, <code>POST</code>, <code>PUT</code>, <code>DELETE</code></td>
</tr>
<tr>
    <td>9</td>
    <td>Header</td>
    <td>An HTTP header key and value to use in the request</td>
    <td>
        HTTP headers usually contain authentication and authorization information, such as API keys.
    </td>
</tr>
<tr>
    <td>10</td>
    <td>JSON</td>
    <td>
        When you click <bold>Test API</bold>, the plugin fills this field with the unmarshaled JSON response. If you want to specify other JSON key-value pairs that your REST example doesn't generate, you can edit this JSON.
    </td>
    <td>
        The plugin uses the data in this field to generate code for the JSON response.
    </td>
</tr>
<tr>
    <td>11</td>
    <td>Test API</td>
    <td>Click to send the URL you've configured to the REST server. The plugin displays the resulting JSON in the JSON field (item 10).</td>
    <td></td>
</tr>
<tr>
    <td>12</td>
    <td>Save Method</td>
    <td>Associates the REST and JSON example with the specified method.</td>
    <td>No code is generated until you click <bold>Generate Service</bold> (item 14).</td>
</tr>
<tr>
    <td>13</td>
    <td>Remove Method</td>
    <td>Removes the method that is currently showing</td>
    <td></td>
</tr>
<tr>
    <td>14</td>
    <td>Generate Service</td>
    <td>
        Click to generate code.
    </td>
    <td>
        The generated classes appear in the <code>app/</code> directory for your project, 
        in the subdirectory <code>src/main/java/*package_name*/controller/api/</code> and <code>src/main/java/*package_name*/model/beans/</code>.
    </td>
</tr>
</tbody>
</table>