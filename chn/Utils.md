## Overview
In this page we will outline all the SDK util methods

***

## Methods
The following utility methods are provided in the SDK
1. To get the temi **Serial Number** use the [getSerialNumber()](https://github.com/robotemi/sdk/wiki/Utils#get-serial-number) method.
2. To get information on temi's **Battery** use the [getBatteryData()](https://github.com/robotemi/sdk/wiki/Utils#get-battery-data) method.
3. To show and hide temi's **top bar** use [showTopBar()](https://github.com/robotemi/sdk/wiki/Utils#show-top-bar) and [hideTopBar()](https://github.com/robotemi/sdk/wiki/Utils#hide-top-bar) methods.

<dl>
<table><tr><td width=10%>
<h3 id="getSerialNumber">◆&nbsp;</span>Get Serial Number</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.getSerialNumber</td>
<td>(</td>
<td>)</td>
</td>
<td><span>String</span>  </td>
</tr>
</tbody></table>
<p>Use this method to fetch temi's serial number. This method can be used if you need to use a unique identifier for your temi.</p>
<dt>Returns</dt><dd><li>String</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to getSerialNumber()</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="getBatteryData">◆&nbsp;</span>Get Battery Data</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.getBatteryData</td>
<td>(</td>
<td>)</td>
</td>
<td><span><a href="https://github.com/robotemi/sdk/wiki/Utils#battery-data">BatteryData</a></span>  </td>
</tr>
</tbody></table>
<p>Use this method to manually request information on temi's battery. This information includes: Battery percentage and charging status.</p>
<dt>Returns</dt><dd><li><a href="https://github.com/robotemi/sdk/wiki/Utils#battery-data">BatteryData</a></li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to getBatteryData()</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="showTopBar">◆&nbsp;</span>Show Top Bar</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.showTopBar</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>Use this method to manually request to show temi's top bar</p>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to showTopBar()</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="hideTopBar">◆&nbsp;</span>Hide Top Bar</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.hideTopBar</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>Use this method to manually request to hide temi's top bar</p>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to hideTopBar()</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>
</dl>


## Models
Below are the list of models used in the methods above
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
<p>Object used to hold information regarding temi's battery</p>
<dt>Attributes</dt><dd>
  <table>
    <tr><td>level</td><td>int</td><td>Battery level in percentage 1-100%</td></tr>
<tr><td>isCharging</td><td>boolean</td><td>true if temi is charging else false</td></tr>
</table>
  </dd></td></tr></table></dl>