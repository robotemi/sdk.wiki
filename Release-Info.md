### Version 0.10.70
|Date|Launcher compatibility|
|:-:|:-:|
|July 31, 2020|**TBD**|

#### What's new

##### Methods
- [temi Permissions](https://github.com/robotemi/sdk/wiki/permissions)
- [Request to be the selected Kiosk skill]()
- [Top movement status green badge(Enable/Disable, Get wheather it is enabled)]()
- [Detection mode(Enable/Disable, Get wheather it is enabled, Set the max distance for detecting)]()
- [Auto return(Enable/Disable, Get wheather it is enabled)]()
- [Set/Get current volume]()
- [Set/Get navigation obstacles safety level]()
- [Set/Get go to speed level]()
- [Start/Stop face recognition]()
- [Get/Play sequences]()
- [Go to position]()
- [Get map data]()
- [Trigger default NLU service]()
- [Get wheather wake-up is enabled]()
- [Override default ASR]()

##### Interfaces
- [temi permission request result callback](https://github.com/robotemi/sdk/wiki/permissions#onRequestPermissionResultListener)
- [Distance from current position to locations changed listener]()
- [Current position changed listener]()
- [Sequence playing status changed listener]()
- [Robot lifted listener]()
- [Detection mode data(Distance, angle..) changed listener]()
- [Face recognized listener]()
- [temi SDK error callback]()

<dl>

<table>
  <tr>
    <td colspan="2">
      <h3>Version 0.10.65</h3>
    </td>
  </tr>
  <tr>
    <td>Release Date</td>
    <td>May 19, 2020</td>
  </tr>
  <tr>
    <td>Launcher compatibility</td>
    <td><b>Supported from version 13365</b></td>
  </tr>
  <tr>
    <td colspan="2"><b>Release notes</b></td>
  </tr>
  <tr>
    <td>Features</td>
    <td>
      <a href="https://github.com/robotemi/sdk/wiki/Utils#getLauncherVersion">Get Version of Launcher</a><br />
      <a href="https://github.com/robotemi/sdk/wiki/Utils#getRoboxVersion">Get Version of Robox</a> <br />
      <a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#addOnTelepresenceEventChangedListener">Telepresence Event Listener</a> <br />
    </td>
  </tr>
</table>

<hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>Version 0.10.63</h3>
      </td>
    </tr>
    <tr>
      <td>Release Date</td>
      <td>April 8, 2020</td>
    </tr>
    <tr>
      <td>Launcher compatibility</td>
      <td><b>Supported from version 13146</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>Release notes</b></td>
    </tr>
    <tr>
      <td>Features</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Speech#askQuestion">temi speak actively and wait for the user to answer</a><br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech#finishConversation">Finish Conversation (Stop recording for ASR)</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech#addAsrListener">Cover temi’s original voice flow</a> <br />
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>Version 0.10.6</h3>
      </td>
    </tr>
    <tr>
      <td>Release Date</td>
      <td>January 22, 2020</td>
    </tr>
    <tr>
      <td>Launcher compatibility</td>
      <td><b>Supported from version 12668</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>Release notes</b></td>
    </tr>
    <tr>
      <td>Features</td>
      <td>
        <a href="https://github.com/robotemi/sdk/wiki/Utils#hardButtonsDisabled">Disable(Enable) Hard Buttons</a><br />
      </td>
    </tr>

  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>Version 0.10.53</h3>
      </td>
    </tr>
    <tr>
      <td>Release Date</td>
      <td>December 10, 2019</td>
    </tr>
    <tr>
      <td>Launcher compatibility</td>
      <td><b>Supported from version 11969</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>Release notes</b></td>
    </tr>
    <tr>
      <td>Features</td>
      <td><a href="https://github.com/robotemi/sdk/wiki/Follow#constraintBeWith">Constraint Follow</a><br />
        Privacy Mode - <a href="https://github.com/robotemi/sdk/wiki/Utils#privacyMode">toggle</a> & <a href="https://github.com/robotemi/sdk/wiki/Utils#onPrivacyModeChangedListener"> listener</a><br />
        <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction">User Interaction and Detection</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Utils#addOnBatteryStatusChangedListener">Battery Status Listener <br />
          <a href="https://github.com/robotemi/sdk/wiki/Speech#addAsrListener">ASR Listener</a> <br />
      </td>
    </tr>
    <tr>
      <td>Note</td>
      <td>
        <li>There is no distinction between Chinese and English Launchers in using temi SDK from 0.10.53 version. That is, the same SDK can be used for Chinese and English robots. The integration mode is as follow:<br />
          implementation 'com.robotemi:sdk:0.10.53'</li>
        <li> Welcoming Mode Listeners that were released in previous SDK versions are now replaced with User Detection & Interaction listeners. This is to provide more feedback on temi's state machines and more flexibility for development.</li>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>Version 0.10.49</h3>
      </td>
    </tr>
    <tr>
      <td>Release Date</td>
      <td>November 14, 2019</td>
    </tr>
    <tr>
      <td>Launcher compatibility</td>
      <td><b>Supported from version 11642</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>Release notes</b></td>
    </tr>
    <tr>
      <td>Features</td>
      <td><a href="https://github.com/robotemi/sdk/wiki/Speech#wakeup">Wakeup</a> <br />
        <a href="https://github.com/robotemi/sdk/wiki/Speech#wakeword">Get Wakeup Word</a> <br />
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>Version 0.10.44</h3>
      </td>
    </tr>
    <tr>
      <td>Release Date</td>
      <td>September 19, 2019</td>
    </tr>
    <tr>
      <td>Launcher compatibility</td>
      <td><b>Supported from version 11254 </b></td>
    </tr>
    <tr>
      <td colspan="2"><b>Release notes</b></td>
    </tr>
    <td>Features</td>
    <td><a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode">Kiosk Mode </a> <br> <a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode#toggleWakeup">Toggle Wakeup</a> <br> <a
        href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode#toggleBillboard">Toggle Navigation Billboard </a><br> <a href="https://github.com/robotemi/sdk/wiki/Locations#delete-location">Delete Location</a></td>
    <tr>
      <td>Callbacks</td>
      <td>Save and delete location now have a callback for failure and success</td>
    </tr>
  </table>
  <hr>

  <table>
    <tr>
      <td colspan="2">
        <h3>Version 0.10.43</h3>
      </td>
    </tr>
    <tr>
      <td>Release Date</td>
      <td>September 5, 2019</td>
    </tr>
    <tr>
      <td>Launcher compatibility</td>
      <td><b>Supported from version 10723</b></td>
    </tr>
    <tr>
      <td colspan="2"><b>Release notes</b></td>
    </tr>
    <td>Features</td>
    <td><a href="https://github.com/robotemi/sdk/wiki/Utils#getBatteryData">Get Battery Data</a> <br> <a href="https://github.com/robotemi/sdk/wiki/Utils#getSerialNumber">Get Robot Serial Number</a> <br> <a
        href="https://github.com/robotemi/sdk/wiki/Movement#stopMovement">Stop Movent</a></td>
  </table>
</dl>
