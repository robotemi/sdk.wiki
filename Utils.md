## Overview
In this page we will outline all the SDK util methods

***

## Applications
The following utility methods are provided in the SDK
1. To get the temi **Serial Number** use the [getSerialNumber()](https://github.com/robotemi/sdk/wiki/Utils#get-serial-number) method.
2. To get information on temi's **Battery** use the [getBatteryData()](https://github.com/robotemi/sdk/wiki/Utils#get-battery-data) method.
3. To show and hide temi's **top bar** use [showTopBar()](https://github.com/robotemi/sdk/wiki/Utils#show-top-bar) and [hideTopBar()](https://github.com/robotemi/sdk/wiki/Utils#hide-top-bar) methods.
4. To toggle temi's **privacy mode** or fetch its' current value use [privacyMode](https://github.com/robotemi/sdk/wiki/Utils#privacyMode) property  `getter` and `setter`.
5. To listen for **battery status changes** you need to add [OnBatteryStatusChangedListener](https://github.com/robotemi/sdk/wiki/Utils#onBatteryStatusChangedListener) to the [addOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils#addOnBatteryStatusChangedListener) method.
6. To stop listening for battery status changes you need to remove listener using the [removeOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils#removeOnBatteryStatusChangedListener) method.
7. To listen for **privacy mode status changes**  you need to add [OnPrivacyModeChangedListener](https://github.com/robotemi/sdk/wiki/Utils#onPrivacyModeChangedListener) to the [addOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils#addOnPrivacyModeStateChangedListener) method.
8. To stop listening for privacy mode status changes you need to remove listener using the [removeOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils#removeOnPrivacyModeStateChangedListener) method.
9. To disable/enable temi's **Hard Buttons** or fetch its' current value use [isHardButtonsDiabled](https://github.com/robotemi/sdk/wiki/Utils#hardButtonsDisabled) property  `getter` and `setter`.
10. To get the version of Launcher via method [getLauncherVersion()](https://github.com/robotemi/sdk/wiki/Utils#getLauncherVersion).
11. To get the version of Robox via method [getRoboxVersion()](https://github.com/robotemi/sdk/wiki/Utils#getRoboxVersion).
## Methods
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

***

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

***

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

***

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

  ***

  <table>
    <tr>
      <td width=10%>
        <h3 id="privacyMode">◆&nbsp;</span>Privacy Mode</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.privacyMode</td>
                  <td>:</td>
                  <td>Boolean</td>
                  </td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>get()</td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>set(on)</td>
                </tr>
              </table>
            </td>
            <td>var</td>
          </tr>
        </table>
        <p>Use this property to get temi's privacy mode status or to set the status programmatically.</p>
        <dt>Params</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>Boolean</td>
            <td><em>true</em> to turn on privacy mode, <em>false</em> to turn off</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <table>
          <tr>
            <td><b>Getter</td>
            <td>Boolean</td>
            <td><em>true</em> if privacy mode is on, <em>false</em> otherwise</td>
          </tr>
        </table>
        <dt>Exceptions</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>RemoteException</td>
            <td>togglePrivacyMode() error</td>
          </tr>
          <tr>
            <td><b>Getter</td>
            <td>RemoteException</td>
            <td>getPrivacyModeState() error</td>
          </tr>
        </table>
      </td>
    </tr>
  </table>

  ***

  <table>
    <tr>
      <td width=10%>
        <h3 id="hardButtonsDisabled">◆&nbsp;</span>Hard Buttons</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.isHardButtonsDiabled</td>
                  <td>:</td>
                  <td>Boolean</td>
                  </td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>get()</td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>set(disable)</td>
                </tr>
              </table>
            </td>
            <td>var</td>
          </tr>
        </table>
        <p>Use this property to get whether the hardware button is currently disabled.</p>
        <dt>Params</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>Boolean</td>
            <td> <em>true</em> to disable the hard buttons, <em>false</em> to enable hard buttons</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <table>
          <tr>
            <td><b>Getter</td>
            <td>Boolean</td>
            <td><em>true</em> if hard buttons is disabled, <em>false</em> otherwise</td>
          </tr>
        </table>
        <dt>Exceptions</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>RemoteException</td>
            <td>isHardButtonsEnabled()  error</td>
          </tr>
          <tr>
            <td><b>Getter</td>
            <td>RemoteException</td>
            <td>isHardButtonsEnabled()  error</td>
          </tr>
        </table>
      </td>
    </tr>
  </table>

  ***

  <table><tr><td width=10%>
  <h3 id="getLauncherVersion">◆&nbsp;</span>Get Launcher Version</h3>
  <table>
  <tr>
  <td>com.robotemi.sdk.Robot.getLauncherVersion</td>
  <td>(</td>
  <td>)</td>
  </td>
  <td><span>String</span></td>
  </tr>
  </tbody></table>
  <p>Use this method to get the version of Launcher.</p>
  <dt>Returns</dt><dd><li>String</li></dd>
  <dt>Exceptions</dt><dd>
    <table class="exception">
      <tbody><tr><td class="paramname">RemoteException</td><td>getLauncherVersion() error</td></tr>
    </tbody></table>
    </dd>
  </dd></td></tr></table>

  ***

  <table><tr><td width=10%>
  <h3 id="getRoboxVersion">◆&nbsp;</span>Get Robox Version</h3>
  <table>
  <tr>
  <td>com.robotemi.sdk.Robot.getRoboxVersion</td>
  <td>(</td>
  <td>)</td>
  </td>
  <td><span>String</span></td>
  </tr>
  </tbody></table>
  <p>Use this method to get the version of Robox.</p>
  <dt>Returns</dt><dd><li>String</li></dd>
  <dt>Exceptions</dt><dd>
    <table class="exception">
      <tbody><tr><td class="paramname">RemoteException</td><td>getRoboxVersion() error</td></tr>
    </tbody></table>
    </dd>
  </dd></td></tr></table>
</dl>

***
## Listeners
Below are details regarding utils listeners.

<dl>

  <table>
    <tr>
      <td>
        <h3 id="addOnBatteryStatusChangedListener">◆&nbsp;</span>Add Battery Status Listener</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addOnBatteryStatusChangedListener</td>
                      <td>(</td>
                      <td>OnBatteryStatusChangedListener&nbsp;</td>
                      <td><em>listener</em></td>
                    </tr>
                    <tr>
                      <td></td>
                      <td>)</td>
                    </tr>
                  </tbody>
                </table>
              </td>
              <td>
                <span>void</span>  
              </td>
            </tr>
          </tbody>
        </table>
        <p>Use this method to add a listener that will be called when ever there is a change to the battery status.
        </p>
        <dl>
          <dt>Parameters</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>listener</td>
                  <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Utils#onBatteryStatusChangedListener">OnBatteryStatusChangedListener</a> which contains a method onBatteryStatusChanged(BatteryData batteryData) that holds temi's battery information<td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
        <h3 id="removeOnBatteryStatusChangedListener">◆&nbsp;Remove Battery Status Listener</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnBatteryStatusChangedListener</td>
                  <td>(</td>
                    <td>OnBatteryStatusChangedListener&nbsp;</td>
                    <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>
              <span>void</span>
            </td>
          </tr>
        </table>
        <p>Use this method to remove a specific battery listener</p>
        <dt>Parameters</dt>
          <table>
            <tr>
              <td>listener</td>
              <td>The battery listener object (of type <a href="https://github.com/robotemi/sdk/wiki/Utils#onBatteryStatusChangedListener">OnBatteryStatusChangedListener</a>) which you want to stop listening to.</td>
            </tr>
          </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
        <h3 id="addOnPrivacyModeStateChangedListener">◆&nbsp;</span>Add Privacy Mode Listener</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addOnPrivacyModeStateChangedListener</td>
                      <td>(</td>
                      <td>OnPrivacyModeChangedListener&nbsp;</td>
                      <td><em>listener</em></td>
                    </tr>
                    <tr>
                      <td></td>
                      <td>)</td>
                    </tr>
                  </tbody>
                </table>
              </td>
              <td>
                <span>void</span>  
              </td>
            </tr>
          </tbody>
        </table>
        <p>Use this method to add a listener that will be called when ever temi's privacy mode status changes.
        </p>
        <dl>
          <dt>Parameters</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>listener</td>
                  <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Utils#onBatteryStatusChangedListener">OnPrivacyModeChangedListener</a> which contains a method onPrivacyModeChanged(boolean state) that holds temi's privacy mode state<td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
        <h3 id="removeOnPrivacyModeStateChangedListener">◆&nbsp;Remove Privacy Mode Listener</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnPrivacyModeStateChangedListener</td>
                  <td>(</td>
                    <td>OnPrivacyModeChangedListener&nbsp;</td>
                    <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>
              <span>void</span>
            </td>
          </tr>
        </table>
        <p>Use this method to remove a specific privacy mode listener</p>
        <dt>Parameters</dt>
          <table>
            <tr>
              <td>listener</td>
              <td>The privacy mode listener object (of type <a href="https://github.com/robotemi/sdk/wiki/Utils#onPrivacyModeChangedListener">OnPrivacyModeChangedListener</a>) which you want to stop listening to.</td>
            </tr>
          </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
      </td>
    </tr>
  </table>
</dl>

***
## Models
Below are the list of models used in the utils methods
<dl>
  <table>
    <tr>
      <td>
        <h3 id="batteryData">◆&nbsp;Battery Data</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.BatteryData</td>
            <td>create</td>
            <td>(</td>
            <td>int&nbsp;</td>
            <td><em>level</em></td>
          <tr>
            <td colspan=3>
            <td>boolean&nbsp;</td>
            <td><em>isCharging</em></td>
          <tr>
            <td colspan=2/>
            <td>)</td>
            <td colspan=2/>
          </tr>
        </table>
        <p>Object used to hold information regarding temi's battery</p>
        <dt>Attributes</dt>
        <table>
          <tr>
            <td>level</td>
            <td>int</td>
            <td>Battery level in percentage 1-100%</td>
          </tr>
          <tr>
            <td>isCharging</td>
            <td>boolean</td>
            <td>true if temi is charging else false</td>
          </tr>
        </table>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>  
      <td>
        <h3 id="batteryStatusListener">◆&nbsp;Battery Status Change Listener</h3>
        <dt>Interface</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnBatteryStatusChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td/>
            <td>onBatteryStatusChanged</td>
            <td>(</td>
            <td>BatteryData&nbsp;</td>
            <td><em>batteryData</em></td>
            <td>)</td>
          </tr>
          <tr>
            <td></td>
            <td colspan=5>}</td>
          </tr>
        </table>
        <dl>
          <dt>Parameters</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>batteryData</td>
                  <td>BatteryData object containing temi's battery status information</td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>Set your context to implement this listener and add the override method to get the battery status changes
        </p>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>  
      <td>
        <h3 id="onPrivacyModeChangedListener">◆&nbsp;Privacy Mode Change Listener</h3>
        <dt>Interface</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnPrivacyModeChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td/>
            <td>onPrivacyModeChanged</td>
            <td>(</td>
            <td>boolean</td>
            <td><em>state</em></td>
            <td>)</td>
          </tr>
          <tr>
            <td></td>
            <td colspan=5>}</td>
          </tr>
        </table>
        <dl>
          <dt>Parameters</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>state</td>
                  <td>state will be <em>true</em> if privacy mode is on else <em>flase</em></td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>Set your context to implement this listener and add the override method to get the privacy mode state changes
        </p>
      </td>
    </tr>
  </table>
</dl>
