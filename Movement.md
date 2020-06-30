## Overview
Movement control or in the case of the SDK manual movement control, is essentially a set of methods used in temi's telepresence that allow the user to manually control temi's movement. These movements are explained in further details below.

## Applications
1. To manually move temi using the <b>joystick</b> functionalities use the method [skidJoy()](https://github.com/robotemi/sdk/wiki/Movement#skidJoy).
2. To <b>turn by</b> by a specific degree use the method [turnBy()](https://github.com/robotemi/sdk/wiki/Movement#turnBy).
3. To <b>tilt</b> temi's head to a specific angle use the method [tiltAngle()](https://github.com/robotemi/sdk/wiki/Movement#tiltAngle).
4. To <b>tilt</b> temi's head to by a specific degree use the method [tiltBy()](https://github.com/robotemi/sdk/wiki/Movement#tiltBy).
5. To <b>stop</b> all movement use the method [stopMovement()](https://github.com/robotemi/sdk/wiki/Movement#stopMovement).

***

## Methods
Below are the details regarding the movement methods you can use from SDK.
<dl>
<table><tr><td width=10%>
<h3 id="skidJoy">◆&nbsp;</span>Joystick</h3>
<table><tr>
  <td>
      <table>
<tr>
          <td>com.robotemi.sdk.Robot.skidJoy</td>
          <td>(</td>
          <td>float&nbsp;</td>
          <td><em>x</em></td>
        </tr>
<tr>
<td colspan=2></td>
          <td>float&nbsp;</td>
          <td><em>y</em></td>
        </tr>
        <tr>
          <td></td>
          <td colspan=3>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</table>

<p>Use this method to manually navigate temi on its' axis in a similat fashion to the way it's done in the video call</p>
<dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>x</td><td>float value of distance to cover on temi's x axis. The range of values is from 1-(-)1, where 1 is a complete step forward and -1 is complete step backwards on the axis.</td></tr>
<tr><td>y</td><td>float value of distance to cover on temi's y axis. The range of values is from 1-(-)1, where 1 is a complete step forward and -1 is complete step backwards on the axis.</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table>
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to skidJoy()</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>Notes</dt><dd><li>Use the graph below to better understand temi's axis.</li>
<li>It's best to use the values 1 and -1 as since values in between will not be noticeable to the untrained eye.</li>
<li>It's recommended to give a buffer of at least 500 milliseconds between each command for the best outcome.</li>
<li>Backwards speed is lower than forward's since there are less sensors and we want to reduce the risk of damage.</li>
</dd>

<dt>Examples</dt><dd><li>Forward - robot.skidJoy(1,0) for how long as you want it to move forward</li>
<li>Left - robot.skidJoy(0,1) until the robot is facing the direction you want it to move to and then send the
</dd>
<p><img src="https://github.com/robotemi/sdk/blob/master/images/Unknown.png"></p>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="turnBy">◆&nbsp;</span>Turn By</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.turnBy</td>
<td>(</td>
<td>int&nbsp;</td>
          <td><em>degrees</em></td>
<td>)</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>Use this method to manually turn temi's body by a certain degree.</p>
<dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>degrees</td><td>int value of the degrees you want to temi's body to turn.</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table>
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to start turnBy()</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>Notes</dt><dd><li>To turn <b>left</b> use positive degrees, to turn <b>right</b> use negative degrees</li>
</dd>
</td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="tiltAngle">◆&nbsp;</span>Tilt Angle</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.tiltAngle</td>
<td>(</td>
<td>int&nbsp;</td>
          <td><em>degrees</em></td>
<td>)</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>Use this method to manually tilt temi's head to a certain degree.</p>
<dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>degrees</td><td>int value of the degrees you want to temi's head to tilt to.</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table>
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to start tiltAngle()</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>Notes</dt><dd><li>Take into account that the tilt range is from <b>-25</b> degrees which means temi is looking all the way down until <b>+55</b> degrees which means it's looking all the way up.</li>
<li>0 degrees means temi is looking straight ahead</li>
</dd>
</td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="tiltBy">◆&nbsp;</span>Tilt By</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.tiltBy</td>
<td>(</td>
<td>int&nbsp;</td>
          <td><em>degrees</em></td>
<td>)</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>Use this method to manually tilt temi's head by a certain degree.</p>
<dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>degrees</td><td>int value of the amount of degrees you want to tilt by.</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to start tiltBy()</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>Notes</dt><dd><li>Take into account that the tilt range is from <b>-25</b> degrees which means temi is looking all the way down until <b>+55</b> degrees which means it's looking all the way up.</li>
<li>0 degrees means temi is looking straight ahead</li>
<li>It's recommended to use this method to make small tilt adjustments and not big ones, if you want temi to make bigger adjustments use <a href="https://github.com/robotemi/sdk/wiki/Movement#tiltAngle">tiltAngle()</a> instead.</li>
</dd>
</td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="stopMovent">◆&nbsp;</span>Stop Movement</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.stopMovement</td>
<td>(</td>
<td>)</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>Use this method to manually stop temi from moving.</p>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to start stopMovement()</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>Notes</dt><dd><li>Use this method to abort any of the actions taken by the methods above.</li>
<li>Use this method to stop <a href="https://github.com/robotemi/sdk/wiki/Locations#go-to-location">go to navigation</a> commands as well.</li>
</dd>
</td></tr></table>
</dl>

***

## Listeners
Below are the details regarding how to listen for movement changes.
<dl>
<table><tr><td>
<h3 id="addOnGoToLocationStatusChangedListener">◆&nbsp;</span>Add Go To Location Listener</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnGoToLocationStatusChangedListener</td>
          <td>(</td>
          <td>OnGoToLocationStatusChangedListener&nbsp;</td>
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
<p>Use this method to listen for go to navigation status changes, while temi is navigating to a specific location</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Locations#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> that contains a void method onGoToLocationStatusChanged(String location, String status, int descriptionId, String description) which contains information regarding temi's navigation to a location</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>

<dt>Notes</dt><dd><li>See <a href="https://github.com/robotemi/sdk/wiki/Locations#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> for more information on the different navigation statuses</li>
</td></tr></table></dd>

<hr>

<table><tr><td>
<h3 id="removeOnGoToLocationStatusChangedListener">◆&nbsp;</span>Remove Go To Location Listener</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnGoToLocationStatusChangedListener</td>
          <td>(</td>
          <td>OnGoToLocationStatusChangedListener&nbsp;</td>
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
<p>Use this method to remove a specific listener for go to navigation changes</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The <a href="https://github.com/robotemi/sdk/wiki/Locations#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> that you wish to remove from the list of go to listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

</dl>
