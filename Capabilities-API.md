# Goals
The goal of this API is to expose device, operating system and runtime specific capabilities. These capabilities are used by hybrid applications to determine the types of functions that are available on the platform at runtime. The aim is to expose these capabilities at DOM level so that HTML applications can customize their presentation and enable/disable features depending on the platform’s capabilities. This type of functionality is especially important for universal applications that are engineered to run on multiple device types with a multiplicity of viewport dimensions and hardware characteristics yet seeking to maintain a single and common code-base. This API is at the very core of the system and is expected to provide data to the hybrid application as well as other components and APIs of the platform.

# Implementation

* me.adaptive.arp.api.ICapabilities.java

# Approach Notes
For the needs of a hybrid application, a simple high-level API is desired. The API should provide the least viable set functions to determine the presence of certain features on the platform. The Capabilities API provides read-only values that are not generally expected to change during an application's lifecycle - therefore, the API is does expected to provide functions with support for callbacks. In general terms, the following statements apply:
* Checking for the availability of a specific capability should respond with true or false - true where the specific capability is supported, false otherwise. 
   * For example, capabilitySupported(DISPLAY_ROTATION) : true - display rotation is supported.
* Where a capability is available and there are multiple options (a list of features for the given capability), an array of enumerated values will be returned with the feature types. 
   * For example, getCapabilityFeatures(DISPLAY_ROTATION) : [PortraitPrimary,PortraitSecondary,LandscapePrimary,LandscapeSecondary] - 4 rotations are supported.

The following group of capabilities are contemplated within this API:
* Communication Functions (Mail, Telephony, etc.)
* Data Functions (Specifically, whether local storage is supported)
* Media Functions (Audio, Video, Camera, etc.) 
* Net Functions (Specifically, whether the types of connectivity supported)
* Notification Functions (Specifically, whether the platform is able to receive and respond to notifications)
* Sensor types (Geolocation, Accelerometer, etc.)
* Display characteristics (Dimensions, Rotation, etc.)
* Device characteristics (Specifically, the vendor, brand and model of device in additional to a broader category as per the platform definition (see Device Categories).
* OS characteristics (Specifically, the vendor, version and type of operating system).

The device categorisation used within the Adaptive Platform (see Device Categories) is also useful when providing a presentation layer that is able to be responsive to the different navigation paradigms that predominate on the supported platforms.

Existing W3C applicable standards and specifications will be followed whenever possible to ensure a consistent transition to open and standard APIs whenever they become available across the majority of devices.