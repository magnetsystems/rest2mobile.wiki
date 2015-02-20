## REST-by-Example file

### Overview

To generate Mobile APIs using the <code>r2m</code> tool, you need to provide a "REST-by-example" file that describes your REST API.
Here's one example from the [r2m-examples](https://github.com/magnetsystems/r2m-examples/samples) repo.
```
+Name getTimeZone

+Request
https://maps.googleapis.com/maps/api/timezone/json?location=39.6034810,-119.6822510&timestamp=1331161200&sensor=true

+Response
+Body
{
   "dstOffset" : 0,
   "rawOffset" : -28800,
   "status" : "OK",
   "timeZoneId" : "America/Los_Angeles",
   "timeZoneName" : "Pacific Standard Time"
}
```

The format was made simple and expressive to allow anybody to quickly write and read REST example files. You can edit them yourself, or use the API wizard from the IDE plugins for [Android Studio](https://github.com/magnetsystems/r2m-plugin-android) and [XCode](https://github.com/magnetsystems/r2m-plugin-ios)

1. Name your method with <code>+Name</code> 
2. Copy-paste the input and output of the REST request from a curl command, your browser, or some REST documentation. 
3. Use tokens to indicate where the request <code>+Request</code> and response <code>+Response</code> are.

... and you are good to go. 

The <code>r2m</code> tool takes care of generating the method and object model from the payloads, headers, path and query parameters as native mobile API (for Android, iOS, or Javascript). 

For instance, here's how the generated asynchronous method on Android looks like: 
(run **r2m gen -d GoogleTimeZone -f android** to see the full code)

```java
  Call<TimeZoneResult> getTimeZone(
     String location,
     String timestamp,
     String sensor,
     StateChangedListener listener
  );  
```

The example above is very simple, but the REST-by-Example syntax also supports complex APIs allowing you to define path params, headers, POST/PUT/DELETE requests, and other payload types.

The following sections describe this in details.

### Method name (<code>+Name</code>)
The first thing you need to do is to give a name to your method. This will be the name of the method for the REST API in the generated class. Note the name of the class is specified with the command-line argument <code>-c <className></code> when invoking <code>r2m</code>.
Example:
```
+Name getDistance
+Request
http://maps.googleapis.com/maps/api/distancematrix/json?...
...
```

### Request (<code>+Request</code>)
This indicates the start of a request section containing the HTTP method, request URL, optional Headers (in  <code>+Headers</code> sub-section), and body (in <code>+Body</code> sub-section).

### Response (<code>+Response</code>)
This indicates the start of a response section containing the payload (in <code>+Body</code> sub-section)

### Body (<code>+Body</code>)
This indicates the start of a request body (when located after <code>+Request</code>), or response body (when located after <code>+Response</code>). 

### Headers (<code>+Headers</code>)
You specify the request Headers section with the <code>+Headers</code> token as a sub-section of the <code>+Request</code> section. All headers will end up as parameters in the generated method.

Example: [SFUserQuery](https://github.com/magnetsystems/r2m-examples/blob/master/samples/SFUserQuery.txt)
```
+Name SFUserQuery
+Request
  GET https://na15.salesforce.com/services/data/v31.0/query/?q=SELECT+name+from+User
+Headers
  Authorization:Bearer someAccessToken
+Response 
 ...
```
Here's the resulting iOS method:
```objectivec
-(MMCall *)sFUserQuery:(NSString *)q
         Authorization:(NSString *)authorization
               success:(void (^)(SFUserQueryResult *response))success
               failure:(void (^)(NSError *error))failure;
```
(run **r2m gen -d SFQuery -fw ios** to see it yourself)

#### No need for Content-Type
Do not specify a <code>Content-Type</code> header, otherwise it will end up as a parameter of the generated method. Instead, the REST-by-Example parser automatically discovers the content type by analyzing the payload. Currently, it only supports 3 types:
- application/json
- application/x-www-form-urlencoded
- text/plain

### Path params
Path params are indicated with <code>{}</code> in the URL and also end up as parameters in the generated method.

Example [GSUserTopics](https://github.com/magnetsystems/r2m-examples/blob/master/samples/GSUserTopics):
```
+Name UserFollowTopics
+Request
https://api.getsatisfaction.com/people/{userId}/followed/topics.json
...
```
Resulting method on Android: 
```java
  Call<UserFollowTopicsResult> userFollowTopics(
     String userId,
     StateChangedListener listener
  );
```
(run **r2m gen -d GSUserTopics -f android** to see full code)

### Query params
All query params end up in the generated method as parameters.

Example [GoogleDistance](https://github.com/magnetsystems/r2m-examples/blob/master/samples/google-distance.txt):
```
+Name googleDistance
+Request
http://maps.googleapis.com/maps/api/distancematrix/json?origins=435+Tasso+Street+Palo+Alto+CA&destinations=Embarcadero+Street+San+Francisco+CA&sensor=false&mode=driving&language=en&units=imperial
...
```
Generated iOS method: 
```objectivec
-(MMCall *)googleDistance:(NSString *)origins
             destinations:(NSString *)destinations
                   sensor:(NSString *)sensor
                     mode:(NSString *)mode
                 language:(NSString *)language
                    units:(NSString *)units
                  success:(void (^)(GoogleDistanceResult *response))success
                  failure:(void (^)(NSError *error))failure;
```
(run **r2m gen -d GoogleDistance -f ios** for full code)

### Generating multiple methods
Instead of passing a file path or a URL to the <code>r2m</code> tool, you can specify a directory containing multiple REST examples specifications. This way, <code>r2m</code> can generate multiple methods in the same class file.
 
### Generation errors
The REST-by-Example parser will generate errors if it cannot infer objects types  from the JSON example. Those errors will happen when it encounters:
- a <code>null</code> value
- an empty list <code>[]</code>
- an empty associative array <code>{}</code>

Example of an unsupported payload:
```json
{
  "aKey": null,
  "aList": [],
  "anObject" : {}
}
```

You can work around these errors 2 ways.
- Remove the unsupported entry. In this case, the entry will be ignored during marshalling.
- Specify the expected value. For instance, if <code>aKey</code> is supposed to be a String, then replace <code>null</code> with <code>"somestring"</code>. Similarly, you can replace <code>[]</code> with <code>[1, 2]</code> or <code>{}</code> with <code>{ "k1": "string", "k2": 1, "k3":true }</code>, provided that the values have the same schema as what would be expected for <code>aList</code> and <code>anObject</code>

_Note: in rest2mobile,1.1.0, the command-line tool introduced an option <code>--policy IGNORE</code> to ignore those invalid values, and still generate native code. Similarly, the plugins will just warn you that there are <code>null</code>, <code>[]</code>, or </code>{}</code> in the payload. However they will still generate valid native code: the properties with invalid values will simply be excluded from the generated object model._

If you want to preserve <code>aKey</code> and <code>anObject</code> but do not care about <code>aList</code>, here is how you could describe the payload:
```json
{
  "aKey": "string",
  "anObject" : { "k1": "string", "k2": 1, "k3": true }
}
```

The class generated for this payload would be:
```java
public class AMethodResult {
  
  private String aKey;
  
  private AnObject anObject;

  public String getAKey() {
    return aKey;
  }
  public AnObject getAnObject() {
    return anObject;
  }
```
and:
```java
public class AnObject {
  
  private String k1;
  
  private Integer k2;
  
  private Boolean k3;

  public String getK1() {
    return k1;
  }
  public Integer getK2() {
    return k2;
  }
  public Boolean getK3() {
    return k3;
  }
```
### Comments (<code>#</code>)
Comment lines can be added anywhere in the example file, and must start with <code>#</code>. These lines are not processed by the parser:
```
# REST example for the Google Time zone API
+Name getTimeZone
# GET request
+Request
https://maps.googleapis.com/maps/api/timezone/json?location=...
```

## Full Syntax Reference

### Name section
**Syntax:** <code>+Name *methodName*</code><br>
**Description:**<br>
**Required**. Specifies a name to assign to the method that <code>r2m</code> generates for the REST request. <code>r2m</code> generates a class definition for each specification file. You should specify a separate method name for each REST URL you have in the file. The name must conform to the requirements of the target platform. For example, if you're generating code to use with Android, the method name must be a valid Java name.<br>
**Example:**<br>
<pre>
+Name getDistance</pre>

### Request section
**Syntax:**<br>
<pre>+Request
[GET|POST|PUT|DELETE|HEAD] *protocol*://*domain*/*path*?*queryParameters</pre>
**Description:**<br>
**Required**. Specifies the REST request URI. The following table describes the URI syntax:<br>
<table>
<thead>
  <tr>
    <th>
      Element
    </th>
    <th>
      Meaning
    </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>
      <code>[GET|POST|PUT|DELETE|HEAD]</code>
    </td>
    <td>
      The HTTP request type. The default is <code>GET</code>.
    </td>
  </tr>
  <tr>
    <td>
      <code>*protocol*</code>
    </td>
    <td>
      <code>HTTP</code> or <code>HTTPS</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>*domain*</code>
    </td>
    <td>
      The web domain.
    </td>
  </tr>
  <tr>
    <td>
      <code>*path*</code>
    </td>
    <td>
      The path for this specific REST request. To use a placeholder for a path component, surround the component
      name with braces <code>{ }</code>. The resulting method for the REST request will have an input argument
      with the same name as the name in braces. Some examples contains default value for the path params, this allows them to be loaded and tested directly from the plugins: a default path params value for an example can be specified by following the path param name with ':default_value'. ( for example <code>{yyyy:2014}</code>).
    </td>
  </tr>
  <tr>
    <td>
      <code>*queryParameters*</code>
    </td>
    <td>
      Query parameters and sample values. Each query parameter is converted into an input argument for the
      generated method.
    </td>
  </tr>
</tbody>
</table>
**Example:**<br>
<pre>
http://maps.googleapis.com/maps/api/distancematrix/json?origins=Palo+Alto+CA&destinations=San+Francisco+CA</pre>
### Headers Section
**Syntax:**<br>
<pre>+Headers
*key*:*value*
*key*:*value*
...</pre>
**Description:**<br>
Optional. HTTP headers, in the form of a key and a value. During code generation, the value is discarded. The key is added as an input argument to the method.<br>
**Example:**<br>
<pre>+Headers
X-Mashape-Authorization: ABCDEFSFNsyxxpwOkUiQtkLjsEBKv</pre>
### Body Section
**Syntax:**<br>
<pre>+Body
*bodyText*</pre>
**Description:**<br>
Optional. Specifies a request or response body. If this section is found after a Response section, the code generator assumes that it contains the expected JSON for the REST request.<br>
If this section is found between a Request section and Response section, the code generator assumes that it contains information that should be passed as part of a PUT or POST request. If the contents is JSON, the type of the input argument for the generated method is a Java bean. If the contents is a set of form parameters, the generated method has one input argument for each form parameter. For anything else, such as plain text or XML, the type of the input argument is String.<br>
**Example:**<br>
<pre>
+Body
{
   "dstOffset" : 0,
   "rawOffset" : -28800,
   "status" : "OK",
   "timeZoneId" : "America/Los_Angeles",
   "timeZoneName" : "Pacific Standard Time"
}</pre>

### Response Section
**Syntax:**<br>
<code>+Response [*responseCode*][*responseMIMEType*]</code><br>
**Description:**<br>
**Required**. Indicates that the next Body section contains the expected JSON response for the REST request specified in the previous Request section. *responseCode* is an optional parameter to <code>+Response</code> that specifies the expected HTTP response code. *responseMIMEType* is an optional parameter that specifies the MIME type of the expected response.<br>
**Example:**<br>
<pre>
+Response 200 Content-Type application/json</pre>