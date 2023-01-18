# temi Center

The features here need to be configured in the [temi Center][center] before they can be used.


### Sequence 

Sequence, is a powerful tool with easy block building interface to achieve chained functionality.

With a few clicks, drags in the sequence editor on temi Center, user will be able to put a serial of movement, speaking, audio, video, image togeter, and play everything with one trigger event like a single click, scheduled seqeunce, etc.

From SDK, user can fetch, play and control sequences belongs to the organization.

### Greet Mode

Greet mode is a feature that integrates many hardware and software functions on temi robot, providing a detection, recognition, greeting and guiding flow.

The configuration is also easy and powerful. It can be as complex as a concierge will do with patrolling, face recongition, sequence all in one place. Or very minimum to be used in the background to support Kiosk apps and just provide detection callbacks.

From SDK, user can monitor the status change of greet mode, and react accordingly.

### Face recognition

Face recognition is used to do detection and recognizion. It can be used in greet mode, also can be running standalone by starting it from SDK.


From 129 version, under greet mode, there will be more information provided for unregistered detection, such as an UUID which supposed to be consistent across multiple sessions of greet mode, as used for first visit and re-visit detection.

The maximum size of unregistered pool is 200, it will be cleared on robot boot, or midnight if greet mode is OFF.


<br>

## API Overview

