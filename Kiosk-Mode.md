# Kiosk Mode

Kiosk mode is a configuration for your temi skill that allows you to take control of the screen saver window and instead of the default screen saver being displayed the temi skill will be displayed. This in a sense configures the skill to be home or launcher skill, which will also be displayed on launch.

## Overview

|Return|Method|Description|
|-|-|-|
|void|requestToBeKioskApp()|Request to be the currently selected Kiosk skill|
|boolean|isSelectedKioskApp()|Check whether the skill is the currently selected Kiosk skill|

## Integration

To configure the skill as a kiosk skill you must take the following steps:

1. Open the `AndroidManifest.xml` .

2. In the **application** tag paste the following piece of code:

    ``` xml
    <meta-data
        android:name="com.robotemi.sdk.metadata.KIOSK"
        android:value="TRUE" />
    ```

3. Compile and run the skill.

4. Even though the skill is visible now it is still not set as your temi's kiosk skill, to do so navigate to the settings menu. Now that you have a kiosk skill running you should see a new option in the settings called _Kiosk Mode_. Until the skill is set by launcher to be the default skill its' status will be _OFF_.

5. Click on the kiosk mode option and open the Kiosk Mode page. Turn on the kiosk mode from the top right corner.

6. Select your skill from the list of skills available for kiosk mode configuration. In the case where there is only one of those, it will automatically be selected for you when the mode is turned on.

## Methods

### <span id="requestToBeKioskApp">requestToBeKioskApp()</span>

Using this method to **dynamically apply** to become the currently selected Kiosk skill. Similar to requesting permission, the system will pop up a dialog box after the method is called. After user clicks the "Allow" button, your skill becomes the currently selected Kiosk skill.

- **Prototype**

  ``` java
  void requestToBeKioskApp();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

---

### <span id="isSelectedKioskApp">isSelectedKioskApp()</span>

Check wheather your skill is the currently selected Kiosk skill.

- **Return**

  |Type|Description|
  |-|-|
  |boolean|true(false) means your skill is(is not) currently selected Kiosk skill|

- **Prototype**

  ``` java
  boolean isSelectedKioskApp();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70
