# Kiosk Mode

## Overview
Kiosk mode is a configuration for your temi skill that allows you to take control of the screen saver window and instead of the default screen saver being displayed the temi skill will be displayed. This in a sense configures the skill to be home or launcher skill, which will also be displayed on launch.

## Implementation
To configure the skill as a kiosk skill you must take the following steps:
1. Open the `AndroidManifest.xml`
2. In the **application** tag paste the following piece of code:
`        <meta-data
                android:name="com.robotemi.sdk.metadata.KIOSK"
                android:value="TRUE" />`
3. Compile and run the skill
4. Even though the skill is visible now it is still not set as your temi's kiosk skill, to do so navigate to the settings menu. Now that you have a kiosk skill running you should see a new option in the settings called _Kiosk Mode_.