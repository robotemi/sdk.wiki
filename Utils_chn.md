## 概要
在这一页，我们将会概述SDK中所有的Util方法。

***

## 方法
在SDK中提供了一下这些实用的方法。
1. 用 [getSerialNumber()](https://github.com/robotemi/sdk/wiki/Utils_chn#get-serial-number) 方法来获取temi的 **序列号** 。
2. 用 [getBatteryData()](https://github.com/robotemi/sdk/wiki/Utils_chn#get-battery-data) 方法来获取temi的 **电池** 信息
3. 用 [showTopBar()](https://github.com/robotemi/sdk/wiki/Utils_chn#show-top-bar) 和 [hideTopBar()](https://github.com/robotemi/sdk/wiki/Utils_chn#hide-top-bar) 方法来显示和隐藏temi的顶部栏 **Tob Bar** 。

<dl>
<table><tr><td width=10%>
<h3 id="getSerialNumber">◆&nbsp;</span>获取序列号</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.getSerialNumber</td>
<td>(</td>
<td>)</td>
</td>
<td><span>String</span>  </td>
</tr>
</tbody></table>
<p>用这个方法来获取temi的序列号。如果需要用一个唯一编号来标识你的temi，那么可以使用这个方法。</p>
<dt>返回值</dt><dd><li>String</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>获取序列号失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="getBatteryData">◆&nbsp;</span>获取电池数据</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.getBatteryData</td>
<td>(</td>
<td>)</td>
</td>
<td><span><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#battery-data">BatteryData</a></span>  </td>
</tr>
</tbody></table>
<p>用这个方法可以请求获取temi的电池相关信息，信息包括剩余电量的百分比以及充电状态。</p>
<dt>返回值</dt><dd><li><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#battery-data">BatteryData</a></li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>获取电池数据失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="showTopBar">◆&nbsp;</span>显示顶部栏</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.showTopBar</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>用这个方法来显示Launcher中的顶部栏 Top Bar。</p>
<dt>返回值</dt><dd><li>无返回值</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>显示顶部栏失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="hideTopBar">◆&nbsp;</span>隐藏顶部栏</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.hideTopBar</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>用这个方法可以隐藏Launcher的顶部栏 Top Bar。</p><dt>返回值</dt><dd><li>无返回值</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>隐藏顶部栏失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>
</dl>


## 模型
以下是上述方法中用到的数据模型。
<dl>
<table><tr><td>
<h3 id="batteryData">◆&nbsp;Battery Data</h3>
<table>
 <tr>
          <td>com.robotemi.sdk.BatteryData</td>
<td>create</td>
          <td>(</td>
          <td>int&nbsp;</td>
          <td><em>level</em></td>
<tr>
<td colspan=3>          <td>boolean&nbsp;</td>
          <td><em>isCharging</em></td>
<tr><td colspan=2></td><td>)</td> <td colspan=2></td>    </tr>
  </tr>
</table>
<p>用于保存temi电池相关信息的对象。</p>
<dt>属性</dt><dd>
  <table>
    <tr><td>level</td><td>int</td><td>电池电量的百分比（1 ~ 100）%</td></tr>
<tr><td>isCharging</td><td>boolean</td><td>如果temi正在充电其值为true否则为false</td></tr>
</table>
  </dd></td></tr></table></dl>
