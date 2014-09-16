## Create a REST by Example File

### Overview
To generate rest2mobile code using the <code>r2m</code> tool, you need to provide a "REST by Example" file that contains a specification of actual REST request URLs and their expected JSON response. The rest2mobile <code>r2m</code> tool generates code based on this specification.

The file has a simple syntax. Section headers prefaced by a <code>+</code> (plus) character delimit the required specifications. Everything else is text, usually based on actual URLs or JSON. To see sample files, you can browse the [r2m-examples](https://github.com/magnetsystems/r2m-examples/tree/master/samples) repository. The following section describes the file syntax in more detail.

## File Syntax

### Name section
**Syntax:** <code>+Name *methodName*</code>
``

(Required). The method name corresponds to the generated method. Otherwise r2m infers a name from the URL. It must be a valid method name for Android, Objective-C, or JavaScript.

``
+Request
[Verb GET(default)|POST|PUT|DELETE|HEAD>] [HTTP(s)://]<host>[:port]<path, use {<name> as placeholder for path parameter}>[?<query parameters>]
``

(Required). Copy the HTTP request after *+Request*. Use {} to indicate path parameters. query and path parameters appear as method arguments. Until the *+Response* token is reached, r2m assumes that the *+Headers* and *+Body* paragraphs apply to the HTTP request.

``
+Headers
<key>:<value>
``

(Optional). Put request headers after the *+Headers*. The header value is ignored and the Header key appears as a method argument.

`+Body`
`<json, form or text body>`

(Optional). Use *+Body* to indicate the an request example. For JSON, the method takes a bean as argument. For form-param, the method takes the form param(s) as argument(s). Anything else (text, XML, and so on) is exposed as a String argument.

`+Response`

(Required). Use *+Response* to indicate that what follows describes the example response. Optionally, you can append the status code to the *+Response* line.

`+Body`
`<json or text body>`

(Optional). Use *+Body* to indicate response body . For JSON, the method response is a bean. The method returns a String for anything else.