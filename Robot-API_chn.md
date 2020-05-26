<dl>
<table>
<tr class="heading">
<td colspan="2"><b>静态方法</b></td>
</tr>
<tr>
<td>Robot</td>
<td>getInstance()</td>

<hr>

<table>
<tr class="heading">
<td colspan="2"><b>Public 成员方法</b></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech_chn#speak">speak(Tts ttsRequest)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#goTo">goTo(String location)</a></td>
</tr>
<tr>
<td>List&lt;String&gt;</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#getLocations">getLocations()</a></td>
</tr>
<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#saveLocation">saveLocation(String name)</a></td>
</tr>
<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#deleteLocation">deleteLocation(String name)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow_chn#beWithMe">beWithMe()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow_chn#constraintBeWith">constraintbeWith()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement_chn#stopMovement">stopMovement()</a></td>
</tr>
<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getSerialNumber">getSerialNumber()</a></td>
</tr>
<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#privacyMode">Privacy Mode - get(), set(on)</a></td>
</tr>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#batteryData">BatteryData</a></td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getBatteryData">getBatteryData()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#showTopBar">showTopBar()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#hideTopBar">hideTopBar()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement_chn#skidJoy">skidJoy(float x, float y)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement_chn#turnBy">turnBy(int degrees)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement_chn#tiltAngle">tiltAngle(int degrees)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement_chn#tiltBy">tiltBy(int degrees)</a></td>
</tr>
<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#startTelepresence">startTelepresence(String displayName, String peerId)</a></td>
</tr>
<tr>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a></td>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#getAdminInfo">getAdminInfo()</a></td>
</tr>
<tr>
<td>List&lt;<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a>&gt;</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#getAllContact">getAllContact()</a></td>
</tr>
<tr>
<td>List&lt;RecentCallModel&gt;</td>
<td>getRecentCalls()</td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn#toggleWakeup">toggleWakeup(boolean disable)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn#toggleBillboard">toggleNavigationBillboard(boolean hide)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech_chn#wakeup">wakeup()</a></td>
</tr>

<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#hardButtonsDisabled">Hard Buttons Disabled - get(), set(on)</a></td>
</tr>

<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getLauncherVersion">getLauncherVersion()</a></td>
</tr>

<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#getRoboxVersion">getRoboxVersion()</a></td>
</tr>

</table>

<hr>

<table>
<tr class="heading">
<td colspan="2"><b>Public 监听器成员方法</b></td>
</tr>
<tr>
<td>void</td>
<td>addNlpListener(NlpListener nlpListener)</td>
</tr>
<tr>
<td>void</td>
<td>removeNlpListener(NlpListener nlpListener)</td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech_chn#add-speech-listener">addTtsListener(TtsListener ttsListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech_chn#removeSpeechListener">removeTtsListener(TtsListener ttsListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech_chn#addWakeupWordListener">addWakeupWordListener(WakeupWordListener wakeupWordListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech_chn#removeWakeupWordListener">removeWakeupWordListener(WakeupWordListener wakeupWordListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow_chn#addOnBeWithMeStatusChangedListener">addOnBeWithMeStatusChangedListener(OnBeWithMeStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow_chn#removeOnBeWithMeStatusChangedListener">removeOnBeWithMeStatusChangedListener(OnBeWithMeStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow_chn#addOnConstraintBeWithStatusChangedListener">addOnConstraintBeWithStatusChangedListener(OnConstraintBeWithStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow_chn#removeOnConstraintBeWithStatusChangedListener">removeOnConstraintBeWithStatusChangedListener(OnConstraintBeWithStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#addOnGoToLocationStatusChangedListener">addOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#removeOnGoToLocationStatusChangedListener">removeOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#addOnLocationsUpdatedListener">addOnLocationsUpdatedListener(OnLocationsUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#removeOnLocationsUpdateListener">removeOnLocationsUpdateListener(OnTelepresenceStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#addOnTelepresenceStatusChangedListener">addOnTelepresenceStatusChangedListener(OnLocationsUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#removeOnTelepresenceStatusChangedListener">removeOnTelepresenceStatusChangedListener(OnLocationsUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#addOnUsersUpdatedListener">addOnUsersUpdatedListener(OnUsersUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations_chn#removeOnUsersUpdatedListener">removeOnUsersUpdatedListener(OnUsersUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#addOnPrivacyModeStateChangedListener">addOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#removeOnPrivacyModeStateChangedListener">removeOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#addOnBatteryStatusChangedListener">addOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#removeOnBatteryStatusChangedListener">removeOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)</a></td>
</tr>

<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#addOnTelepresenceEventChangedListener">addOnTelepresenceEventChangedListener(OnTelepresenceEventChangedListener listener)</a></td>
</tr>

<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#removeOnTelepresenceEventChangedListener">removeOnTelepresenceEventChangedListener(OnTelepresenceEventChangedListener listener)</a></td>
</tr>

<tr>
<td>void</td>
<td>addOnRobotReadyListener(@NonNull final OnRobotReadyListener onRobotReadyListener)</td>
</tr>
<tr>
<td>void</td>
<td>removeOnRobotReadyListener(@NonNull final OnRobotReadyListener onRobotReadyListener)</td>
</tr>
</table>
</dl>
