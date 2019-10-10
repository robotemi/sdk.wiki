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
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#beWithMe">beWithMe()</a></td>
</tr>
<tr>
<td>void</td>
<td><a href="https://github.com/robotemi/sdk/wiki/Movement#stopMovement">stopMovement()</a></td>
</tr>
<tr>
<td>String</td>
<td>getSerialNumber()</td>
</tr>
<tr>
<td>BatteryData</td>
<td>getBatteryData()</td>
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
<td>startTelepresence(String displayName, String peerId)</td>
</tr>
<tr>
<td>List&lt;UserInfo&gt;</td>
<td>getAdminInfo()</td>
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
<td>addWakeupWordListener(WakeupWordListener wakeupWordListener)</td>
</tr>
<tr>
<td>void</td>
<td>removeWakeupWordListener(WakeupWordListener wakeupWordListener)</td>
</tr>
<tr>
<td>void</td>
<td>addOnBeWithMeStatusChangedListener(OnBeWithMeStatusChangedListener listener)</td>
</tr>
<tr>
<td>void</td>
<td>removeOnBeWithMeStatusChangedListener(OnBeWithMeStatusChangedListener listener)</td>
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
<td><a href="https://github.com/robotemi/sdk/wiki/Locations#removeOnLocationsUpdateListener">removeOnLocationsUpdateListener(OnLocationsUpdatedListener listener)</a></td>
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