## Error handling

API invocations sometimes fail. In rest2mobile, there are 2 kinds of errors:

- HTTP response errors, say with a 404 or 500 HTTP error code
- Marshalling errors, in case the response payload format is incompatible with the one expected by the generated API.

The sections below describe how errors are handled in the Android, iOS and Javascript rest2mobile SDKs.

### Android SDK

#### Error handling per http code
**2xx**
If the result is non-null, then the developers can obtain the result by calling get () on the result object. However, if the result is null, Magnet SDK will throw `java.util.concurrent.ExecutionException`.

**401 - 500**
Throws `HTTPCallException`. You may then call `getMessage()` to learn the detail of the exception.
	
#### Blocking invocation

You can extract the error details from the <code>ExecutionException</code> being thrown during <code>Call.get()</code> invocations. 

Example:

```java
    // Make async call to REST service
    Call<GeoCodeResult> g =  restController.getGeoCode(E_ADDRESS, "true", null);
     try {
         // this blocks until the call completes 
         GeoCodeResult resultGeoCode = g.get();
     } catch (Exception e) {
         e.getMessage();
         if (e instanceof HttpCallException)
             (HttpCallException)e).getResponseCode();
     } 
```

#### Non-blocking invocations

Using <code>StateChangedListener</code>, the error is passed into the <code>Call.onError()</code> method.

Example:

```java
    Call<GeoCodeResult> g2 =  restController.getGeoCode(E_ADDRESS, "true", new StateChangedListener() {
      @Override
      public void onExecuting(Call<?> call, ProgressData data) {
      }

      @Override
      public void onSuccess(Call<?> call) throws Throwable {
      }

      @Override
      public void onError(Call<?> call, Throwable cause) {
          cause.getMessage(); 
          if (e instanceof HttpCallException)
              (HttpCallException)cause).getResponseCode();
      }
    });
```

Check the [Android rest2mobile SDK Javadoc](https://magnetsystems.github.io/r2m-sdk-android/reference/com/magnet/android/mms/MagnetMobileClient.html) for full details about the SDK.
### iOS SDK

Check the [iOS rest2mobile SDK AppleDoc](http://cocoadocs.org/docsets/Rest2Mobile/), for full details about the SDK.

The error description can be found in the <code>NSError</code> object. 

Example:
```objectivec
NSHTTPURLResponse *errorResponse = error.userInfo[MMControllerErrorDomainFailingResponseErrorKey];
NSData *errorResponseData = error.userInfo[MMControllerErrorDomainFailingResponseDataErrorKey];
NSLog(@"status code = %ld", (long)errorResponse.statusCode);
NSLog(@"error payload = %@", errorResponseData);
```

### JS SDK

Check the [JS rest2mobile SDK documentation](https://magnetsystems.github.io/r2m-sdk-js/), for full details about the SDK.

In Javascript, the error callback contains information about the error.

Example:

```javascript
var controller = new MagnetJS.Controllers.HelloWorldController();
controller.postHello({
    success : function(){},
    
    // responsePayload will return as string if it cannot parse to JSON
    // details</code> object is different between node.js and web
    error : function(responsePayload, details){} 
});
```

#### <code>details</code> object in node.js

```javascript
{
  body : '' // request data 
  info : {
    metadata : {}, // request metadata
    url : '', // request url
    request : {}, // nodejs request object
    response : {} // nodejs response object
  },
  status : 200 // status code
}
```

#### <code>details</code> object on PhoneGap/web:

```javascript
{
  body : '' // request data 
  info : {
    url : '', // request url
    xhr : {} // XMLHTTPRequest object
  },
  status : 200 // status code
}
```