Welcome to the adaptive-arp-api wiki!

# Implementation Status
| Source Definition							| Java | ObjC | C# | AS |
|-----------------------------------------|------|-------------|--------|--------------|
| me/adaptive/arp/api/IAccelerometer.java | **1.0** | | | |
| me/adaptive/arp/api/IAds.java | | | | |
| me/adaptive/arp/api/IAlarm.java | | | | |
| me/adaptive/arp/api/IAmbientLight.java | | | | |
| me/adaptive/arp/api/IAnalytics.java | | | | |
| me/adaptive/arp/api/IAudio.java | | | | |
| me/adaptive/arp/api/IBarcode.java | | | | |
| me/adaptive/arp/api/IBarometer.java | | | | |
| me/adaptive/arp/api/IBluetooth.java | | | | |
| me/adaptive/arp/api/IBrowser.java | | | | |
| me/adaptive/arp/api/ICalendar.java | | | | |
| me/adaptive/arp/api/ICamera.java | | | | |
| me/adaptive/arp/api/ICapabilities.java | **1.0** | | | |
| me/adaptive/arp/api/ICloud.java | | | | |
| me/adaptive/arp/api/ICompression.java | | | | |
| me/adaptive/arp/api/IConcurrent.java | | | | |
| me/adaptive/arp/api/IContact.java | | | | |
| me/adaptive/arp/api/ICrypto.java | | | | |
| me/adaptive/arp/api/IDatabase.java | | | | |
| me/adaptive/arp/api/IDataStream.java | | | | |
| me/adaptive/arp/api/IDesktop.java | | | | |
| me/adaptive/arp/api/IDevice.java | | | | |
| me/adaptive/arp/api/IDisplay.java | | | | |
| me/adaptive/arp/api/IFacebook.java | | | | |
| me/adaptive/arp/api/IFile.java | | | | |
| me/adaptive/arp/api/IGeolocation.java | | | | |
| me/adaptive/arp/api/IGlobalization.java | | | | |
| me/adaptive/arp/api/IGooglePlus.java | | | | |
| me/adaptive/arp/api/IGyroscope.java | | | | |
| me/adaptive/arp/api/IImaging.java | | | | |
| me/adaptive/arp/api/ILifecycle.java | | | | |
| me/adaptive/arp/api/ILinkedIn.java | | | | |
| me/adaptive/arp/api/ILogging.java | | | | |
| me/adaptive/arp/api/IMagnetometer.java | | | | |
| me/adaptive/arp/api/IMail.java | | | | |
| me/adaptive/arp/api/IManagement.java | | | | |
| me/adaptive/arp/api/IMap.java | | | | |
| me/adaptive/arp/api/IMessaging.java | | | | |
| me/adaptive/arp/api/INetworkInfo.java | | | | |
| me/adaptive/arp/api/INetworkNaming.java | | | | |
| me/adaptive/arp/api/INetworkReachability.java | | | | |
| me/adaptive/arp/api/INetworkStatus.java | | | | |
| me/adaptive/arp/api/INFC.java | | | | |
| me/adaptive/arp/api/INotification.java | | | | |
| me/adaptive/arp/api/INotificationLocal.java | | | | |
| me/adaptive/arp/api/IOAuth.java | | | | |
| me/adaptive/arp/api/IOCR.java | | | | |
| me/adaptive/arp/api/IOpenId.java | | | | |
| me/adaptive/arp/api/IOS.java | | | | |
| me/adaptive/arp/api/IPrinting.java | | | | |
| me/adaptive/arp/api/IProximity.java | | | | |
| me/adaptive/arp/api/IQRCode.java | | | | |
| me/adaptive/arp/api/IRSS.java | | | | |
| me/adaptive/arp/api/IRuntime.java | | | | |
| me/adaptive/arp/api/ISecurity.java | | | | |
| me/adaptive/arp/api/IServices.java | | | | |
| me/adaptive/arp/api/ISettings.java | | | | |
| me/adaptive/arp/api/ISocket.java | | | | |
| me/adaptive/arp/api/IStore.java | | | | |

# Approach

### Synchronous & Asynchronous Mode
The APIs provide a blend of synchronous and asynchronous methods – ECMAScript supports both of these:
* Synchronous Mode: Methods using this mode do not return responses or control to the caller until the invocation is complete.
* Asynchronous Mode: Methods using this mode return control to the caller immediately and notify the caller (via callback or listeners) when the invocation has produced a result.
Callbacks & Listeners
Both callback methods and listeners are supported by the APIs:
* Callback: Callback interfaces are specified as arguments in a method that do not return results (void). When a method produces a result, the callback is invoked. Callback methods are used in scenarios that may trigger security prompts or may involve long-running operations (i.e. get geolocation, process image, etc.).
   * Callbacks provide a means to notify a success and an error condition.
   * A single Callback interface can accommodate both success and error methods but they can be provided as different Callbacks as arguments in a method invocation.
   * Callbacks may also be used to pass control to the application so that it can override results when a condition is met. For example, when a display is rotated, the application may wish to override the rotation and specify that the rotation should not take place; in this scenario, is a callback is registered, the application can respond with whether the rotation should occur or not.
   * While multiple listeners can be registered to listen for events, only the last callback passed as an argument in a method is applied overriding any previously registered callbacks. Therefore, either no or one callback can be available at any moment in time.
* Listeners: Listeners are registered (and de-registered) using methods provided by the API. When an event occurs (a result is produced), all registered listeners are notified. APIs will continue notifying listeners until they have been deregistered. Listeners are used in scenarios where an event may occur several times during the application lifecycle (i.e. connectivity change, display orientation change, etc.).
o	Listeners are notified from the moment they’re registered to the moment they’re de-registered.

### High-Level & Low-Level
One size doesn't fit all - the general goal will be to provide the minimum viable interface definition depending on the scope of the API. The objective will be to flesh out APIs over time to ensure there is a balance between easier to use high-level APIs and low-level APIs for those needing additional control.
