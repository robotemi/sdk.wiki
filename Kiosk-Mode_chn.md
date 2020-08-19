# 商店模式（Kiosk Mode）

Kiosk mode是给你的temi技能的一种配置，它允许你设置你的屏保窗口显示你的temi技能界面而不是默认的屏保界面。从某种意义上说，这会把你的技能配置成会在开机启动后显示的主页技能。

## 概述

|返回值|方法|说明|
|-|-|-|
|void|requestToBeKioskApp()|请求成为当前被选中的商店模式技能|
|boolean|isSelectedKioskApp()|检查技能是否为当前被选中的商店模式技能|

## 配置

要将技能配置为Kiosk技能，你必须执行以下步骤：

1. 打开 `AndroidManifest.xml` 。

2. 在 **application** 标签下粘贴以下代码：

    ``` xml
    <meta-data
        android:name="com.robotemi.sdk.metadata.KIOSK"
        android:value="true" />
    ```

3. 编译并运行你的技能。

4. 尽管现在你可看到这个技能跑起来了，但仍不能将它设置为Kisok技能，这时候前往到设置菜单。因为你的temi已经有一个Kiosk技能了，所以这时你应该可以在设置中看到一个名为“商店模式”的新选项。在这个技能被Launcher设置成默认技能之前，“商店模式”会一直保持关闭状态。

5. 单击商店模式选项并打开商店模式界面，然后在界面的右上角打开商店模式。

6. 从Kiosk mode配置可用的技能列表中选择你的技能。如果列表中只有一个可用技能，那么在商店模式打开时会自动为你选中它。

## 方法

### <span id="requestToBeKioskApp">requestToBeKioskApp()</span>

用这个方法来 **动态申请** 成为当前的商店模式技能，和请求权限类似，方法被调用后系统会弹出对话框，在用户点击“允许”按钮后便可成为当前的商店模式技能。

- **原型**

  ``` java
  void requestToBeKioskApp();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.70

---

### <span id="isSelectedKioskApp">isSelectedKioskApp()</span>

检查技能是否为当前选中的商店模式技能。

- **返回值**

  |类型|说明|
  |-|-|
  |boolean|true（false）表示该技能是（不是）当前选择的商店模式技能|

- **原型**

  ``` java
  boolean isSelectedKioskApp();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.70
