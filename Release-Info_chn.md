### 版本 0.10.70
|发布日期|Launcher 兼容最低版本|
|-|-|
|2020年7月31日|**待定**|

#### 新增

##### 方法

- [temi 权限机制（检查、请求权限）](https://github.com/robotemi/sdk/wiki/permissions_chn)
- [请求成为选中的商店模式技能](https://github.com/robotemi/sdk/wiki/kiosk-mode_chn#requestToBeKioskApp)
- [顶部移动状态徽章（开、关、获取其是否可用）]()
- [用户检测模式（开、关、获取其是否可用、指定检测范围）]()
- [自主返回（开、关、获取其是否可用）]()
- [设置、获取当前音量]()
- [设置、获取导航避障安全等级]()
- [设置、获取导航速度等级]()
- [开启、关闭人脸识别]()
- [获取、播放导览]()
- [前往某个坐标]()
- [获取地图数据]()
- [触发系统默认的自然语言理解]()
- [判断当前唤醒是否可用]()
- [覆盖原语音识别（ASR）]()

##### 接口

- [temi 权限请求结果回调](https://github.com/robotemi/sdk/wiki/permissions_chn#onRequestPermissionResultListener)
- [机器人当前距其他地点的距离变化监听器]()
- [当前机器人位置坐标变化监听器]()
- [导览播放的状态变化监听器]()
- [机器人是否被抬起监听器]()
- [用户检测模式的数据（距离、角度等）变化监听器]()
- [人脸识别监听器]()
- [temi SDK 错误信息回调]()

---

<dl>

  <table>
    <tr>
      <td colspan="2">
        <h3>版本 0.10.65</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2020年5月19日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>13365-chinaTencent</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <tr>
      <td>功能</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getLauncherVersion">获取 Launcher 版本</a><br />
        <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getRoboxVersion">获取 Robox 版本</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#addOnTelepresenceEventChangedListener">视频电话事件变化监听器</a> <br />
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>版本 0.10.63</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2020年4月8日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>13146-chinaTencent</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <tr>
      <td>功能</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#askQuestion">temi主动说话并等待用户回应</a><br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#finishConversation">结束会话（关闭ASR收音等）</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#addAsrListener">覆盖temi原有的语音流（NLP）</a> <br />
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>版本 0.10.6</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2020年1月22日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>12668-chinaTencent</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <tr>
      <td>功能</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#hardButtonsDisabled">禁用（开启）硬件按钮</a><br />
      </td>
    </tr>
  </table>
  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>版本 0.10.53</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2019年12月10日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>11969-chinaTencent</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <tr>
      <td>功能</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Follow_chn#constraintBeWith">限制性跟随</a><br />
        <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#privacyMode">隐私模式开关</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#asrListener">ASR监听器</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onDetectionStateChangedListener">用户检测状态变化监听器</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#onPrivacyModeChangedListener">隐私模式状态变化监听器</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#addOnBatteryStatusChangedListener">电池状态变化监听器</a> <br />
      </td>
    </tr>
    <tr>
      <td>注意</td>
      <td>
        <li>从0.10.53版本开始在使用temi SDK上不区分中文版和英文版的Launcher，中英文版的机器可使用同一SDK，集成方式：<br />
          implementation 'com.robotemi:sdk:0.10.53'</li>
        <li>之前SDK版本中发布的欢迎模式监听器现在被替换成用户检测与用户交互监听器，目的是为了可以更灵活地进行开发以及获取更多temi状态机的反馈。</li>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>版本 0.10.49</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2019年11月14日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>11642-chinaTencent</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <tr>
      <td>功能</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#wakeup">唤醒</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#wakeword">获取唤醒词</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onUserInteractionChangedListener">用户交互事件变化监听器</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Follow_chn#onConstraintBeWithStatusChangedListener">限制性跟随状态变化监听器</a> <br />
      </td>
    </tr>
  </table>
  <hr>
  <table>
    <tr>
      <td colspan="2">
        <h3>0.10.44 版本</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2019年9月19日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>11167-chinaTencent </b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <td>功能</td>
    <td><a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn">Kiosk模式 </a> <br> <a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn#toggleWakeup">唤醒开关</a> <br> <a
        href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn#toggleBillboard">goTo大字显示开关 </a><br> <a href="https://github.com/robotemi/sdk/wiki/Locations_chn#delete-location">删除地点</a></td>
    <tr>
      <td>回调</td>
      <td>现在保存和删除地点有返回值提示操作成功或失败</td>
    </tr>

  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>0.10.43 版本</h3>
      </td>
    </tr>
    <tr>
      <td>发布日期</td>
      <td>2019年9月5日</td>
    </tr>
    <tr>
      <td>Launcher兼容最低版本</td>
      <td><b>10723-chinaTencent<b></td>
    </tr>
    <tr>
      <td colspan="2"><b>发布说明</b></td>
    </tr>
    <td>功能</td>
    <td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getBatteryData">获取电池信息</a> <br> <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getSerialNumber">获取机器人序列号</a> <br> <a
        href="https://github.com/robotemi/sdk/wiki/Movement_chn#stopMovement">停止移动</a></td>
  </table>
</dl>
