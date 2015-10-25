[Back to Home](https://github.com/SpazeDog/utils-lib/wiki)

______________________________

The `Configuration` class can be used to easily collect information about the device's current state among other things. This is mostly a convenience class to simplify getting certain information.

**Example**

```java
// Get the display's smallest size in dip
Configuration.getDisplaySW();

// Get the display's largest size in dip
Configuration.getDisplayLW();

// Get the display height in dip
Configuration.getDisplayHeight();

// Get the display width in dip
Configuration.getDisplayWidth();

// Check whether or not the display is currently in landscape state
Configuration.inLandscape();
```