## Generate Code in Android Studio
The rest2mobile plugin generates code from a REST example. The input is either a full, working REST URL, or the base URL, paths, query parameters, and HTTP headers for an actual REST URL. If you want, you can specify the expected JSON response, but you can also test the REST request in the plugin and then use the returned JSON as the expected response.

Even though you use an actual example for the request and the JSON, the generated code is parameterized. The method signature for sending the REST request allows you to specify paths, query parameters, and HTTP headers at runtime. The code automatically unmarshalls the JSON into Java objects for structured data and Java primitives for simple data.

##Enter REST request parameters
To generate the code, start by running the plugin and entering the REST request.

To run the plug, from the main menu select <bold>Magnet > Rest Controller</bold>.

This screenshot shows an example of the plugin running in the Mac OS X version of Android Studio:
![r2m plugin example](https://github.com/magnetsystems/rest2mobile/wiki/images/r2m_plugin_screen.png)

This table explains each field and control:

<table>
<thead>
<tr>
    <td style="width: 10%; text-align:center;">Item</td>
    <td style="width: 20%;">Name</td>
    <td style="width: 35%;">Use</td>
</tr>
</thead>
<tbody>
<tr>
    <td>1</td>
    <td>Class</td>
    <td>Controller class</td>
</tr>
<tr>
    <td>2</td>
    <td>Add Method control</td>
    <td>Add another method to the class</td>
</tr>    
<tr>
    <td>3</td>
    <td>Method name</td>
    <td>Invokes the REST request</td>
</tr>
<tr>
    <td>4</td>
    <td>Specify URL Components</td>
    <td>Add each URL component separately.</td>
</tr>
<tr>
    <td>5</td>
    <td>URL and Base URL</td>
    <td>URL takes a full URL; Base URL takes the URL's domain</td>
</tr>
<tr>
    <td>6</td>
    <td>Path component</td>
    <td>
        One path component of a REST URL. To add the component
        as an argument to the method, select <bold>Variable?</bold>
        and enter an argument name in <bold>Variable</bold>.
        Surround the argument name in braces {}.
    </td>
</tr>
<tr>
    <td>7</td>
    <td>Query</td>
    <td>
        The key and value for a query parameter encoded on the URL.
        Query parameters are automatically added as arguments to
        the method.
    </td>
</tr>
<tr>
    <td>8</td>
    <td>Method type</td>
    <td>The HTTP request type for this URL.</td>
</tr>
<tr>
    <td>9</td>
    <td>Header</td>
    <td>An HTTP header key and value to use in the request</td>
</tr>
<tr>
    <td>10</td>
    <td>JSON</td>
    <td>
        Clicking <bold>Test API</bold> fills this field with the JSON response.
    </td>
</tr>
<tr>
    <td>11</td>
    <td>Test API</td>
    <td>Click to test the REST URL and get JSON</td>
</tr>
<tr>
    <td>12</td>
    <td>Save Method</td>
    <td>Use the REST URL and JSON in the method.</td>
</tr>
<tr>
    <td>13</td>
    <td>Remove Method</td>
    <td>Remove the current method.</td>
</tr>
<tr>
    <td>14</td>
    <td>Generate Service</td>
    <td>
        Generate the code.
    </td>
</tr>
</tbody>
</table>

### Generate and view code

Once you enter the example REST parameters for the web service, click <bold>Test API</bold> to test the request and results. Once you have a successful request, you can generate code. If you want to change some aspect of the request later on, all you have to do is enter new REST parameters and JSON responses and re-generate the code.

After you click <bold>Generate Service</bold>, you should see the generated code in the <code>app/</code> directory of your project, in the following subdirectories: 
<dl>
    <dt>
        <code>src/main/java/<i>package_name</i>/controller/api/</code>
    </dt>
    <dd>
        Contains <bold>controller</bold> code. A controller sends REST requests to the web service. 
        <p><i>package_name</i> is the package name you specified in the plugin.</p>
        The controller has one interface and one class:
        <dl>
            <dt>
                Interface <code><i>classname</i>.java</code>
            </dt>
            <dd>
                An interface that specifies the call parameters and object type for the REST request. <i>classname</i> is the class name you specified in the plugin. The
                interface contains the method or methods you specified in the plugin.
            </dd>
            <dt>
                Class <code><i>classname</i>Factory.java</code>
            </dt>
            <dd>
                Generates an instance of <code><i>classname</i>.java</code>.
            </dd>
        </dl>
<!---
        To learn more about making REST requests with the generated code, see [[Send a REST request]]
--->
    </dd>
    <dt>
        <code>src/main/java/<i>package_name</i>/model/beans/</code>
    </dt>
    <dd>
        Contains Java bean classes for structured JSON data.
    </dd>
<!---
    To learn more about accessing JSON data with the Java beans, see [[Access JSON Data]]
--->
</dl>
Previous:[[Develop an app with rest2mobile]]
<!--table>
    <tr>
        <td style="width:50%;">Previous:[[Develop an app with rest2mobile]]</td>
        <!--td style="width:50%;">[[Update the build file (Android)]]:Next</td-->
    </tr>
</table-->