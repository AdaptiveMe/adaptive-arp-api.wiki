The main purpose of this page is to explain the operation of intercepting http calls that occur from the web application to the native platform.

The following chart details this process:
![screen shot 2015-03-12 at 12 57 01](https://cloud.githubusercontent.com/assets/8384895/6617242/0d7eccdc-c8b7-11e4-97ae-fb3738147674.png)

Every http call has to be intercepted by the HTTP Interceptor. For example in Darwin Systems this is done by the [NSURLProtocol](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSURLProtocol_Class/). When a call is intercepted there are 6 options to handle it.

1. **GET https://adaptiveapp/***: This option is for web resources (html, css, js...) requested by the application. This requests have to been delegate to the App Packer API (retrieveWebResource). Response could be correct (200) or not found (404)
2. **POST https://adaptiveapp/***: This option is for Adaptive Native Requests produced by the web application. This requests have to been delegated to the Service Handler.
  1. The service handler has to obtain a [ApiRequest](https://github.com/AdaptiveMe/adaptive-arp-api/blob/master/adaptive-arp-api-specs/src/main/java/me/adaptive/arp/api/APIRequest.java)
  2. Check the Adaptive API version from the [ApiRequest](https://github.com/AdaptiveMe/adaptive-arp-api/blob/master/adaptive-arp-api-specs/src/main/java/me/adaptive/arp/api/APIRequest.java) _apiVersion_ with the current Adaptive version of the native platform.
  3. Obtain the _bridgeType_ with the method getBridge() from the [AppRegistry](https://github.com/AdaptiveMe/adaptive-arp-api/blob/master/adaptive-arp-api-specs/src/main/java/me/adaptive/arp/api/IAppRegistry.java)
  4. Execute the api requested with the _methodName_ inside the [ApiRequest](https://github.com/AdaptiveMe/adaptive-arp-api/blob/master/adaptive-arp-api-specs/src/main/java/me/adaptive/arp/api/APIRequest.java). This method has to be executed in the main queue (Synchronous methods) or in the background queue (Asynchronous methods). This difference could be done with the _asyncId_ parameter from the [ApiRequest](https://github.com/AdaptiveMe/adaptive-arp-api/blob/master/adaptive-arp-api-specs/src/main/java/me/adaptive/arp/api/APIRequest.java). Even for the sync and async requests there's always a sync response for the application.
  5. Once the native platform have a response, this has to be encapsulated into a [APIResponse](https://github.com/AdaptiveMe/adaptive-arp-api/blob/master/adaptive-arp-api-specs/src/main/java/me/adaptive/arp/api/APIResponse.java)
3. **^data:(.*)\\/(.*);base64,(.*)**: This regexp is for intercepting the javascript inline requests of the web application. This requests has to be forwarded again to the application.
4. **GET && whitelist(external resources)**: This method have to validate the request url with the external resources configured in the _io-config.xml_ file.
5. **(GET || POST) && whitelist(external services)**: This method have to validate the request url with the registered services configured in the _io-config.xml_ file.
6. **default**: This is for all the other options. All of this requests has to return a 404 response to the web application.