|Return|Method|Description|
|-|-|-|
|void|[startFaceRecognition()](#startFaceRecognition)|Start face recognition|
|void|[stopFaceRecognition()](#stopFaceRecognition)|Stop face recognition|
|List\<[SequenceModel](#sequenceModel)\>|[getAllSequences()](#getAllSequences)|Get all sequences|
|void|[playSequence(String sequenceId)](#playSequence)|Play specific sequence by `sequenceId`|
|void|[playSequence(String sequenceId, boolean withPlayer)](#playSequenceWithPlayer)|Play specific sequence by `sequenceId` and set wheather show the player panel when sequence is playing|
|InputStream|[getInputStreamByMediaKey(ContentType contentType, String mediaKey)](#getInputStreamByMediaKey)|Obtain the input stream of the file by `contentType` and `mediaKey` (currently only used to obtain the contact photo for face recognition)|
|List<Pair<String, String>>|[getSignedUrlByMediaKey(List\<String\> mediaKeys, int width, int height)](#getSignedUrlByMediaKey)|Get the list of the pair for media key and signed URL by mediaKeys|
|void|[controlSequence(SequenceCommand sequenceCommand)](#controlSequence)|Control the currently playing Sequence|
|int|[setInteractionState(Boolean on)](#setInteractionState)|Set interaction state as ON, to keep greet mode under interaction state.|

|Interface|Description|
|-|-|
|[OnSequencePlayStatusChangedListener](#onSequencePlayStatusChangedListener)|Sequence status changed listener|
|[OnFaceRecognizedListener](#onFaceRecognizedListener)|Face recognition listener|
|[OnContinuousFaceRecognizedListener](#onContinuousFaceRecognizedListener)|Continuous face recognition listener|
|[OnGreetModeStateChangedListener](#onGreetModeStateChangedListener)|Greet mode state changed listener|

|Models|Description|
|-|-|
|[ContactModel](#contactModel)|Contact data|
|[SequenceModel](#sequenceModel)|Sequence data|
|[ContentType](#contentType)|Content type|
|[SequenceCommand](#sequenceCommand)|Sequence control command|

<br>

## Methods

### startFaceRecognition()

Use this method to start temi's face recognition and send the face data back to the callback method of [OnFaceRecognizedListener](#onFaceRecognizedListener).

- **Prototype**

  ``` java
  void startFaceRecognition();
  ```

- **Required permissions**

  Selected Kiosk (Before 129 version), Face Recognition

- **Support from**

  0.10.70

---

### stopFaceRecognition()

Use this method to stop the face recognition.

- **Prototype**

  ``` java
  void stopFaceRecognition();
  ```

- **Required permissions**

  Selected Kiosk (Before 129 version), Face Recognition

- **Support from**

  0.10.70

---

### getAllSequences()

Use this method to get all the sequences under organization that configured on [temi Center][center].

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |tags|List\<String\>|Sequence tags(configure at temi Center), optional parameter, return all the sequences if not passed in|

- **Return**

  |Type|Description|
  |-|-|
  |List\<[SequenceModel](#sequenceModel)\>|All sequences list|

- **Prototype**

  ``` java
  List<SequenceModel> getAllSequences();
  ```

- **Required permissions**

  Sequence

- **Support from**

  0.10.70

- **Note**

  This method is a time-consuming operation and is recommended to be used in a non-main thread.

---

### playSequence()

Use this method to play a specific sequence.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |sequenceId|String|ID of the sequence|

- **Prototype**

  ``` java
  void playSequence(String sequenceId);
  ```

- **Required permissions**

  Sequence

- **Support from**

  0.10.70

---

### playSequence() <a name="playSequenceWithPlayer" />

Use this method to play a specified sequence, and you can choose whether to display the sequence player control interface. The player control interface can pause, play, previous and next operations on the sequence.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |sequenceId|String|ID of the sequence|
  |withPlayer|boolean|Show player or no|

- **Prototype**

  ``` java
  void playSequence(String sequenceId, boolean withPlayer);
  ```

- **Required permissions**

  Sequence

- **Support from**

  0.10.73

---

### getInputStreamByMediaKey()

Use this method to obtain the input stream of the file by `mediaKey`, currently only used to obtain the contact photo for face recognition.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |contentType|[ContentType](#contentType)|Content type|
  |mediaKey|String|Media key of the file|

- **Return**

  |Type|Description|
  |-|-|
  |InputStream|Input stream of the file|

- **Prototype**

  ``` java
  InputStream getInputStreamByMediaKey(ContentType contentType, String mediaKey);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

- **Note**

  This method is a time-consuming operation and is recommended to be used in a non-main thread.

---

### getSignedUrlByMediaKey()

Use this method to get signed URL by `mediaKeys` , `width` , `height`.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |mediaKeys|List\<String\>|List of media keys|
  |width|int|The width of the image, will return the original resource if no parameter passed|
  |height|int|The height of the image, will return the original resource if no parameter passed|

- **Return**

  |Type|Description|
  |-|-|
  |List<Pair<String, String>>|The list that holds the pair for media key and signed URL|

- **Prototype**

  ``` java
  List<Pair<String, String>> getSignedUrlByMediaKey(List<String> mediaKeys, int width, int height);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

- **Note**

  This method is a time-consuming operation and is recommended to be used in a non-main thread.

---

### controlSequence()

Use this method to control the currently playing Sequence, including stop, play, pause, previous and next operations.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |sequenceCommand|[SequenceCommand](#sequenceCommand)|Control command|

- **Prototype**

  ``` java
  void controlSequence(SequenceCommand sequenceCommand);
  ```

- **Required permissions**

  Selected Kiosk (Before 129 version), Settings

- **Support from**

  0.10.78

---

### setInteractionState()

Use this method to set interaction state as ON, to keep greet mode under interaction state.

Before 130 version, greet mode interaction is decided internally by robot movement, voice conversation, etc.

Since 130 version, home screen app can keep robot at interaction phase in greet mode.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |on|Boolean|true to hold it as interaction state|

- **Return**

  |Type|Description|
  |-|-|
  |int|-1 for failed to request, maybe robot is not ready<br>0 for request succeed<br>403 for current app is not selected Home screen app|

- **Prototype**

  ``` java
  int setInteractionState(Boolean on);
  ```

- **Required permissions**

  Selected Kiosk.

- **Support from**

  1.130.0

<br>

## Interfaces

### OnFaceRecognizedListener

Set your context to implement this listener and add the override method to get the contact information when someone is recognized. When the recognized face has been configured in the [temi Center][center], other information of the corresponding [contact](#contactModel) will be returned; and if it has not been configured in the [temi Center][center], an empty [ContactModel](#contactModel) object will be returned.

#### Prototype

``` java
package com.robotemi.sdk.face;

interface OnFaceRecognizedListener {}
```

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |contactModelList|List\<[ContactModel](#contactModel)\>|Contact set corresponding to the recognized face|

- **Prototype**

  ``` java
  void onFaceRecognized(List<ContactModel> contactModelList);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnFaceRecognizedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnFaceRecognizedListener(OnFaceRecognizedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnFaceRecognizedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnFaceRecognizedListener(OnFaceRecognizedListener listener);
  ```

- **Required permissions**

  Face Recognition

- **Support from**

  0.10.70

---

### OnContinuousFaceRecognizedListener

Set your context to implement this listener and add the override method to get the contact information when someone is recognized. When the recognized face has been configured in the [temi Center][center], other information of the corresponding [contact](#contactModel) will be returned; and if it has not been configured in the [temi Center][center], an empty [ContactModel](#contactModel) object will be returned.

**Note:** Face recognition results will be issued frequently, please consider filtering part of the data as needed to achieve the desired frequency.

#### Prototype

``` java
package com.robotemi.sdk.face;

interface OnContinuousFaceRecognizedListener {}
```

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |contactModelList|List\<[ContactModel](#contactModel)\>|Contact set corresponding to the recognized face|

- **Prototype**

  ``` java
  void onContinuousFaceRecognized(List<ContactModel> contactModelList);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnContinuousFaceRecognizedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnContinuousFaceRecognizedListener(OnContinuousFaceRecognizedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnContinuousFaceRecognizedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnContinuousFaceRecognizedListener(OnContinuousFaceRecognizedListener listener);
  ```

- **Required permissions**

  Face Recognition

- **Support from**

  0.10.77

---

### OnSequencePlayStatusChangedListener

Set your context to implement this listener and add the override method to listen to the status of the sequence.

#### Prototype

``` java
package com.robotemi.sdk.sequence;

interface OnSequencePlayStatusChangedListener {}
```

#### Static constant <a name="sequenceStatus" />

|Constant|Type|Value|Description|
|-|-|-|-|
|IDLE|int|0|Finish playing|
|PREPARING|int|1|Source preparing|
|PLAYING|int|2|Playing|
|ERROR|int|-1|Errors occurred while playing|

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |status|int|Sequence's [status](#sequenceStatus)|

- **Prototype**

  ``` java
  void onSequencePlayStatusChanged(int status);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnSequencePlayStatusChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnSequencePlayStatusChangedListener(OnSequencePlayStatusChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnSequencePlayStatusChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnSequencePlayStatusChangedListener(OnSequencePlayStatusChangedListener listener);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

---

### OnGreetModeStateChangedListener

Set your context to implement this listener and add the override method to listen to the status of the Greet mode.

#### Prototype

``` java
package com.robotemi.sdk.listeners;

interface OnGreetModeStateChangedListener {}
```

#### Static constant <a name="greetModeState" />

|Constant|Type|Value|Description|
|-|-|-|-|
|HOLD|int|0|Idle|
|SEARCHING|int|1|Waiting a person|
|PREPARING|int|2|Preparing for Greet mdoe|
|GREETING|int|3|Greeting|
|INTERACTION|int|4|User interaction|
|POST_INTERACTION|int|5|User left|
|ERROR|int|-1|Error occurred|

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |status|int|Greet mode's [state](#greetModeState)|

- **Prototype**

  ``` java
  void onGreetModeStateChanged(int state);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnGreetModeStateChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnGreetModeStateChangedListener(OnGreetModeStateChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnGreetModeStateChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnGreetModeStateChangedListener(OnGreetModeStateChangedListener listener);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.79

<br>

## Models

### ContactModel

Used for holding the contact data.

#### Prototype

  ``` java
  package com.robotemi.sdk.face;

  class ContactModel {}
  ```

#### Attributes

|Attribute|Type|Description|
|-|-|-|
|firstName|String|First name of contact|
|lastName|String|Last name of contact|
|gender|String|Gender|
|imageKey|String|The media key for the contact photo, Obtain the corresponding file input stream through the [getInputStreamByMediaKey(String mediaKey)](#getInputStreamByMediaKey) method.|
|description|String|Description information|
|userId|String|Contact ID for registered user, for temi registered users (userType = 0), it is MD5 format e.g. `d7cbcc25cc3fa002d28687ea1136324e`,<br> 24 hex characters for contacts with only face images (userType = 1), e.g. `507fffffbcf86cd799430000`<br> an 12 hex UUID for visitor (userType = 2), e.g. `3965f7ac0d8b`  (Supported in 129 version).<br> From 129 release, launcher version 17009. If not recognized, this will be a face id that remains the same for each face when it stays in the camera frame. Face id will start from 1 in each recognition session. (userType = -1)|
|age|int|Age (Supported in 129 version)|
|userType|int|0: registered temi user。<br>1: temi contacts, unregistered temi user but with face images registered. <br> 2: Visitor under Greet Mode, UUID shall be available.<br> -1: detected but not recognized. (Supported in 129 version)|
|similarity|double|Similarity of current detection compared to the registered user or UUID face, range from 0.7 to 1.0  (Supported in 129 version)|

#### Sample

Please refer to the [sample code](https://github.com/robotemi/sdk/blob/master/sample/src/main/java/com/robotemi/sdk/sample/MainActivity.java#L1044-L1056) for more details.

---

### ContentType

Used for holding the content type, Face recognition image and map data only for now.

#### Prototype

``` java
package com.robotemi.sdk.constants;

enum ContentType {
    FACE_RECOGNITION_IMAGE,
    MAP_DATA_IMAGE
}
```

---

### SequenceModel

Used for holding the sequence data.

#### Prototype

``` java
package com.robotemi.sdk.sequence;

class SequenceModel {}
```

#### Attributes

|Attribute|Type|Description|
|-|-|-|
|id|String|ID of sequence|
|name|String|Name of sequence|
|description|String|Description of sequence|
|imageKey|String|The media key for the sequence photo, Obtain the corresponding signed URL through the [getSignedUrlByMediaKey()](#getSignedUrlByMediaKey) method.|
|tags|List\<String\>|Tags of sequence|

---

### SequenceCommand

Used for holding the control command for Sequence, including stop, play, pause, next step, and previous step.

``` java
package com.robotemi.sdk.constants;

enum SequenceCommand {
    STOP,
    PLAY,
    PAUSE,
    STEP_FORWARD,
    STEP_BACKWARD;
}
```

[center]: https://center.robotemi.com
