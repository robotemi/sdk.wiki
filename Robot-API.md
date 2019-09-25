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
<td>goTo(String location)</td>
</tr>
<tr>
<td>List&lt;String&gt;</td>
<td>getLocations()</td>
</tr>
<tr>
<td>boolean</td>
<td>saveLocation(String name)</td>
</tr>
<tr>
<td>boolean</td>
<td>deleteLocation(String name)</td>
</tr>
<tr>
<td>void</td>
<td>beWithMe()</td>
</tr>
<tr>
<td>void</td>
<td>stopMovement()</td>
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
<td>skidJoy(float x, float y)</td>
</tr>
<tr>
<td>void</td>
<td>turnBy(int degrees)</td>
</tr>
<tr>
<td>void</td>
<td>tiltAngle(int degrees)</td>
</tr>
<tr>
<td>void</td>
<td>tiltBy(int degrees)</td>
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
<td>addOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener)</td>
</tr>
<tr>
<td>void</td>
<td>removeOnGoToLocationStatusChangedListener(OnGoToLocationStatusChangedListener listener)</td>
</tr>
<tr>
<td>void</td>
<td>addOnLocationsUpdatedListener(OnLocationsUpdatedListener listener)</td>
</tr>
<tr>
<td>void</td>
<td>removeOnLocationsUpdateListener(OnLocationsUpdatedListener listener)</td>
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