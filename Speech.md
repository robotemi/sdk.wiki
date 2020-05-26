## Overview
temi's speech flow is comprised of four main components - wakeup, ASR (Automatic Speech Recognition), NLP (Natural language processing) and TTS (text to speech).

temi's SDK provides developers tools to utilize, customize and listen to any of the components.

## Applications
1. To ask temi to speak use the [speak(TtsRequest ttsRequest)](https://github.com/robotemi/sdk/wiki/Speech#speak)  method and pass a [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech#ttsRequest) which amongst other attributes will include the text string to be spoken.
2. To cancel a [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech#ttsRequest) use the [cancelAllTtsRequests()](https://github.com/robotemi/sdk/wiki/Speech#cancelSpeak) method.
3. To trigger the wakeup programmatically use the method [wakeup()](https://github.com/robotemi/sdk/wiki/Speech#wakeup).
4. To get temi's wakeup word use the method [getWakeWord()](https://github.com/robotemi/sdk/wiki/Speech#getWakeWord).
5. To listen for tts changes you need to add [TtsListener](https://github.com/robotemi/sdk/wiki/Speech#ttsListener) to the [addTtsListener(TtsListener ttsListener)](https://github.com/robotemi/sdk/wiki/Speech#addSpeechListener) method.
6. To stop listening for tts changes you need to remove listener using the [removeTtsListener(TtsListener ttsListener)](https://github.com/robotemi/sdk/wiki/Speech#removeSpeechListener) method.
7. To listen for wakeup triggers you need to add [WakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech#wakeupWordListener) to the [addWakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech#addWakeupWordListener) method.
8. To stop listening for wakeup triggers you need to remove the listener using the [removeWakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech#removeWakeupWordListener) method.
9. To listen for ASR results you need to add [AsrListener](https://github.com/robotemi/sdk/wiki/Speech#asrListener) to the [addAsrListener(AsrListener asrListener)](https://github.com/robotemi/sdk/wiki/Speech#addAsrListener) method.
10. To stop listening for ASR results you need to remove the listener using the [removeAsrListener(AsrListener asrListener)](https://github.com/robotemi/sdk/wiki/Speech#removeAsrListener) method.
11. To let temi actively speak to the user and wait for the user to answer use the [askQuestion(String question)](https://github.com/robotemi/sdk/wiki/Speech#askQuestion) method.
12. To finish a conversation use the [finishConversation()](https://github.com/robotemi/sdk/wiki/Speech#finishConversation) method.
***

## Methods
Below are the details regarding the speech methods you can use from SDK.
<dl>

  <table>
    <tr>
      <td width=10%>
        <h3 id="speak">◆&nbsp;</span>Speak</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.speak</td>
            <td>(</td>
            <td>TtsRequest&nbsp;</td>
            <td><em>ttsRequest</em></td>
            <td>)</td>
            <td><span>void</span></td>
          </tr>
        </table>
        <p>Using this method you are essentially asking temi to add to its' speech request queue another request</p>
        <dt>Parameters</dt>
        <dd>
          <table>
            <tbody>
              <tr>
                <td>ttsRequest</td>
                <td>An object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#ttsRequest">TtsRequest</a> in this object you will add the text to be spoken</td>
              </tr>
            </tbody>
          </table>
        </dd>
        <dt>Returns</dt>
        <dd>void object.</dd>
        <br>
        <dt>Exceptions</dt>
        <dd>
          <table>
            <tbody>
              <tr>
                <td>Exception</td>
                <td>Failed to invoke remote call speak()</td>
              </tr>
            </tbody>
          </table>
        </dd>
      </td>
    </tr>
  </table>

<hr>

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
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="wakeup">◆&nbsp;</span>Wakeup</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.wakeup</td>
          <td>(</td>
          <td>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>Use this method to trigger temi's wakeup programmatically</p>
<dt>Returns</dt><dd>void object. </dd>
<dt>Exceptions</dt><dd>
  <table>
    <tbody><tr><td>Exception</td><td>wakeup() error.</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table>
  <tr>
    <td width=10%>
      <h3 id="getWakeWord">◆&nbsp;</span>Get Wake Word</h3>
      <table>
        <tbody>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.getWakeupWord</td>
                  <td>(</td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>
              <span>String</span>
            </td>
          </tr>
        </tbody>
      </table>
      <p>Use this method to get temi's wake word assistant</p>
      <dt>Returns</dt>
      <p> String object, containing one of the following wakeword options:
        <li>Alexa</li>
        <li>Ding Dang</li>
        <li>Hey, temi</li>
      </p>
      <dt>Exceptions</dt>
      <dd>
        <table>
          <tbody>
            <tr>
              <td>Exception</td>
              <td>getWakeupWord() error</td>
            </tr>
          </tbody>
        </table>
      </dd>
    </td>
  </tr>
</table>

***

<table>
  <tr>
    <td width=10%>
      <h3 id="askQuestion">◆&nbsp;</span>temi speak actively and wait for the user to answer</h3>
      <table>
        <tbody>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.askQuestion</td>
                  <td>(</td>
                  <td>String</td>
                  <td>question</td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>
              <span>void</span>
            </td>
          </tr>
        </tbody>
      </table>
      <p>Use this method to let temi actively speak to the user and wait for the user to answer.</p>
      <dt>Returns</dt><dd>void object.</dd>
      <dt>Exceptions</dt>
      <dd>
        <table>
          <tbody>
            <tr>
              <td>Exception</td>
              <td>askQuestion() error</td>
            </tr>
          </tbody>
        </table>
      </dd>
      <dt>Tips</dt>
      <p>A custom dialog flow can be realized by cooperating with <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#asrListener">AsrListener</a>. For details, please refer to <a href="https://github.com/robotemi/sdk/blob/master/sample/src/main/java/com/robotemi/sdk/sample/MainActivity.java">Sample</a> code.</p>
    </td>
  </tr>
</table>

***

<table><tr><td width=10%>
<h3 id="finishConversation">◆&nbsp;</span>Finish Conversation</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.finishConversation</td>
          <td>(</td>
          <td>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>Use this method to finish the conversation (Stop recording for ASR).</p>
<dt>Returns</dt><dd>void object.</dd>
<dt>Exceptions</dt><dd>
  <table>
    <tbody><tr><td>Exception</td><td>finishConversation() error</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

</dl>

***

## Listeners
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
</dd>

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
<dl><dt>Returns</dt><dd>void object. </dd></td></tr></table>

Below are the details regarding how to listen for wakeup triggers.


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
</dd>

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
<dl><dt>Returns</dt><dd>void object. </dd></td></tr></table>

  <table>
    <tr>
      <td>
        <h3 id="addAsrListener">◆&nbsp;</span>Add ASR Listener</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addAsrListener</td>
                      <td>(</td>
                      <td>AsrListener&nbsp;</td>
                      <td><em>asrListener</em></td>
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
        <p>Use this method to add a listener that will be called when the ASR has returned a result
        </p>
        <dl>
          <dt>Parameters</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>asrListener</td>
                  <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#asrListener">AsrListener</a> which contains a method onAsrResult(String asrResult) that holds the ASR result in string format<td>
                </tr>
              </tbody>
            </table>
          </dd>
          <dl><dt>Returns</dt><dd>void object. </dd></dl>
          <dt>Tips</dt>
          <p>After version 0.10.63, developers can add the following &lt;meta-data&gt; under the &lt;application&gt; tag of AndroidManifest.xml to cover temi’s original voice flow, so developers can access their own NLP service here, and take asrResult as its input:<br>
            &lt;meta-data
                android:name="@string/metadata_kiosk"
                android:value="TRUE" /&gt;<br>
            &lt;meta-data
                android:name="@string/metadata_override_nlu"
                android:value="TRUE" /&gt;
          </p>
        </dl>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="removeAsrListener">◆&nbsp;Remove ASR Listener</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeAsrListener</td>
                  <td>(</td>
                    <td>AsrListener&nbsp;</td>
                    <td><em>asrListener</em></td>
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
        <p>Use this method to remove a specific ASR listener</p>
        <dt>Parameters</dt>
          <table>
            <tr>
              <td>asrListener</td>
              <td>The ASR listener object (of type <a href="https://github.com/robotemi/sdk/wiki/Speech#asrListener">AsrListener</a>) which you want to stop listening to.</td>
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
  <table>
    <tr>  
      <td>
        <h3 id="wakeupWordListener">◆&nbsp;Wake Word Listener</h3>
        <dt>Interface</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.WakeupWordListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td/>
            <td>onWakeupWord</td>
            <td>(</td>
            <td>String&nbsp;</td>
            <td><em>wakeupWord</em></td>
            <td>,</td>
          </tr>
          <tr>
            <td colspan = 3/>
            <td>int&nbsp;</td>
            <td><em>direction</em></td>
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
                  <td>wakeupWord</td>
                  <td>String object containing the wakeup word used to trigger</td>
                </tr>
                <tr>
                  <td>direction</td>
                  <td>Which direction did the wakeup come from, or in other words where the user was standing with respect to temi when triggered the wakeup. The direction is returned as an integer and represents the angle of 0 - 360.
                  <li>0 - temi was triggered from the front</li>
                  <li>90 - temi was triggered from the left</li>
                  <li>180 - temi was triggered from the back</li>
                  <li>270 - temi was triggered from the right</li>
                  </td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>Set your context to implement this listener and add the override method to get wake word value when triggered by the user
        </p>
      </td>
    </tr>
  </table>
</dl>

***

<dl>
  <table>
    <tr>  
      <td>
        <h3 id="asrListener">◆&nbsp;ASR Listener</h3>
        <dt>Interface</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.AsrListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td/>
            <td>onAsrResult</td>
            <td>(</td>
            <td>String&nbsp;</td>
            <td><em>asrResult</em></td>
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
                  <td>asrResult</td>
                  <td>String object containing the words spoken temi after the wakeup trigger</td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>Set your context to implement this listener and add the override method to get the ASR result
        </p>
      </td>
    </tr>
  </table>
</dl>
