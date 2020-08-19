# System Settings Related

## Overview

In this page we will outline all the SDK util API.

|Return|Method|Description|
|-|-|-|
|String|[getSerialNumber()](#getSerialNumber)|Get temi's Serial Number|
|[BatteryData](#batteryData)|[getBatteryData()](#getBatteryData)|Get temis's Battery information |
|void|[showTopBar()](#showTopBar)|Show Top Bar|
|void|[hideTopBar()](#hideTopBar)|Hide Top Bar|
|boolean|[isHardButtonsDiabled()](#isHardButtonsDiabled)|Is Hard Buttons disabled |
|void|[setHardButtonsDisabled(boolean disable)](#setHardButtonsDisabled)|Disable/Enable Hard Buttons|
|boolean|[getPrivacyMode()](#getPrivacyMode)|Is Privacy Mode on|
|void|[setPrivacyMode(boolean on)](#setPrivacyMode)|Turn on/off Privacy Mode|
|String|[getLauncherVersion()](#getLauncherVersion)|Get the version of Launcher|
|String|[getRoboxVersion()](#getRoboxVersion)|Get the version of Robox|
|void|[toggleWakeup()](#toggleWakeup)|Disable(Enable) wake-up|
|boolean|[isWakeupDisabled()](#isWakeupDisabled)|Check is wake-up disabled|
|void|[toggleNavigationBillboard()](#toggleNavigationBillboard)|Hide(show) billboard during go to|
|boolean|[isNavigationBillboardDisabled()](#isBillboardDisabled)|Check is billboard invisible during go to|

|Listener|Description|
|-|-|
|[OnBatteryStatusChangedListener](#OnBatteryStatusChangedListener)|Battery Data Status Changed listener|
|[OnPrivacyModeChangedListener](#OnPrivacyModeChangedListener)|Privacy Mode Changed listener|

|Model|Description|
|-|-|
|[BatteryData](#batteryData)|Battery Data|

</br>  

## Methods

### <span id="getSerialNumber">getSerialNumber()</span>

Use this method to fetch temi's serial number. This method can be used if you need to use a unique identifier for your temi.

- **Return**

  |Type|Description|
  |-|-|
  |String|temi's serial number|

- **Prototype**

  ``` java
  String getSerialNumber();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.43

---

### <span id="getBatteryData">getBatteryData()</span>

Use this method to manually request information on temi's battery. This information includes: Battery percentage and charging status.

- **Return**

  |Type|Description|
  |-|-|
  |[BatteryData](#batteryData)|Battery data|

- **Prototype**

  ``` java
  BatteryData getBatteryData();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.43

---

### <span id="showTopBar">showTopBar()</span>

Use this method to manually request to show temi's top bar.

- **Prototype**

  ``` java
  void showTopBar();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.43

---

### <span id="hideTopBar">hideTopBar()</span>

Use this method to manually request to hide temi's top bar

- **Prototype**

  ``` java
  void hideTopBar();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.43

---

### <span id="getPrivacyMode">getPrivacyMode()</span>

Use this method to get temi's privacy mode status.

- **Return**

  |Type|Description|
  |-|-|
  |boolean|true if privacy mode is on, false otherwise|

- **Prototype**

  ``` java
  boolean getPrivacyMode();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.53

---

### <span id="setPrivacyMode">setPrivacyMode()</span>

Use this method to set the status programmatically.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |on|boolean|true to turn on privacy mode, false to turn off|

- **Prototype**

  ``` java
  void setPrivacyMode(boolean on);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.53

---

### <span id="isHardButtonsDiabled">isHardButtonsDisabled()</span>

Use this method to get whether the hardware button is currently disabled.

- **Return**

  |Type|Description|
  |-|-|
  |boolean|true if hard buttons is disabled, false otherwise|

- **Prototype**

  ``` java
  boolean isHardButtonsDisabled();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.53

---

### <span id="setHardButtonsDisabled">setHardButtonsDisabled()</span>

Use this method to disable or enable hard buttons.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |disable|boolean|true to disable the hard buttons, false to enable hard buttons|

- **Prototype**

  ``` java
  void setHardButtonsDisabled(boolean disable);
  ```

- **Required permissions**

  Selected Kiosk, Settings

- **Support from**

  0.10.53

---

### <span id="getLauncherVersion">getLauncherVersion()</span>

Use this method to get the version of Launcher.

- **Return**

  |Type|Description|
  |-|-|
  |String|The version of Launcher|

- **Prototype**

  ``` java
  String getLauncherVersion();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.65

---

### <span id="getRoboxVersion">getRoboxVersion()</span>

Use this method to get the version of Robox.

- **Return**

  |Type|Description|
  |-|-|
  |String|The version of Robox|

- **Prototype**

  ``` java
  String getRoboxVersion();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.65
  
---

### <span id="toggleWakeup">toggleWakeup()</span>

In kiosk mode you have the option of toggling the wakeup trigger on and off to your liking.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |disabled|boolean|Set true(false) to disable(enable)|

- **Prototype**

  ``` java
  void toggleWakeup(boolean disabled);
  ```

- **Required permissions**

  Selected Kiosk, Settings

- **Support from**

  0.10.44

---

### <span id="isWakeupDisabled">isWakeupDisabled()</span>

Check wheather wake-up is disabled.

- **Return**

  |Type|Description|
  |-|-|
  |boolean|true(false) means disabled(enabled)|

- **Prototype**

  ``` java
  boolean isWakeupDisabled();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

---

### <span id="toggleBillboard">toggleBillboard()</span>

In kiosk mode you have the option of toggling the visibility of the navigation billboard when you perform goTo commands.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |disabled|boolean|Set true(false) to hide(show)|

- **Prototype**

  ``` java
  void toggleNavigationBillboard(boolean disabled);
  ```

- **Required permissions**

  Selected Kiosk, Settings

- **Support from**

  0.10.44

---

### <span id="isBillboardDisabled">isNavigationBillboardDisabled()</span>

Check wheather navigation billboard is invisible.

- **Return**

  |Type|Description|
  |-|-|
  |boolean|true(false) means invisible(visible)|

- **Prototype**

  ``` java
  boolean isNavigationBillboardDisabled();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

</br>

## Listeners

Below are details regarding utils listeners.

### <span id="OnBatteryStatusChangedListener">OnBatteryStatusChangedListener</span>

This listener will listen to the status of battery data changed. Set your context to implement this listener and add the override method to get the battery status changes.

``` java
package com.robotemi.sdk.listener;

interface OnBatteryStatusChangedListener{};
```

#### Abstract methods

- **Parameters**

  |Parameters|Type|Description|
  |-|-|-|
  |batteryData|[BatteryData](#batteryData)|BatteryData object containing temi's battery status information|

- **Prototype**

  ``` java
  void onBatteryStatusChanged(BatteryData batteryData);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnBatteryStatusChangedListener|The object of the class implements this listener interface|

- **Prototype**

  ``` java
  void addOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnBatteryStatusChangedListener|The object of the class implements this listener interface|

- **Prototype**

  ``` java
  void removeOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener);
  ```

---

### <span id="OnPrivacyModeChangedListener">OnPrivacyModeChangedListener</span>

This listener will listen to the status of privacy mode changed. Set your context to implement this listener and add the override method to get the privacy mode state changes.

``` java
package com.robotemi.sdk.listener;

interface OnPrivacyModeChangedListener {};
```

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |state|boolean|state will be true if privacy mode is on else flase|

- **Prototype**

  ``` java
  void onPrivacyModeChanged(boolean state);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnPrivacyModeChangedListener|The object of the class implements this listener interface|

- **Prototype**

  ``` java
  void addOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnPrivacyModeChangedListener|The object of the class implements this listener interface|

- **Prototype**

  ``` java
  void removeOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener);
  ```

</br>

## Models

Below are the list of models used in the utils methods

### <span id="batteryData">BatteryData</span>

Object used to hold information regarding temi's battery.

``` java
package com.robotemi.sdk;

class BatteryData {};
```

#### Attributes

|Attribute|Type|Description|
|-|-|-|
|level|int|Battery level in percentage 1-100%|
|isCharging|boolean|true if temi is charging else false|
