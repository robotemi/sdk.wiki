# Install Your Application On Temi
***

You can begin by downloading ADB (Android Debug Bridge) on the computer you wish to develop for temi. Please follow [this](https://www.xda-developers.com/install-adb-windows-macos-linux/) tutorial on how to download and set up ADB on your computer.

Once you have adb set up on your computer, you can run your code on temi by:

**Step 1**: Make sure you are connected to the same WiFi network as your robot.

**Step 2**: on temi - go to Settings -> temi Developer Tools -> tap on ADB Port Opening.

**Step 3**: on computer - Using the IP address on the top right of temi’s screen you can connect to the robot and test your code. Type this command into the terminal/command prompt. “adb connect <IP_ADDRESS>:5555”