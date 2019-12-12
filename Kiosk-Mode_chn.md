## 概述
Kiosk mode是给你的temi技能的一种配置，它允许你设置你的屏保窗口显示你的temi技能界面而不是默认的屏保界面。从某种意义上说，这会把你的技能配置成会在开机启动后显示的主页技能。

## 集成
要将技能配置为Kiosk技能，你必须执行以下步骤：
1. 打开 `AndroidManifest.xml` 。

2. 在 **application** 标签下粘贴以下代码：

    ``` xml
      <meta-data
            android:name="com.robotemi.sdk.metadata.KIOSK"
            android:value="TRUE" />
    ```
3. 编译并运行你的技能。
4. 尽管现在你可看到这个技能跑起来了，但仍不能将它设置为Kisok技能，这时候前往到设置菜单。因为你的temi已经有一个Kiosk技能了，所以这时你应该可以在设置中看到一个名为“商店模式”的新选项。在这个技能被Launcher设置成默认技能之前，“商店模式”会一直保持关闭状态。
5. 单击商店模式选项并打开商店模式界面，然后在界面的右上角打开商店模式。
6. 从Kiosk mode配置可用的技能列表中选择你的技能。如果列表中只有一个可用技能，那么在商店模式打开时会自动为你选中它。

## Kiosk模式的功能
这里有许多只有Kiosk模式技能才能使用的功能。
<dl>
<h2 id="toggleWakeup">◆&nbsp;</span>开启或禁用唤醒</h2>
<div class="memitem">
<div class="memproto">
<table class="mlabels">
  <tbody><tr>
  <td class="mlabels-left">
      <table class="memname">
        <tbody><tr>
          <td class="memname">com.robotemi.sdk.<a href="https://github.com/robotemi/sdk/wiki/Robot-API_chn">Robot</a>.toggleWakeup</td>
          <td>(</td>
          <td class="paramtype">boolean&nbsp;</td>
          <td class="paramname"><em>disable</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
        </tr>
      </tbody></table>
  </td>
  <td class="mlabels-right">
<span class="mlabels"><span class="mlabel">void</span></span>  </td>
  </tr>
</tbody></table>
</div><div class="memdoc">
<p>在Kiosk模式下你可以根据自己的喜好选择开启或者禁用唤醒。</p>
<dl class="params"><dt>参数</dt><dd>
  <table class="params">
    <tbody><tr><td class="paramname">disable</td><td>如果要禁用唤醒则设置成true，否则设置成false。 </td></tr></tbody></table>
  </dd>
</dl>
<dl class="section return"><dt>返回值</dt><dd>无返回值。 </dd></dl>
<dl class="exception"><dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>唤醒只能在Kiosk模式下才能进行开启或禁用。</td></tr>
  </tbody></table>
  </dd>
</dl>
<dl class="section note"><dt>注意</dt><dd><ul>
<li>
确保你在AndroidManifest.xml中配置了Kiosk模式。 </li>
<li>
确保你在设置中打开了商店模式，并选择了你的技能作为Kiosk技能。 </li>
<li>
注意待传参数的意义。 </li>
</ul>
</ul>
</dd></dl>

</div>
</div>
<hr>
<h2 id="toggleBillboard">◆&nbsp;</span>显示或隐藏在执行goTo过程中的大字</h2>
<div class="memitem">
<div class="memproto">
<table class="mlabels">
  <tbody><tr>
  <td class="mlabels-left">
      <table class="memname">
        <tbody><tr>
          <td class="memname">com.robotemi.sdk.<a class="el" href="https://github.com/robotemi/sdk/wiki/Robot-API_chn">Robot</a>.toggleNavigationBillboard</td>
          <td>(</td>
          <td class="paramtype">boolean&nbsp;</td>
          <td class="paramname"><em>hide</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
        </tr>
      </tbody></table>
  </td>
  <td class="mlabels-right">
<span class="mlabels"><span class="mlabel">void</span></span>  </td>
  </tr>
</tbody></table>
</div><div class="memdoc">
<p>在Kiosk模式下，你可以选择在执行goTo命令时切换大字提示（正在前往xxx地点）的可见性。</p>
<dl class="params"><dt>参数</dt><dd>
  <table class="params">
    <tbody><tr><td class="paramname">hide</td><td>设置为true时可以隐藏大字，设置为false时则显示大字。 </td></tr></tbody></table>
  </dd>
</dl>
<dl class="section return"><dt>返回值</dt><dd>无返回值。 </dd></dl>
<dl class="exception"><dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>只能在Kiosk模式下切换可见性。</td></tr>
  </tbody></table>
  </dd>
<dl class="section note"><dt>注意</dt><dd><ul>
<li>
确保你在AndroidManifest.xml中配置了Kiosk模式。 </li>
<li>
确保你在设置中打开了商店模式，并选择了你的技能作为Kiosk技能。 </li>
</ul>
</dd></dl>
</dl>
