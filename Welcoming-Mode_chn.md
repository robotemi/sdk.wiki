## 概要
欢迎模式是一个有趣的特性。在欢迎模式中，temi将：
- 不断地搜寻用户
- 在RGB相机框内1.5米的距离可以被识别
- 如果前方有1位以上的用户，则选择距离最近和在最中心的用户

如果Launcher处于没有用户交互和移动的状态一段时间后Launcher会返回桌面，这时temi将启动欢迎模式，并且你的技能可以通过此功能监听欢迎模式的状态事件，并根据这些事让temi做你想要它做的的事情。

**提示: 我们已经开发了一个可以满足大多数B2B需求的 [欢迎模式App](https://github.com/ROBOTEAM-HOME/temi-welcomingmode-b2b)，这个App可以为任何想用欢迎模式能力开发App的开发者提供一个比较好的参考。**

## 集成
要在你的技能中集成欢迎模式能力，那么需要完成以下步骤：
1. 首先你的技能必须是 [Kiosk 模式](https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn) 技能。请从 [这里](https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn) 学习如何配置 [Kiosk 模式](https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn) 技能。

2. 打开 `res\values\styles.xml` 配置文件。

3. 在 `AndroidManifest.xml` 中所使用的样式的 `<style name="AppTheme"></style>` 标签中添加一下代码：

   ``` xml
   <item name="android:windowIsTranslucent">true</item>
   ```

4. 回到temi并打开 设置 -> 通用设定 -> 打开欢迎模式开关。

5. 返回桌面。

6. 编译并运行的技能。

## 接口

### 监听器
<dl>
<table><tr><td>
<h3 id="addOnBeWithMeStatusChangedListener">◆&nbsp;</span>添加欢迎模式监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnWelcomingModeStatusChangedListener</td>
          <td>(</td>
          <td>OnWelcomingModeStatusChangedListener&nbsp;</td>
          <td><em>listener</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
        </tr>
      </tbody></table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>用这个方法添加可以监听欢迎模式状态变化的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onWelcomingModeStatusChanged(String status) 的 <a href="https://github.com/robotemi/sdk/wiki/Welcoming-Mode_chn#onBeWithMeStatusChangedListener">OnWelcomingModeStatusChangedListener</a> 对象，当欢迎模式状态发生变化时会回调这个方法，并回传状态信息。更多状态相关信息请点击上述链接查看。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>

<table><tr><td>
<h3 id="removeOnBeWithMeStatusChangedListener">◆&nbsp;</span>移除欢迎模式监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnWelcomingModeStatusChangedListener</td>
          <td>(</td>
          <td>OnWelcomingModeStatusChangedListener&nbsp;</td>
          <td><em>listener</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
        </tr>
      </tbody></table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>用这个方法来移除一个指定的欢迎模式状态变化监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已注册监听器列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Welcoming-Mode_chn#onBeWithMeStatusChangedListener">OnWelcomingModeStatusChangedListener</a> 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
</td></tr></table>
</dd>
</dl>

## 模型

以下是欢迎模式相关方法中用到的模型。
<dl>
<table><tr><td>
<h3 id="onBeWithMeStatusChangedListener">◆&nbsp;欢迎模式状态变化监听器</h3>
<dt>接口</dt>
<table>
 <tr>
          <td>com.robotemi.sdk.listeners.OnWelcomingModeStatusChangedListener</td><td colspan=5>{</td>
<tr>
<td>void</td><td>onWelcomingModeStatusChanged</td>
          <td>(</td>
          <td>String</td>
          <td><em>status</em></td>
<td>)</td><tr><td></td><td colspan=5>}</td>
  </tr>
</table>
<p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取欢迎模式中最新的状态信息。欢迎模式中可能的状态为（括号中的值为返回的实际字符串值） :
<li>ACTIVE ("active") - 前方有人体被检测到</li>
<li>IDLE ("idle") - 检测到的目标丢失</li></p>
</td></tr></table></dd>
</dl>
