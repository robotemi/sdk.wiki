<dl>
<table>
<tr class="heading">
<td colspan="2"><b>Static Methods</b></td>
</tr>
<tr>
<td>Robot</td>
<td>getInstance()</td>

<hr>

<table>
<tr class="heading">
<td colspan="2"><b>Public Member Methods</b></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech#speak">speak(Tts ttsRequest)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#goTo">goTo(String location)</a></td>
</tr>
<tr>
<td>List&lt;String&gt;</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#getLocations">getLocations()</a></td>
</tr>
<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#saveLocation">saveLocation(String name)</a></td>
</tr>
<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#deleteLocation">deleteLocation(String name)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow#beWithMe">beWithMe()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow#constraintBeWith">constraintBeWith()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#stopMovement">stopMovement()</a></td>
</tr>
<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#get-serial-number">getSerialNumber()</a></td>
</tr>
<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#privacyMode">Privacy Mode - get(), set(on)</a></td>
</tr>
<tr>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#battery-data">BatteryData</a></td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#get-battery-data">getBatteryData()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#show-top-bar">showTopBar()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#hide-top-bar">hideTopBar()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#skidJoy">skidJoy(float x, float y)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#turnBy">turnBy(int degrees)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#tiltAngle">tiltAngle(int degrees)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#tiltBy">tiltBy(int degrees)</a></td>
</tr>
<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#startTelepresence">startTelepresence(String displayName, String peerId)</a></td>
</tr>
<tr>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a></td>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#getAdminInfo">getAdminInfo()</a></td>
</tr>
<tr>
<td>List&lt;<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a>&gt;</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#getAllContact">getAllContact()</a></td>
</tr>
<tr>
<td>List&lt;RecentCallModel&gt;</td>
<td>getRecentCalls()</td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode#toggleWakeup">toggleWakeup(boolean disable)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Kiosk-Mode#toggleBillboard">toggleNavigationBillboard(boolean hide)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech#wakeup">wakeup()</a></td>
</tr>

<tr>
<td>boolean</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#hardButtonsDisabled">Hard Buttons Disabled - get(), set(on)</a></td>
</tr>

<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#getLauncherVersion">getLauncherVersion()</a></td>
</tr>

<tr>
<td>String</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#getRoboxVersion">getRoboxVersion()</a></td>
</tr>

</table>

<hr>

<table>
<tr class="heading">
<td colspan="2"><b>Public Member Listener Methods</b></td>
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
<td><a href="https://github.com/robotemi/sdk/wiki/Speech#add-speech-listener">addTtsListener(TtsListener ttsListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech#removeSpeechListener">removeTtsListener(TtsListener ttsListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech#addWakeupWordListener">addWakeupWordListener(WakeupWordListener wakeupWordListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Speech#removeWakeupWordListener">removeWakeupWordListener(WakeupWordListener wakeupWordListener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow#follow-mode-listener">addOnBeWithMeStatusChangedListener(OnBeWithMeStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow#remove-follow-mode-listener">removeOnBeWithMeStatusChangedListener(OnBeWithMeStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow#constraint-follow-listener">addOnConstraintBeWithStatusChangedListener(OnConstraintBeWithStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Follow#remove-constraint-follow-listener">removeOnConstraintBeWithStatusChangedListener(OnConstraintBeWithStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#addOnGoToLocationStatusChangedListener">addOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#removeOnGoToLocationStatusChangedListener">removeOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#addOnLocationsUpdatedListener">addOnLocationsUpdatedListener(OnLocationsUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#removeOnLocationsUpdateListener">removeOnLocationsUpdateListener(OnTelepresenceStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#addOnTelepresenceStatusChangedListener">addOnTelepresenceStatusChangedListener(OnLocationsUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#removeOnTelepresenceStatusChangedListener">removeOnTelepresenceStatusChangedListener(OnLocationsUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#addOnUsersUpdatedListener">addOnUsersUpdatedListener(OnUsersUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#removeOnUsersUpdatedListener">removeOnUsersUpdatedListener(OnUsersUpdatedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#addOnPrivacyModeStateChangedListener">addOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#removeOnPrivacyModeStateChangedListener">removeOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#addOnBatteryStatusChangedListener">addOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#removeOnBatteryStatusChangedListener">removeOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#addOnUserInteractionChangedListener">addOnUserInteractionChangedListener(OnUserInteractionChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#removeOnUserInteractionChangedListener">removeOnUserInteractionChangedListener(OnUserInteractionChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#addOnDetectionStateChangedListener">addOnDetectionStateChangedListener(OnDetectionStateChangedListener listener)</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#removeDetectionStateChangedListener">removeDetectionStateChangedListener(OnDetectionStateChangedListener listener)</a></td>
</tr>

<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#addOnTelepresenceEventChangedListener">addOnTelepresenceEventChangedListener(OnTelepresenceEventChangedListener listener)</a></td>
</tr>

<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Utils#removeOnTelepresenceEventChangedListener">removeOnTelepresenceEventChangedListener(OnTelepresenceEventChangedListener listener)</a></td>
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
