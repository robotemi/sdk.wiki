# 语音

temi 的语音流由四个主要部分组成：唤醒、自动语音识别（ASR）、自然语言处理（NLP）和文本到语音的转换（TTS）。

<br>

## API 概览

|返回值|方法|说明|
|-|-|-|
|void|[speak(TtsRequest ttsRequest)](#speak)|语音播报文本（TTS）|
|void|[cancelAllTtsRequests()](#cancelAllTtsRequests)|取消 TTS 播报|
|void|[wakeup()](#wakeup)|唤醒 temi|
|String|[getWakeupWord()](#getWakeupWord)|获取当前唤醒词|
|void|[askQuestion(String question)](#askQuestion)|让 temi 主动说话，并等待用户回答|
|void|[finishConversation()](#finishConversation)|结束一个对话|
|void|[startDefaultNlu(String text)](#startDefaultNlu)|触发系统默认的自然语言理解（NLU）|

|接口|说明|
|-|-|
|[TtsListener](#ttsListener)|TTS 播报状态监听器|
|[WakeupWordListener](#wakeupWordListener)|唤醒监听器|
|[AsrListener](#asrListener)|语音识别（ASR）监听器|
|[ConversationViewAttachesListener](#conversationViewAttachesListener)|对话视图监听器|
|[OnConversationStatusChangedListener](#onConversationStatusChangedListener)|对话层状态、文本内容变化监听器|
|[OnTtsVisualizerWaveFormDataChangedListener](#onTtsVisualizerWaveFormDataChangedListener)|TTS 音频可视化 wave form 数据变化监听器|
|[OnTtsVisualizerFftDataChangedListener](#onTtsVisualizerFftDataChangedListener)|TTS 音频可视化 fft 数据变化监听器|

|模型|说明|
|-|-|
|[TtsRequest](#ttsRequest)|TTS 请求对象|

<br>

## 方法

### speak()

用这个方法来语音播报一段文本。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |ttsRequest|[TtsRequest](#ttsRequest)|TTS 请求对象，包含待播报文本内容|

- **原型**

  ``` java
  void speak(TtsRequest ttsRequest);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.36

---

### cancelAllTtsRequests()

用这个方法来停止当前的TTS播报并清空TTS请求队列。

- **原型**

  ``` java
  void cancelAllTtsRequests();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.36

---

### wakeup()

用这个方法来以编程方式触发temi的唤醒。

- **原型**

  ``` java
  void wakeup();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.49

---

### getWakeupWord()

用这个方法来获取 temi 的唤醒词。

- **返回值**

  |类型|说明|
  |-|-|
  |String|唤醒词|

- **原型**

  ``` java
  String getWakeupWord();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.49

---

### askQuestion()

用这个方法让 temi 主动向用户说话，并等待用户回答。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |question|String|待播报的内容|

- **原型**

  ``` java
  void askQuestion(String question);
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.63

- **推荐**

  可通过配合 [AsrListener](#asrListener) 来实现一个自定义的对话流，具体可参考 [Sample](https://github.com/robotemi/sdk/blob/master/sample/src/main/java/com/robotemi/sdk/sample/MainActivity.java#L627-L660) 的代码。

---

### finishConversation()

用这个方法以结束会话（关闭ASR收音等）。

- **原型**

  ``` java
  void finishConversation();
  ```

- **所需权限**

  无。

- **最小支持版本**

  0.10.63

---

### startDefaultNlu()

用这个方法来触发系统默认的自然语言理解（NLU）。如果希望能在技能中直接触发系统的技能比如天气或音乐，可直接将“今天天气”或“播放音乐”作为参数传入并调用此方法来实现。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |text|String|待处理的自然语言文本|

- **原型**

  ``` java
  void startDefaultNlu(String text);
  ```

- **所需权限**

  作为选中的Kiosk

- **最小支持版本**

  0.10.70

- **注意**

  这个接口每 5 秒内只能被调用一次。

<br>

## 接口

### TtsListener

让你的上下文实现这个监听器接口，并重写相关方法以获取TTS状态变化信息。

#### 原型

``` java
package com.robotemi.sdk;

interface Robot.TtsListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |ttsRequest|[TtsRequest](#ttsRequest)|TTS 请求对象，包含待播报文本内容及状态|

- **原型**

  ``` java
  void onTtsStatusChanged(TtsRequest ttsRequest);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|TtsListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addTtsListener(TtsListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|TtsListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeTtsListener(TtsListener listener);
  ```

- **最小支持版本**

  0.10.36

---

### WakeupWordListener

让你的上下文实现这个监听器接口，并重写相关方法以在用户触发唤醒词可获取到唤醒词的内容以及方向角度。

#### 原型

  ``` java
  package com.robotemi.sdk;

  interface Robot.WakeupWordListener {}
  ```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |wakeupWord|String|包含用于触发的唤醒词的字符串对象|
  |direction|int|<ul><li>0 - temi被正前方唤醒</li><li>90 - temi被左边唤醒</li><li>180 - temi被后方唤醒</li><li>270 - temi被右边唤醒</li></ul>|

- **原型**

  ``` java
  void onWakeupWord(String wakeupWord, int direction);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|WakeupWordListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addWakeupWordListener(WakeupWordListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|WakeupWordListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeWakeupWordListener(WakeupWordListener listener);
  ```

- **最小支持版本**

  0.10.36

---

### AsrListener

让你的上下文实现这个监听器接口，并重写相关方法以获取ASR结果。

#### 原型

``` java
package com.robotemi.sdk;

interface Robot.AsrListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |asrResult|String|temi被唤醒后收听到的语音转成文字内容之后的字符串对象。|

- **原型**

  ``` java
  void onAsrResult(String asrResult);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|AsrListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addAsrListener(AsrListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|AsrListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeAsrListener(AsrListener listener);
  ```

- **最小支持版本**

  0.10.53

---

### ConversationViewAttachesListener

让你的上下文实现这个监听器接口，并重写相关方法以监听会话视图是否出现。

#### 原型

``` java
package com.robotemi.sdk;

interface Robot.ConversationViewAttachesListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |isAttached|boolean|`true`（`false`）表示会话视图已出现（消失）|

- **原型**

  ``` java
  void onConversationAttaches(boolean isAttached);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|ConversationViewAttachesListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addConversationViewAttachesListenerListener(ConversationViewAttachesListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|ConversationViewAttachesListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeConversationViewAttachesListenerListener(ConversationViewAttachesListener listener);
  ```

- **最小支持版本**

  0.10.36

---

### OnConversationStatusChangedListener

让你的上下文实现这个监听器接口，并重写相关方法以监听会话层状态已经文本内容变化。

**注意：** 只有是作为选中的 Kiosk（商店模式）应用并且在 AndroidManifest.xml 文件中声明了[覆盖原有会话层用户交互界面](#overrideConversationLayer)才能收到相关回调数据。

#### 原型

``` java
package com.robotemi.sdk.listeners;

interface OnConversationStatusChangedListener {}
```

#### 静态常量

这里的常量均为对话层状态。

|常量|类型|值|说明|
|-|-|-|-|
|IDLE|int|0|空闲，无交互|
|LISTENING|int|1|收音中|
|THINKING|int|2|自然语言处理中|
|SPEAKING|int|3|TTS 播报中|

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |status|int|会话层状态|
  |text|String|会话层文本内容|

- **原型**

  ``` java
  void onConversationStatusChanged(int status, String text);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnConversationStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnConversationStatusChangedListener(OnConversationStatusChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnConversationStatusChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnConversationStatusChangedListener(OnConversationStatusChangedListener listener);
  ```

- **最小支持版本**

  0.10.72

---

### OnTtsVisualizerWaveFormDataChangedListener

让你的上下文实现这个监听器接口，并重写相关方法以监听 TTS 音频可视化 Wave form 的数据变化。

#### 原型

``` java
package com.robotemi.sdk.listeners;

interface OnTtsVisualizerWaveFormDataChangedListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |waveForm|byte[]|Wave form 数据|

- **原型**

  ``` java
  void onTtsVisualizerWaveFormDataChanged(byte[] waveForm);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnTtsVisualizerWaveFormDataChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnTtsVisualizerWaveFormDataChangedListener(OnTtsVisualizerWaveFormDataChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnTtsVisualizerWaveFormDataChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnTtsVisualizerWaveFormDataChangedListener(OnTtsVisualizerWaveFormDataChangedListener listener);
  ```

- **最小支持版本**

  0.10.72

---

### OnTtsVisualizerFftDataChangedListener

让你的上下文实现这个监听器接口，并重写相关方法以监听 TTS 音频可视化 ftt 的数据变化。

#### 原型

``` java
package com.robotemi.sdk.listeners;

interface OnTtsVisualizerFftDataChangedListener {}
```

#### 抽象方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |fft|byte[]|fft 数据|

- **原型**

  ``` java
  void OnTtsVisualizerFftDataChangedListener(byte[] fft);
  ```

#### 添加监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnTtsVisualizerFftDataChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void addOnTtsVisualizerFftDataChangedListener(OnTtsVisualizerFftDataChangedListener listener);
  ```

#### 移除监听器的方法

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |listener|OnTtsVisualizerFftDataChangedListener|实现了这个接口的类的实例|

- **原型**

  ``` java
  void removeOnTtsVisualizerFftDataChangedListener(OnTtsVisualizerFftDataChangedListener listener);
  ```

- **最小支持版本**

  0.10.72

<br>

## 模型

### TtsRequest

传递给temi的TTS请求对象，其中包含要temi播报的内容信息以及播报的状态信息。

#### 原型

``` java
package com.robotemi.sdk;

class TtsRequest {}
```

#### 子类

- **Status** <a name="ttsRequestStatus" />

  - **目前在用状态** <a name="currentStatus" />

    |状态|说明|
    |-|-|
    |STARTED|TTS 播报开始|
    |COMPLETED|TTS 播报完成|
    |ERROR| TTS 播报错误|
    |NOT_ALLOWED|TTS 播报不被允许|

  - **原型**

    ``` java
    enum Status {
        PENDING,
        PROCESSING,
        STARTED,
        COMPLETED,
        ERROR,
        NOT_ALLOWED;
    }
    ```

#### 属性

|属性|类型|说明|
|-|-|-|
|id|[UUID](https://developer.android.com/reference/java/util/UUID)|标识每一个TTS请求的唯一编号|
|speech|String|播报的文本内容|
|packageName|String|技能的包名，以便temi知道是哪个应用发出的请求|
|status|[Status](#ttsRequestStatus)|TTS 请求的状态|
|isShowOnConversationLayer|boolean|temi 播报 TTS 时是否显示对话视图|

#### 静态方法

创建一个 TtsRequest 对象传入 [speak(TtsRequest ttsRequest)](#speak) 方法以播报 TTS。

- **参数**

  |参数|类型|说明|
  |-|-|-|
  |speech|String|待播报文本内容|
  |isShowOnConversationLayer|boolean|传入 `true`（`false`）表示在播报 TTS 时显示（不显示）对话视图|

- **返回值**

  |类型|说明|
  |-|-|
  |[TtsRequest](#ttsRequest)|创建的 TTS 请求对象|

- **原型**

  ``` java
  static TtsRequest create(String speech, boolean isShowOnConversationLayer);
  ```

<br>

## 覆盖原有语音流 <a name="overrideVoiceFlow" />

### 覆盖自然语言处理（NLP） <a name="overrideNlu" />

#### 实现步骤

- 在 AndroidManifest.xml 清单文件中的 `<application>` 元素下添加如下元数据 `<meta-data>`：

  ``` java
  <!-- 必须是 Kiosk 技能 -->
  <meta-data android:name="@string/metadata_kiosk" android:value="true" />

  <meta-data android:name="@string/metadata_override_nlu" android:value="true" />
  ```

- [监听 ASR](#asrListener) 并在回调方法中接入你自己的 NLP 服务。

- 在 Launcher 的 *设置 > 应用 > 商店模式 > 选中你的技能*。或者通过方法 [`Robot.getInstance().requestToBeKioskApp()`](https://github.com/robotemi/sdk/wiki/kiosk-mode_chn#requestToBeKioskApp) 请求成为选中的 Kiosk（商店模式）技能应用。

#### 所需权限

作为选中的Kiosk

#### 最小支持版本

  0.10.63

---

### 覆盖语音识别（ASR）<a name="overrideAsr" />

#### 实现步骤

- 在 AndroidManifest.xml 清单文件中的 `<application>` 元素下添加如下元数据 `<meta-data>`：

  ``` java
  <!-- 必须是 Kiosk 技能 -->
  <meta-data android:name="@string/metadata_kiosk" android:value="true" />

  <meta-data android:name="@string/metadata_override_stt" android:value="true" />
  ```

- [监听唤醒事件](#wakeupWordListener) 并在回调方法中接入你自己的 ASR 服务。

- 在 Launcher 的 *设置 > 应用 > 商店模式 > 选中你的技能*。或者通过方法 [`Robot.getInstance().requestToBeKioskApp()`](https://github.com/robotemi/sdk/wiki/kiosk-mode_chn#requestToBeKioskApp) 请求成为选中的 Kiosk（商店模式）技能应用。

#### 所需权限

作为选中的Kiosk

#### 最小支持版本

  0.10.70

---

### 覆盖语音对话层用户交互界面 <a name="overrideConversationLayer" />

#### 实现步骤

- 在 AndroidManifest.xml 清单文件中的 `<application>` 元素下添加如下元数据 `<meta-data>`：

  ``` java
  <!-- 必须是 Kiosk 技能 -->
  <meta-data android:name="@string/metadata_kiosk" android:value="true" />

  <meta-data android:name="@string/metadata_override_conversation_layer" android:value="true" />
  ```

- [监听对话层状态、文本变化](#onConversationStatusChangedListener) 并在回调方法中处理相关数据并绘制对应的用户交互界面。

- 在 Launcher 的 *设置 > 应用 > 商店模式 > 选中你的技能*。或者通过方法 [`Robot.getInstance().requestToBeKioskApp()`](https://github.com/robotemi/sdk/wiki/kiosk-mode_chn#requestToBeKioskApp) 请求成为选中的 Kiosk（商店模式）技能应用。

#### 所需权限

作为选中的Kiosk

#### 最小支持版本

  0.10.72
