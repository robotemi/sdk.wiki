# 导航

关于位置地点，主要有两个部分。第一个是地点位置管理，第二个是地点位置导航。 SDK提供了允许开发者同时处理两个部分的一些方法接口。地点位置管理部分可以让你通过保存、删除、获取以及监听地点列表变化来管理控制地点；而地点位置导航则可以让temi前往到其中的某一个地点并监听导航过程中的状态信息变化。

<br>

## API 概览

|返回值|方法|说明|
|-|-|-|
|boolean|[saveLocation(String location)](#saveLocation)|保存地点|
|boolean|[deleteLocation(String location)](#deleteLocation)|删除地点|
|List\<String\>|[getLocations()](#getLocations)|获取所有已保存的地点|
|void|[goTo(String location)](#goTo)|让 temi 前往某个指定地点|
|void|[goToPosition(Position position)](#goToPosition)|让 temi 前往某个位置（坐标）|
|[MapDataModel](#mapDataModel)|[getMapData()](#getMapData)|获取地图数据|
|void|[repose()](#repose)|重定位|

|接口|说明|
|-|-|
|[OnLocationsUpdatedListener](#onLocationsUpdatedListener)|地点变化监听器|
|[OnGoToLocationStatusChangedListener](#onGoToLocationStatusChangedListener)|go to 地点（位置坐标）时的状态变化监听器|
|[OnDistanceToLocationChangedListener](#onDistanceToLocationChangedListener)|当前位置坐标到其他已保存地点的距离变化监听器|
|[OnCurrentPositionChangedListener](#onCurrentPositionChangedListener)|当前位置坐标变化监听器|
|[OnReposeStatusChangedListener](#onReposeStatusChangedListener)|重定位状态变化监听器|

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

- **原型**

  ``` java
  void goTo(String location);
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

- **原型**

  ``` java
  void goToPosition(Position position);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.70

---

### getMapData()

用这个方法来获取地图数据。

~~**目前（0.10.70）该方法仅支持较小的地图，我们将在下一版本中支持较大的地图**。~~<br/>(**已在版本0.10.71中修复**)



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
  |description|int|状态描述|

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
|tiltAngle|Int|头部倾斜角度|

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
