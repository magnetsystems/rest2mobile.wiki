## Create a REST by Example File

### Overview
To generate rest2mobile code using the <code>r2m</code> tool, you need to provide a "REST by Example" file that contains a specification of actual REST request URLs and their expected JSON response. The rest2mobile <code>r2m</code> tool generates code based on this specification.

The file has a simple syntax. Section headers prefaced by a <code>+</code> (plus) character delimit the required specifications. Everything else is text, usually based on actual URLs or JSON. To see sample files, you can browse the [r2m-examples](https://github.com/magnetsystems/r2m-examples/tree/master/samples) repository. The following section describes the file syntax in more detail.

## File Syntax

### Name section
**Syntax:** <code>+Name *methodName*</code>
**Description:**<br>
(Required). Specifies a name to assign to the method that <code>r2m</code> generates for the REST request. <code>r2m</code> generates a class definition for each specification file. You should specify a separate method name for each REST URL you have in the file. The name must conform to the requirements of the target platform. For example, if you're generating code to use with Android, the method name must be a valid Java name.

### Request section
**Syntax:**<br>
<pre>+Request
[GET|POST|PUT|DELETE|HEAD] *protocol*://*domain*/*path*?*queryParameters</pre>
**Description:**<br>
(Required). Specifies the REST request URI. The following table describes the URI syntax:<br>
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
      with the same name as the name in braces.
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

### Headers Section
**Syntax:**<br>
<pre>+Headers
*key*:*value*
*key*:*value*
...</pre>
**Description:**<br>
(Optional). HTTP headers, in the form of a key and a value. During code generation, the value is discarded. The key is added as an input argument to the method.

### Body Section
**Syntax:**<br>
<pre>+Body
*bodyText*</pre>
**Description:**<br>
(Optional). Specifies a request or response body. If this section is found after a Response section, the code generator assumes that it contains the expected JSON for the REST request.<br>
If this section is found between a Request section and Response section, the code generator assumes that it contains information that should be passed as part of a PUT or POST request. If the contents is JSON, the code generator creates a Java bean for the input argument to the generated method. If the contents is a set of form parameters, each parameter becomes an input argument to the generated method. Anything else, such as text or XML is exposed as a String argument.

`+Response`

(Required). Use *+Response* to indicate that what follows describes the example response. Optionally, you can append the status code to the *+Response* line.

`+Body`
`<json or text body>`

(Optional). Use *+Body* to indicate response body . For JSON, the method response is a bean. The method returns a String for anything else.