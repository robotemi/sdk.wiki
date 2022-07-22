# 导航与地图

关于位置地点，主要有两个部分。第一个是地点位置管理，第二个是地点位置导航。 SDK提供了允许开发者同时处理两个部分的一些方法接口。地点位置管理部分可以让你通过保存、删除、获取以及监听地点列表变化来管理控制地点；而地点位置导航则可以让temi前往到其中的某一个地点并监听导航过程中的状态信息变化。

<br>

## API 概览

|返回值|方法|说明|
|-|-|-|
|boolean|[saveLocation(String location)](#saveLocation)|保存地点|
|boolean|[deleteLocation(String location)](#deleteLocation)|删除地点|
|List\<String\>|[getLocations()](#getLocations)|获取所有已保存的地点|
|void|[goTo(String location, boolean backwards, boolean noBypass, SpeedLevel speedLevel)](#goTo)|让 temi 前往某个指定地点|
|void|[goToPosition(Position position, boolean backwards, boolean noBypass, SpeedLevel speedLevel)](#goToPosition)|让 temi 前往某个位置（坐标）|
|[MapDataModel](#mapDataModel)|[getMapData()](#getMapData)|获取地图数据|
|void|[repose()](#repose)|重定位|
|List<[MapModel](#mapModel)>|[getMapList()](#getMapList)|获取已备份的地图列表|
|void|[loadMap(String mapId)](#loadMap)|通过地图 ID 加载地图|
|void|[loadMap(String packageName, String mapId, boolean reposeRequired, Position position)](#loadMapWithPosition)|在指定的位置坐标上通过地图 ID 来加载地图|

|接口|说明|
|-|-|
|[OnLocationsUpdatedListener](#onLocationsUpdatedListener)|地点变化监听器|
|[OnGoToLocationStatusChangedListener](#onGoToLocationStatusChangedListener)|go to 地点（位置坐标）时的状态变化监听器|
|[OnDistanceToLocationChangedListener](#onDistanceToLocationChangedListener)|当前位置坐标到其他已保存地点的距离变化监听器|
|[OnCurrentPositionChangedListener](#onCurrentPositionChangedListener)|当前位置坐标变化监听器|
|[OnReposeStatusChangedListener](#onReposeStatusChangedListener)|重定位状态变化监听器|
|[OnLoadMapStatusChangedListener](#onLoadMapStatusChangedListener)|加载地图过程中状态变化监听器|
|[OnDistanceToDestinationChangedListener](#onDistanceToDestinationChangedListener)|到目的地剩余导航距离变化监听器|

|模型|说明|
|-|-|
|[Position](#position)|位置坐标|
|[MapDataModel](#mapDataModel)|地图数据|
|[MapImage](#mapImage)|地图图片数据|

<br>

## 方法

### saveLocation()

用这个方法来给temi保存一个新地点。将temi带到你想要保存的地点，并给这个地点起个名字，系统将会自动提取当前的位置坐标并传入到保存地点的请求中。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |location|String|你要保存的地点名称|

- **返回值**

  |类型|说明|
  |-|-|
  |boolean|`true`（`false`）表示保存地点成功（失败）|

- **原型**

  ``` java
  boolean saveLocation(String location);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.36

---

### deleteLocation()

用这个方法来删除一个已保存的地点。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |location|String|你要删除的地点名称|

- **返回值**

  |类型|说明|
  |-|-|
  |boolean|`true`（`false`）表示删除地点成功（失败）|

- **原型**

  ``` java
  boolean deleteLocation(String location);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.44

---

### getLocations()

用这个方法来获取已保存的地点。

- **返回值**

  |类型|说明|
  |-|-|
  |List\<String\>|地点集合|

- **原型**

  ``` java
  List<String> getLocations();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.36

---

### goTo()

用这个方法来让 temi 前往一个已保存的地点。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |location|String|目的地点名称|
  |backwards|boolean|传入 `true` 让 temi 倒着前往目的地。默认值为 `false` 。最小支持版本为 0.10.80。|
  |noByPass|boolean|传入 `true` 将不允许在 go-to 过程中绕过障碍物。传入 `null` 将遵循系统中的设置 *设置 -> 导航*。最小支持版本为 0.10.80。|
  |speedLevel|[SpeedLevel](https://github.com/robotemi/sdk/wiki/Utils_chn#speedLevel)|此次 go-to 的最大运行速度。传入 `null` 将遵循系统中的设置的速度 *设置 -> 导航*。最小支持版本为 0.10.80。|

- **原型**

  ``` java
  void goTo(String location, boolean backwards, boolean noBypass, SpeedLevel speedLevel);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.36

---

### goToPosition()

用这个方法来让 temi 前往一个指定的位置坐标。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |position|[Position](#position)|目的位置坐标。在此方法中，忽略其 `tiltAngle` 属性。|
  |backwards|boolean|传入 `true` 让 temi 倒着前往目的地。默认值为 `false` 。最小支持版本为 0.10.80。|
  |noByPass|boolean|传入 `true` 将不允许在 go-to 过程中绕过障碍物。传入 `null` 将遵循系统中的设置 *设置 -> 导航*。最小支持版本为 0.10.80。|
  |speedLevel|[SpeedLevel](https://github.com/robotemi/sdk/wiki/Utils_chn#speedLevel)|此次 go-to 的最大运行速度。传入 `null` 将遵循系统中的设置的速度 *设置 -> 导航*。最小支持版本为 0.10.80。|

- **原型**

  ``` java
  void goToPosition(Position position, boolean backwards, boolean noBypass, SpeedLevel speedLevel);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.70

---

### getMapData()

用这个方法来获取地图数据。

~~**目前（0.10.70）该方法仅支持较小的地图，我们将在下一版本中支持较大的地图**。~~<br/>(**已在版本0.10.71中修复**)

0.10.74 中新增虚拟墙、导览路径、地点数据。

- **返回值**

  |类型|说明|
  |-|-|
  |[MapDataModel](#mapDataModel)|地图数据|

- **原型**

  ``` java
  MapDataModel getMapData();
  ```

- **所需权限**

  地图

- **最小支持版本**

  0.10.70

- **注意**

  这个方法是耗时操作，建议在非主线程中使用。可参考[示例代码](https://github.com/robotemi/sdk/blob/master/sample/src/main/java/com/robotemi/sdk/sample/MapActivity.kt)。

---

### repose()

用这个方法来让 temi 在丢失自己位置（例如由被抬起、拖动等造成）后进行重定位。

- **原型**

  ``` java
  void repose();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.72

---

### getMapList()

用这个方法来获取已备份的地图列表。

- **返回值**

  |类型|说明|
  |-|-|
  |List<[MapModel](#mapModel)>|地图列表|

- **原型**

  ``` java
  List<MapModel> getMapList();
  ```

- **所需权限**

  地图

- **最小支持版本**

  0.10.74

---

### loadMap()

用这个方法来加载地图。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |mapId|String|地图 ID, 从[MapModel](#mapmodel)中读取|

- **原型**

  ``` java
  void loadMap(String mapId);
  ```

- **所需权限**

  地图

- **最小支持版本**

  0.10.74

---

### loadMap() <a name="loadMapWithPosition">

用这个方法来在指定的位置坐标上通过地图 ID 来加载地图。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |mapId|String|地图 ID, 从[MapModel](#mapmodel)中读取|
  |reposeRequired|boolean|地图加载完成后是否需要做重定位|
  |position|[Position](#position)|加载地图时的当前位置坐标，注意这里的位置坐标是将要加载的地图中的位置坐标|

- **原型**

  ``` java
  void loadMap(String mapId, boolean reposeRequired, Position position);
  ```

- **所需权限**

  Map

- **最小支持版本**

  0.10.76

<br>

## 接口

### OnLocationsUpdatedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以获取每次地点更新后的地点列表。

#### 原型

``` java
package com.robotemi.sdk.listeners;

interface OnLocationsUpdatedListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |locations|List\<String\>|所有已保存的地点集合|

- **原型**

  ``` java
  abstract void onLocationsUpdated(List<String> locations)
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnLocationsUpdatedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnLocationsUpdatedListener(OnLocationsUpdatedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnLocationsUpdatedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnLocationsUpdatedListener(OnLocationsUpdatedListener listener);
  ```

- **最小支持版本**

  0.10.36

---

### OnGoToLocationStatusChangedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以获取 go to 地点过程中的状态信息。

#### 原型

``` java
package com.robotemi.sdk.listeners;

interface OnGoToLocationStatusChangedListener {}
```

#### 静态常量

|常量|类型|值|说明|
|-|-|-|-|
|START|String|"start"|导航开始|
|CALCULATING|String|"calculating"|正在规划前往目的地的路线 |
|GOING|String|"going"|路线规划完成并正在前往目的地点|
|COMPLETE|String|"complete"|到达目的地点 |
|ABORT|String|"abort"|导航终止|
|REPOSING|String|"reposing"|导航过程中的重定位|

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |location|String|目的地点|
  |status|String|导航状态|
  |descriptionId|int|状态描述的数字代码|
  |description|String|状态描述，一般用于描述障碍物信息|

- **原型**

  ``` java
  void onGoToLocationStatusChanged(String location, String status, int descriptionId, String description);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnGoToLocationStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnGoToLocationStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener);
  ```

- **最小支持版本**

  0.10.36

---

### OnDistanceToLocationChangedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以获取当前位置距离其他已保存地点的直线距离。

#### 原型

``` java
package com.robotemi.sdk.navigation.listener;

interface OnDistanceToLocationChangedListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |distances|Map\<String, Float\>|`key` 为 `String` 类型的地点名，`value` 为 `Float` 类型的距离的键值对集合。|

- **原型**

  ``` java
  void onDistanceToLocationChanged(Map<String, Float> distances);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnDistanceToLocationChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnDistanceToLocationChangedListener(OnDistanceToLocationChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnDistanceToLocationChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnDistanceToLocationChangedListener(OnDistanceToLocationChangedListener listener);
  ```

- **最小支持版本**

  0.10.70

---

### OnCurrentPositionChangedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以获取当前位置坐标信息。

#### 原型

``` java
package com.robotemi.sdk.navigation.listener;

interface OnCurrentPositionChangedListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |position|[Position](#position)|当前位置坐标信息|

- **原型**

  ``` java
  void onCurrentPositionChanged(Position position);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnCurrentPositionChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnCurrentPositionChangedListener(OnCurrentPositionChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnCurrentPositionChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnCurrentPositionChangedListener(OnCurrentPositionChangedListener listener);
  ```

- **最小支持版本**

  0.10.70

---

### OnReposeStatusChangedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以监听重定位时的状态变化。

#### 原型

``` java
package com.robotemi.sdk.navigation.listener;

interface OnReposeStatusChangedListener {}
```

#### 静态常量

这里的常量均为重定位状态。

|常量|类型|值|说明|
|-|-|-|-|
|IDLE|int|0|空闲|
|REPOSE_REQUIRED|int|1|准备重定位|
|REPOSING_START|int|2|重定位开始|
|REPOSING_GOING|int|3|重定位进行中|
|REPOSING_COMPLETE|int|4|完成重定位|
|REPOSING_OBSTACLE_DETECTED|int|5|检测到障碍物|
|REPOSING_ABORT|int|6|重定位中断|

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |status|int|重定位状态|
  |description|String|状态描述|

- **原型**

  ``` java
  void onReposeStatusChanged(int status, String description);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnReposeStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnReposeStatusChangedListener(OnReposeStatusChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnReposeStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnReposeStatusChangedListener(OnReposeStatusChangedListener listener);
  ```

- **最小支持版本**

  0.10.72

---

### OnLoadMapStatusChangedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以监听加载地图过程中的状态变化。

#### 原型

``` java
package com.robotemi.sdk.map;

interface OnLoadMapStatusChangedListener {}
```

#### 静态常量

这里的常量均为地图加载的状态。

|常量|类型|值|说明|
|-|-|-|-|
|COMPLETE|int|0|完成|
|START|int|1|开始|
|ERROR_UNKNOWN|int|1000|未知错误|
|ERROR_ABORT_FROM_ROBOX|int|2000|Robox 中断加载|
|ERROR_ABORT_ON_NOT_CHARGING|int|2001|未在充电桩上加载|
|ERROR_ABORT_BUSY|int|2002|正在执行其他不可打断的任务|
|ERROR_ABORT_ON_TIMEOUT|int|3000|加载超时|
|ERROR_PB_STREAM_FILE_INVALID|int|4000|地图文件不可用|
|ERROR_GET_MAP_DATA|int|5000|从远端获取地图数据出错|

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |status|int|加载状态|

- **原型**

  ``` java
  void onLoadMapStatusChanged(int status);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnLoadMapStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnLoadMapStatusChangedListener(OnLoadMapStatusChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnLoadMapStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnLoadMapStatusChangedListener(OnLoadMapStatusChangedListener listener);
  ```

- **最小支持版本**

  0.10.74

---

### OnDistanceToDestinationChangedListener

在你的上下文中实现这个监听器接口，并重写接口中的方法以获取当距离目的地的剩余导航路径。

#### 原型

``` java
package com.robotemi.sdk.navigation.listener;

interface OnDistanceToDestinationChangedListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |location|String|目的地的地点名称|
  |distance|float|到目的地的距离|

- **原型**

  ``` java
  void onDistanceToDestinationChanged(location: String, distance: Float);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnDistanceToDestinationChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnDistanceToDestinationChangedListener(OnDistanceToDestinationChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnDistanceToDestinationChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnDistanceToDestinationChangedListener(OnDistanceToDestinationChangedListener listener);
  ```

- **最小支持版本**

  0.10.80

<br>

## 模型

### Position

用于存放位置地点信息。

#### 原型

``` java
package com.robotemi.sdk.navigation.model;

class Position {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|x|float|位置坐标 x|
|y|float|位置坐标 y|
|yaw|float|-|
|tiltAngle|int|头部倾斜角度|

---

### MapDataModel

用于存放地图数据。

#### 原型

``` java
package com.robotemi.sdk.map;

class MapDataModel {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|mapImage|[MapImage](#mapImage)|地图图片数据|
|mapId|String|地图数据唯一标识，服务于算法引擎，不等同于[MapModel](#mapModel) 的 id, 后者用于标识地图备份|
|mapInfo|[MapInfo](#mapInfo)|地图信息|
|virtualWalls|List<[Layer](#layer)>|虚拟墙图层集|
|greenPaths|List<[Layer](#layer)>|导航路径图层集|
|locations|List<[Layer](#layer)>|地点图层集|

### MapImage

用于存放地图的图片数据。

#### 原型

``` java
package com.robotemi.sdk.map;

class MapImage {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|typeId|String|-|
|rows|int|地图数据矩阵的行数|
|cols|int|地图数据矩阵的列数|
|dt|String|-|
|data|List\<Integer\>|地图数据矩阵转换成的一维数组|

### MapInfo

用于存放地图信息数据。

#### 原型

``` java
package com.robotemi.sdk.map;

class MapInfo {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|height|int|高|
|width|int|宽|
|originX|float|原点 x 坐标|
|originY|float|原点 y 坐标|
|resolution|float|分辨率|

### Layer

用于存放地图图层数据。

#### 原型

``` java
package com.robotemi.sdk.map;

class Layer {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|layerCreationUTC|int|图层创建时间戳|
|layerCategory|int|[图层类别](#layerCategory)|
|layerId|String|图层唯一标识|
|layerThickness|float|图层厚度|
|layerStatus|int|[图层状态](#layerStatus)|
|layerPoses|List<[LayerPose](#layerPose)>|图层坐标集|

### LayerPose

用于存放构成地图图层的坐标数据。

#### 原型

``` java
package com.robotemi.sdk.map;

class LayerPose {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|x|float|x 坐标|
|y|float|y 坐标|
|theta|float|-|

### MapDataModelKt

#### 原型

``` java
package com.robotemi.sdk.map;

class MapDataModelKt {}
```

#### 静态常量

##### 图层类别 <a name="layerCategory" />

|常量|类型|值|说明|
|-|-|-|-|
|GREEN_PATH|int|0|导航路径|
|VIRTUAL_WALL|int|3|虚拟墙|
|LOCATION|int|4|地点|

##### 图层状态 <a name="layerStatus" />

|常量|类型|值|说明|
|-|-|-|-|
|STATUS_CURRENT|int|0|-|
|STATUS_UPDATE|int|1|-|
|STATUS_ADD_POSE|int|2|-|
|STATUS_DELETE|int|3|-|

### MapModel

用于存放已备份地图列表中的地图信息。

#### 原型

``` java
package com.robotemi.sdk.map;

class MapModel {}
```

#### 属性

|属性|类型|说明|
|-|-|-|
|id|String|地图存储ID，对应于地图备份，可用于加载地图|
|name|String|地图名称|
