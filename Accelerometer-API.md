# Goals
The goal of this API is to provide a simple, event-driven, interface to receive a device's accelerometer data.

# Implementation

* IAccelerometer.java

# Approach Notes
An accelerometer is a sensor that gives a measurement of the rate of change of magnitude and direction of velocity of a device (i.e., the acceleration). This API allows a developer to asynchronously query the device's accelerometer and/or to "watch" the accelerometer and, through callbacks, be notified of changes over time. A device's accelerometer provides a measurement of acceleration relative to a resting state and along 3 different axes. These axes are defined with respect to the default orientation of the screen (or keyboard on laptop devices).
* x-axis
   * Holding the device flat, the x-axis runs left to right along the top of the device's screen. Positive acceleration indicates the device is accelerating along the increasing x-axis (i.e. acceleration of the device to the right of the user). Negative acceleration occurs along the decreasing x-axis (i.e. acceleration of the device to the left of the user).
* y-axis
   * Holding the device flat, the y-axis runs from bottom of the device to the bottom of the device's screen (outwards away from the user). Hence, positive acceleration indicates the device is accelerating along the increasing y-axis. If the device is placed on a flat surface, screen up, and the user stands at the "bottom" of the screen - the lowest point on the y-axis - the acceleration of the device is away from the user. Negative acceleration occurs along the decreasing y-axis (i.e. when the user pulls the device towards themselves).
* z-axis
   * The z-axis is perpendicular to the screen plane and increases out of the screen plane. Positive acceleration indicates the device is accelerating along the increasing z-axis. If the device is placed on a flat surface, screen up, the device is accelerating by moving above the surface. Negative acceleration occurs along the decreasing z-axis as it moves towards the ground.

The value of acceleration for each axis is therefore determined by the proportion of acceleration in that axis and is measured in meters over seconds squared (m/s/s - meters per second per second). In a normal resting state, the accelerometer will read 0 (zero) meters per second per second in all axes. Acceleration due to gravity can be measured by allowing the device to free-fall, and assuming the device is allowed to free fall with the rear of the device facing the ground and without any other motion, the x and y axes will measure 0 m/s/s and the z-axis will measure somewhere around -9.8 m/s/s (because of earth's gravity, which varies slightly from place-to-place.

Accelerometer sensors are subject to interference from external "noise" and, therefore, may require calibration. The API should contemplate a means of notifying the application that calibration is required.
