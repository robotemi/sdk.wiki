## Overview
Welcoming mode is a interesting feature. In welcoming mode session, temi will:
- Constantly look for users
- Distance 1.5 meter in frame of RGB camera
- If there is more than 1 user - pick the closest one and the most center one

temi will start the welcoming mode session if Launcher in a state without user interaction and movement, and your skill can listen for the events from that via this feature and according it to do what you want temi to do.

**Note: There's a [Welcoming Mode app](https://github.com/ROBOTEAM-HOME/temi-welcomingmode-b2b) already developed that would satisfy most B2B needs, and can provide a good reference for anyone who like to develop an app using the welcoming abilities.**

## Integration
To configure the skill can use Welcoming mode you must take the following steps:
1. The skill should be a [Kiosk Mode](https://github.com/robotemi/sdk/wiki/Kiosk-Mode) skill first. Please learn how to configure skill into a [Kiosk Mode](https://github.com/robotemi/sdk/wiki/Kiosk-Mode) from [here](https://github.com/robotemi/sdk/wiki/Kiosk-Mode).

2. Open the `res\values\styles.xml`

3. Add follow item to the `<style name="AppTheme"></style>` tag which you use in `AndroidManifest.xml`
   ``` xml
   <item name="android:windowIsTranslucent">true</item>
   ```

4. Return temi and go to Settings -> General Settings -> Turn on the Welcoming Mode.

5. Return to home page.

6. Compile and run your skill.

## APIs

### Listeners
<dl>
<table><tr><td>
<h3 id="addOnBeWithMeStatusChangedListener">◆&nbsp;</span>Add Welcoming Mode Listener</h3>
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
<p>Use this method to add a listener for temi welcoming mode status changes.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Welcoming-Mode#onBeWithMeStatusChangedListener">OnWelcomingModeStatusChangedListener</a> that contains a void method onWelcomingModeStatusChanged(String status) which returns a string message regarding the welcoming mode status. For more information click on the method link above.</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

<table><tr><td>
<h3 id="removeOnBeWithMeStatusChangedListener">◆&nbsp;</span>Remove Welcoming Mode Listener</h3>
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
<p>Use this method to remove a specific listener for temi welcoming mode status changes.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The <a href="https://github.com/robotemi/sdk/wiki/Welcoming-Mode#onBeWithMeStatusChangedListener">OnWelcomingModeStatusChangedListener</a> that you wish to remove from the list of welcoming mode status change listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>
</dl>

## Models

Below are the details regarding models used in welocming mode.
<dl>
<table><tr><td>
<h3 id="onBeWithMeStatusChangedListener">◆&nbsp;Welcoming Mode Status Change Listener</h3>
<dt>Interface</dt>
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
<p>Set your context to implement this listener and add the override method to get the latest status regarding the welcoming mode. Possible statuses for welcoming mode are (value in parenthesis is the actual string value that will be returned) :
<li>ACTIVE ("active") - When a human body is detected</li>
<li>IDLE ("idle") - Target detected lost</li></p>
</td></tr></table></dd>
</dl>
