# Navigation

There are two main use cases with regards to locations. The first is location management, and the second is location navigation. The SDK provides methods that allows developers to handle both.
Location management allows you to control temi's locations by saving, deleting, fetching and monitoring their changes, while location navigation allows you to send temi to one of those locations and monitor its navigation status while it's in motion.

<br>

## API Overview

|Return|Method|Description|
|-|-|-|
|boolean|[saveLocation(String location)](#saveLocation)|Save location|
|boolean|[deleteLocation(String location)](#deleteLocation)|Delete location|
|List\<String\>|[getLocations()](#getLocations)|Fetch all saved locations|
|void|[goTo(String location)](#goTo)|Send temi to a specific location|
|void|[goToPosition(Position position)](#goToPosition)|Send temi to a specific position(coordinate)|
|[MapDataModel](#mapDataModel)|[getMapData()](#getMapData)|Get the map data|
|void|[repose()](#repose)|Repositioning temi|

|Interface|Description|
|-|-|
|[OnLocationsUpdatedListener](#onLocationsUpdatedListener)|Locations updated listener|
|[OnGoToLocationStatusChangedListener](#onGoToLocationStatusChangedListener)|Go to location(position) status changed listener|
|[OnDistanceToLocationChangedListener](#onDistanceToLocationChangedListener)|Distance to locations changed listener|
|[OnCurrentPositionChangedListener](#onCurrentPositionChangedListener)|Current position changed listener|
|[OnReposeStatusChangedListener](#onReposeStatusChangedListener)|Listener for the status changed of repositioning|

|Model|Description|
|-|-|
|[Position](#position)|Position(coordinate) in the map|
|[MapDataModel](#mapDataModel)|The map data|
|[MapImage](#mapImage)|The map image data|

<br>

## Methods

### saveLocation()

Use this method to save a new location for temi. Locate temi at the location you wish to save and give it a name, the location coordinates are extracted and passed automatically in the request.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |location|String|Location name you wish to save|

- **Return**

  |Type|Description|
  |-|-|
  |boolean|`true` if save successfully, `false` otherwise|

- **Prototype**

  ``` java
  boolean saveLocation(String location);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.36

---

### deleteLocation()

Use this method to delete a saved location.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |location|String|Location name you wish to delete|

- **Return**

  |Type|Description|
  |-|-|
  |boolean|`true` if delete successfully, `false` otherwise|

- **Prototype**

  ``` java
  boolean deleteLocation(String location);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.44

---

### getLocations()

Use this method to fetch a list of saved locations.

- **Return**

  |Type|Description|
  |-|-|
  |List\<String\>|Locations list|

- **Prototype**

  ``` java
  List<String> getLocations();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.36

---

### goTo()

Use this method to send temi to one of your saved locations.

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |location|String|Location name you wish the robot to navigate to|

- **Prototype**

  ``` java
  void goTo(String location);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.36

---

### getMapData()

Use this method to get the map data. 

~~**This method currently(0.10.70) only supports relatively small map, we will support large map in the next version**.~~ <br/>(**Fixed in version 0.10.71**)

- **Return**

  |Type|Description|
  |-|-|
  |[MapDataModel](#mapDataModel)|The map data|

- **Prototype**

  ``` java
  MapDataModel getMapData();
  ```

- **Required permissions**

  Map

- **Support from**

  0.10.70

- **Note**

  This method is a time-consuming operation and is recommended to be used in a non-main thread. For more details please refer to the [Sampe code](https://github.com/robotemi/sdk/blob/master/sample/src/main/java/com/robotemi/sdk/sample/MapActivity.kt).

---

### goToPosition()

Use this method to send temi to a specific position(coordinate).

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |position|[Position](#position)|Destination coordinate. Ignore its' attribute `tiltAngle` in this method.|

- **Prototype**

  ``` java
  void goToPosition(Position position);
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.70

### repose()

Use this method to start repositioning if temi has lost his position(Caused by being lifted, dragged, etc.).

- **Prototype**

  ``` java
  void repose();
  ```

- **Required permissions**

  None.

- **Support from**

  0.10.72

<br>

## Interfaces

### OnLocationsUpdatedListener

Set your context to implement this listener and add the override method to get the list of saved locations every time it changes.

#### Prototype

``` java
package com.robotemi.sdk.listeners;

interface OnLocationsUpdatedListener {}
```

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |locations|List\<String\>|All saved locations list|

- **Prototype**

  ``` java
  abstract void onLocationsUpdated(List<String> locations)
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnLocationsUpdatedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnLocationsUpdatedListener(OnLocationsUpdatedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnLocationsUpdatedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnLocationsUpdatedListener(OnLocationsUpdatedListener listener);
  ```

- **Support from**

  0.10.36

---

### OnGoToLocationStatusChangedListener

Set your context to implement this listener and add the override method to get navigation information regarding temi's go to location action.

#### Prototype

``` java
package com.robotemi.sdk.listeners;

interface OnGoToLocationStatusChangedListener {}
```

#### Static constants

|Constant|Type|Value|Description|
|-|-|-|-|
|START|String|"start"|Navigation to the location has started|
|CALCULATING|String|"calculating"|Calculating the route to the location|
|GOING|String|"going"|Calculated the route and is on its' way|
|COMPLETE|String|"complete"|Arrived at the desired location |
|ABORT|String|"abort"|Navigation aborted|

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |location|String|The name of the location temi is navigating to|
  |status|String|Navigation status|
  |descriptionId|int|Numerical code that reflects the description of the status|
  |description|String|Verbose more informative description of the navigation status (Such as obstacle info)|

- **Prototype**

  ``` java
  void onGoToLocationStatusChanged(String location, String status, int descriptionId, String description);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnGoToLocationStatusChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnGoToLocationStatusChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener);
  ```

- **Support from**

  0.10.36

---

### OnDistanceToLocationChangedListener

Set your context to implement this listener and add the override method to get the distances to saved locations.

#### Prototype

``` java
package com.robotemi.sdk.navigation.listener;

interface OnDistanceToLocationChangedListener {}
```

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |distances|Map\<String, Float\>|A key-value pair collection with `String` type key(location name) and `Float` type value(distance)|

- **Prototype**

  ``` java
  void onDistanceToLocationChanged(Map<String, Float> distances);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnDistanceToLocationChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnDistanceToLocationChangedListener(OnDistanceToLocationChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnDistanceToLocationChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnDistanceToLocationChangedListener(OnDistanceToLocationChangedListener listener);
  ```

- **Support from**

  0.10.70

---

### OnCurrentPositionChangedListener

Set your context to implement this listener and add the override method to get current position information.

#### Prototype

``` java
package com.robotemi.sdk.navigation.listener;

interface OnCurrentPositionChangedListener {}
```

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |position|[Position](#position)|Current position|

- **Prototype**

  ``` java
  void onCurrentPositionChanged(Position position);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnCurrentPositionChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnCurrentPositionChangedListener(OnCurrentPositionChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnCurrentPositionChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnCurrentPositionChangedListener(OnCurrentPositionChangedListener listener);
  ```

- **Support from**

  0.10.70

---

### OnReposeStatusChangedListener

Set your context to implement this listener and add the override method to listen to the status changes of repositioning.

#### Prototype

``` java
interface OnReposeStatusChangedListener {}
```

#### Static constant

All constants here are only for the status of repositioning.

|Constant|Type|Value|Description|
|-|-|-|-|
|IDLE|int|0|Idle|
|REPOSE_REQUIRED|int|1|Ready to reposition|
|REPOSING_START|int|2|Reposition started|
|REPOSING_GOING|int|3|Repositioning|
|REPOSING_COMPLETE|int|4|Reposition completed|
|REPOSING_OBSTACLE_DETECTED|int|5|Obstacle detected during repositioning|
|REPOSING_ABORT|int|6|Reposition abort|

#### Abstract methods

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |status|int|Status of reposition|
  |description|int|Description of status|

- **Prototype**

  ``` java
  void onReposeStatusChanged(int status, String description);
  ```

#### Method for adding listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnReposeStatusChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void addOnReposeStatusChangedListener(OnReposeStatusChangedListener listener);
  ```

#### Method for removing listener

- **Parameters**

  |Parameter|Type|Description|
  |-|-|-|
  |listener|OnReposeStatusChangedListener|An instance of a class that implements this interface|

- **Prototype**

  ``` java
  void removeOnReposeStatusChangedListener(OnReposeStatusChangedListener listener);
  ```

- **Support from**

  0.10.72

<br>

## Models

### Position

Used for holding the position information.

#### Prototype

``` java
package com.robotemi.sdk.navigation.model;

class Position {}
```

#### Attributes

|Attribute|Type|Description|
|-|-|-|
|x|float|Position coordinate x|
|y|float|Position coordinate y|
|yaw|float|-|
|tiltAngle|Int|Head tilt angle|

---

### MapDataModel

Used for holding the map data.

#### Prototype

``` java
package com.robotemi.sdk.map;

class MapDataModel {}
```

#### Attributes

|Attribute|Type|Description|
|-|-|-|
|mapImage|[MapImage](#mapImage)|The map image data|

### MapImage

Used for holding the map image data.

#### Prototype

``` java
package com.robotemi.sdk.map;

class MapImage {}
```

#### Attributes

|Attribute|Type|Description|
|-|-|-|
|typeId|String|-|
|rows|int|The size of the rows of the map data matrix|
|cols|int|The size of the columns of the map data matrix|
|dt|String|-|
|data|List\<Integer\>|The one-dimensional array converted from map data matrix|
