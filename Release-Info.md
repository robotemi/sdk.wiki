### Version 0.10.70
|Date|Launcher compatibility|
|:-:|:-:|
|July 31, 2020|**TBD**|

#### What's new

##### Methods

- [temi Permission](https://github.com/robotemi/sdk/wiki/permission)
- [Request to be the selected Kiosk skill](https://github.com/robotemi/sdk/wiki/kiosk-mode#requestToBeKioskApp)
- [Top movement status green badge(Enable/Disable, Get wheather it is enabled)]()
- [Detection mode(Enable/Disable, Get wheather it is enabled, Set the max distance for detecting)]()
- [Auto return(Enable/Disable, Get wheather it is enabled)]()
- [Set/Get current volume]()
- [Set/Get navigation obstacles safety level]()
- [Set/Get go to speed level]()
- [Start/Stop face recognition]()
- [Get/Play sequences]()
- [Go to position]()
- [Get map data]()
- [Trigger default NLU service]()
- [Get wheather wake-up is enabled]()
- [Override default ASR]()

##### Interfaces
- [temi permission request result callback](https://github.com/robotemi/sdk/wiki/permission#onRequestPermissionResultListener)
- [Distance from current position to locations changed listener]()
- [Current position changed listener]()
- [Sequence playing status changed listener]()
- [Robot lifted listener]()
- [Detection mode data(Distance, angle..) changed listener]()
- [Face recognized listener]()
- [temi SDK error callback]()

---

### Version 0.10.65

|Date|Launcher compatibility|
|:-:|:-:|
|May 19, 2020|**Supported from version 13365**|

#### What's new

##### Methods

- [Get Version of Launcher](https://github.com/robotemi/sdk/wiki/Utils#getLauncherVersion)
- [Get Version of Robox](https://github.com/robotemi/sdk/wiki/Utils#getRoboxVersion)

##### Interfaces

- [Telepresence Event Listener](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#addOnTelepresenceEventChangedListener)

---

### Version 0.10.63

|Date|Launcher compatibility|
|:-:|:-:|
|April 8, 2020|**Supported from version 13146**|

#### What's new

##### Methods

- [temi speak actively and wait for the user to answer](https://github.com/robotemi/sdk/wiki/Speech#askQuestion)
- [Finish Conversation (Stop recording for ASR)](https://github.com/robotemi/sdk/wiki/Speech#finishConversation)
- [Cover temi’s original voice flow](https://github.com/robotemi/sdk/wiki/Speech#addAsrListener)

---

### Version 0.10.6

|Date|Launcher compatibility|
|:-:|:-:|
|January 22, 2020|**Supported from version 12668**|

#### What's new

##### Methods

- [Disable(Enable) Hard Buttons](https://github.com/robotemi/sdk/wiki/Utils#hardButtonsDisabled)

---

### Version 0.10.53

|Date|Launcher compatibility|
|:-:|:-:|
|December 10, 2019|**Supported from version 11969**|

#### What's new

##### Methods

- [Constraint Follow](https://github.com/robotemi/sdk/wiki/Follow#constraintBeWith)
- [Toggle Privacy Mode](https://github.com/robotemi/sdk/wiki/Utils#privacyMode)

##### Interfaces

- [Privacy mode status changed listener](https://github.com/robotemi/sdk/wiki/Utils#onPrivacyModeChangedListener)
- [User Interaction and Detection](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction)
- [Battery Status Listener](https://github.com/robotemi/sdk/wiki/Utils#addOnBatteryStatusChangedListener)
- [ASR Listener](https://github.com/robotemi/sdk/wiki/Speech#addAsrListener)

##### Note

- There is no distinction between Chinese and English Launchers in using temi SDK from 0.10.53 version. That is, the same SDK can be used for Chinese and English robots. The integration mode is as follow:

  ``` groovy
  implementation 'com.robotemi:sdk:0.10.53'
  ```
  
- Welcoming Mode Listeners that were released in previous SDK versions are now replaced with User Detection & Interaction listeners. This is to provide more feedback on temi's state machines and more flexibility for development.

---

### Version 0.10.49

|Date|Launcher compatibility|
|:-:|:-:|
|November 14, 2019|**Supported from version 11642**|

#### What's new

##### Methods

- [Wakeup](https://github.com/robotemi/sdk/wiki/Speech#wakeup)
- [Get Wakeup Word](https://github.com/robotemi/sdk/wiki/Speech#wakeword)

---

### Version 0.10.44

|Date|Launcher compatibility|
|:-:|:-:|
|September 19, 2019|**Supported from version 11254**|

#### What's new

##### Methods

- [Kiosk Mode](https://github.com/robotemi/sdk/wiki/Kiosk-Mode)
- [Toggle Wakeup](https://github.com/robotemi/sdk/wiki/Kiosk-Mode#toggleWakeup)
- [Toggle Navigation Billboard](https://github.com/robotemi/sdk/wiki/Kiosk-Mode#toggleBillboard)
- [Delete Location](https://github.com/robotemi/sdk/wiki/Locations#delete-location)

---

### Version 0.10.43

|Date|Launcher compatibility|
|:-:|:-:|
|September 5, 2019|**Supported from version 10723**|

#### What's new

##### Methods

- [Get Battery Data](https://github.com/robotemi/sdk/wiki/Utils#getBatteryData)
- [Get Robot Serial Number](https://github.com/robotemi/sdk/wiki/Utils#getSerialNumber)
- [Stop Movement](https://github.com/robotemi/sdk/wiki/Movement#stopMovement)
