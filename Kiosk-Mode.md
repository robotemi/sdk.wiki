# Kiosk Mode

## Overview
Kiosk mode is a configuration for your temi skill that allows you to take control of the screen saver window and instead of the default screen saver being displayed the temi skill will be displayed. This in a sense configures the skill to be home or launcher skill, which will also be displayed on launch.

## Integration
To configure the skill as a kiosk skill you must take the following steps:
1. Open the `AndroidManifest.xml`
2. In the **application** tag paste the following piece of code:
`        <meta-data
                android:name="com.robotemi.sdk.metadata.KIOSK"
                android:value="TRUE" />`
3. Compile and run the skill
4. Even though the skill is visible now it is still not set as your temi's kiosk skill, to do so navigate to the settings menu. Now that you have a kiosk skill running you should see a new option in the settings called _Kiosk Mode_. Until the skill is set by launcher to be the default skill its' status will be _OFF_.
5. Click on the kiosk mode option and open the Kiosk Mode page. Turn on the kiosk mode from the top right corner.
6. Select your skill from the list of skills available for kiosk mode configuration. In the case where there is only one of those, it will automatically be selected for you when the mode is turned on.

## Kiosk Mode Features
There are a number of features that only kiosk skills can utilise.
<dl>
<h2 id="toggleWakeup">◆&nbsp;</span>Toggle Wakeup</h2>
<div class="memitem">
<div class="memproto">
<table class="mlabels">
  <tbody><tr>
  <td class="mlabels-left">
      <table class="memname">
        <tbody><tr>
          <td class="memname">com.robotemi.sdk.<a class="el" href="https://github.com/robotemi/sdk/wiki/Robot-API">Robot</a>.toggleWakeup</td>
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
<p>In kiosk mode you have the option of toggling the wakeup trigger on and off to your liking</p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tbody><tr><td class="paramname">disable</td><td>Set true if you want to disable the default wakeup, or false if you want to enable it again. </td></tr></tbody></table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>void object. </dd></dl>
<dl class="exception"><dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>Wakeup can only be toggled in Kiosk Mode.</td></tr>
  </tbody></table>
  </dd>
</dl>
<dl class="section note"><dt>Note</dt><dd><ul>
<li>
Ensure that you set kiosk mode in the skill's manifest. </li>
<li>
Ensure you have turned on kiosk mode in the launcher via the settings, and selected your skill as the kiosk skill. </li>
</ul>
</dd></dl>

</div>
</div>
<hr>
<h2 id="toggleBillboard">◆&nbsp;</span>Toggle Navigation Billboard</h2>
<div class="memitem">
<div class="memproto">
<table class="mlabels">
  <tbody><tr>
  <td class="mlabels-left">
      <table class="memname">
        <tbody><tr>
          <td class="memname">com.robotemi.sdk.<a class="el" href="https://github.com/robotemi/sdk/wiki/Robot-API">Robot</a>.toggleNavigationBillboard</td>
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
<p>In kiosk mode you have the option of toggling the visibility of the navigation billboard when you perform goTo commands.</p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tbody><tr><td class="paramname">hide</td><td>Set true to hide the billboard or false to display it. </td></tr></tbody></table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>void object. </dd></dl>
<dl class="exception"><dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>Billboard can only be toggled in Kiosk Mode.</td></tr>
  </tbody></table>
  </dd>
<dl class="section note"><dt>Note</dt><dd><ul>
<li>
Ensure that you set kiosk mode in the skill's manifest. </li>
<li>
Ensure you have turned on kiosk mode in the launcher via the settings, and selected your skill as the kiosk skill. </li>
</ul>
</dd></dl>
</dl>