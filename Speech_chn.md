## Overview
There are two main use cases that temi's SDK provides tools for with respect to speech. The first is text to speech and the second is wakeup.
temi's SDK allows to send text to speech requests to the speech engine for temi speak. In addition, a skill can listen for text to speech (tts) status changes on temi via the SDK.
temi's SDK also allows to listen for wakeup triggers, so that users can perform actions when temi is triggered.

## Implementation
1. To ask temi to speak use the [speak(TtsRequest ttsRequest)](https://github.com/robotemi/sdk/wiki/Speech#speak)  method and pass a [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech#ttsRequest) which amongst other attributes will include the text string to be spoken.
2. To cancel a [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech#ttsRequest) use the [cancelAllTtsRequests()](https://github.com/robotemi/sdk/wiki/Speech#cancelSpeak) method.
3. To listen for tts changes you need to add [TtsListener](https://github.com/robotemi/sdk/wiki/Speech#ttsListener) to the [addTtsListener(TtsListener ttsListener)](https://github.com/robotemi/sdk/wiki/Speech#addSpeechListener) method.
4. To stop listening for tts changes you need to remove listener using the [removeTtsListener(TtsListener ttsListener)](https://github.com/robotemi/sdk/wiki/Speech#removeSpeechListener) method.
5. To listen for wakeup triggers you need to add [WakeupWordListener](xxx) to the [addWakeupWordListener](xxx) method.
6. To stop listening for wakeup triggers you need to remove the listener using the [removeWakeupWordListener](xxx) method.

***

## Speech Methods
Below are the details regarding the speech methods you can use from SDK.
<dl>
<table><tr><td width=10%>
<h3 id="speak">◆&nbsp;</span>Speak</h3>
<table>
  
<tr>
          <td>com.robotemi.sdk.Robot.speak</td>
          <td>(</td>
          <td>TtsRequest&nbsp;</td>
          <td><em>ttsRequest</em></td>
<td>)</td>
      
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>Using this method you are essentially asking temi to add to its' speech request queue another request</p><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>ttsRequest</td><td>An object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#ttsRequest">TtsRequest</a> in this object you will add the text to be spoken</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd>void object. </dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>Failed to invoke remote call speak()</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="cancelSpeak">◆&nbsp;</span>Cancel Speech</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.cancelAllTtsRequests</td>
          <td>(</td>
          <td>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>Stops currently processed TTS request and empty the queue</p>
<dt>Returns</dt><dd>void object. </dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>Failed to invoke remote call cancelAllTtsRequest()</td></tr>
  </tbody></table>
  </dd>
</td></tr></table>
</dd></td></tr></table></dl>

***

## Speech Listeners
Below are the details regarding how to listen for speech changes.
<dl>
<table><tr><td>
<h3 id="addSpeechListener">◆&nbsp;</span>Add speech listener</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addTtsListener</td>
          <td>(</td>
          <td>TtsListener&nbsp;</td>
          <td><em>ttsListener</em></td>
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
<p>Use this method to add a listener that listens for text to speech status changes.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>ttsListener</td><td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#ttsListener">TtsListener</a> that contains a void method onTtsStatusChanged(TtsRequest ttsRequest) which contains information regarding a specific speech request</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd></dl>

<dl>
<table><tr><td>
<h3 id="removeSpeechListener">◆&nbsp;Remove speech listener</h3>
<table><tr>
  <td>
      <table>
<tr>
          <td>com.robotemi.sdk.Robot.removeTtsListener</td>
          <td>(</td>
          <td>TtsListener&nbsp;</td>
          <td><em>ttsListener</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</table>
<p>Use this method to remove a specific tts listener</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tr><td>ttsListener</td><td>The tts listener object (of type <a href="https://github.com/robotemi/sdk/wiki/Speech#ttsListener">TtsListener</a>) which you want to stop listening to.</td></tr></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></td></tr></table></dl>

Below are the details regarding how to listen for wakeup triggers.

<dl>
<table><tr><td>
<h3 id="addWakeupWordListener">◆&nbsp;</span>Add Wakeup Word Listener</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addWakeupWordListener</td>
          <td>(</td>
          <td>WakeupWordListener&nbsp;</td>
          <td><em>wakeupWordListener</em></td>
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
<p>Use this method to add a listener that will be called when a wakeup word is caught</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>wakeupWordListener</td><td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#wakeupWordListener">WakeupWordListener</a> that contains a void method onWakeupWord(String wakeWord) which contains the wakeup word that was used by the user</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd></dl>

<dl>
<table><tr><td>
<h3 id="removeWakeupWordListener">◆&nbsp;Remove Wake Word Listener</h3>
<table><tr>
  <td>
      <table>
<tr>
          <td>com.robotemi.sdk.Robot.removeWakeupWordListener</td>
          <td>(</td>
          <td>WakeupWordListener&nbsp;</td>
          <td><em>wakeupWordListener</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</table>
<p>Use this method to remove a specific wake word listener</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tr><td>wakeupWordListener</td><td>The wake word listener object (of type <a href="https://github.com/robotemi/sdk/wiki/Speech#wakeupWordListener">WakeWordListener</a>) which you want to stop listening to.</td></tr></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></td></tr></table></dl>

***

## Speech models
Below are the details regarding models used in speech methods
<dl>
<table><tr><td>
<h3 id="ttsRequest">◆&nbsp;Text to Speech Request</h3>
<table>
 <tr>
          <td>com.robotemi.sdk.TtsRequest</td>
<td>create</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>speech</em></td>
<tr>
<td colspan=3>          <td>boolean&nbsp;</td>
          <td><em>isShowOnConversationLayer</em></td>
<tr><td colspan=2></td><td>)</td> <td colspan=2></td>    </tr>
  </tr>
</table>
<p>Request object passed to temi, which contains all the information temi needs to in order to speak and for the skill to track its' request</p>
<dt>Attributes</dt><dd>
  <table>
    <tr><td>id</td><td><a href="https://developer.android.com/reference/java/util/UUID">UUID</a></td><td>unique number that identifies each tts request</td></tr>
<tr><td>speech</td><td>String</td><td>The text to be spoken</td></tr>
<tr><td>packageName</td><td>String</td><td>Skill package name so that temi knows who made the request</td></tr>
<tr><td>status</td><td>Status</td><td>Status of the request<br>public enum Status{<br>PENDING,
        PROCESSING,
        STARTED,
        COMPLETED,
        ERROR,
        NOT_ALLOWED<br>}</td></tr>
<tr><td>isShowOnConversationLayer</td><td>boolean</td><td>should the conversation line be shown when temi speaks the text<br><b>Note:</b> Only relevant for 'Hey temi' assistant skills</td></tr>
</table>
  </dd>
<dt>Example</dt><dd>TtsRequest.create("Hi, I'm temi", true);</dd></td></tr></table></dl>


***

<dl>
<table><tr><td>
<h3 id="ttsListener">◆&nbsp;Text to Speech Listener</h3>
<dt>Interface</dt>
<table>
 <tr>
          <td>com.robotemi.sdk.Robot.TtsListener</td><td colspan=5>{</td>
<tr>
<td>void</td><td>onTtsStatusChanged</td>
          <td>(</td>
          <td>TtsRequest&nbsp;</td>
          <td><em>ttsRequest</em></td>
<td>)</td><tr><td></td><td colspan=5>}</td>
  </tr>
</table>
<p>Set your context to implement this listener and add the override method to get tts status changes</p>
</td></tr></table></dl>

***

<dl>
<table><tr><td>
<h3 id="wakeupWordListener">◆&nbsp;Wake Word Listener</h3>
<dt>Interface</dt>
<table>
 <tr>
          <td>com.robotemi.sdk.Robot.WakeupWordListener</td><td colspan=5>{</td>
<tr>
<td>void</td><td>onWakeupWord</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>wakeupWord</em></td>
<td>)</td><tr><td></td><td colspan=5>}</td>
  </tr>
</table>
<p>Set your context to implement this listener and add the override method to get wake word value when triggered by the user</p>
</td></tr></table></dl>