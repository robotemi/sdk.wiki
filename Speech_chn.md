## 概要
temi的语音流由四个主要部分组成：唤醒、自动语音识别（ASR）、自然语言处理（NLP）和文本到语音转换（TTS）。

temi的SDK为开发人员提供了使用、自定义和监听任何组件的工具。

## 实现
1. 用 [speak](https://github.com/robotemi/sdk/wiki/Speech_chn#speak)([TtsRequest](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest) ttsRequest)  方法并传递一个包含要播报的语音文本字符串变量的 [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest) 对象作为参数，来让temi说话。
2. 用 [cancelAllTtsRequests()](https://github.com/robotemi/sdk/wiki/Speech_chn#cancelSpeak) 方法来取消 [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest) 请求对象。
3. 用 [wakeup()](https://github.com/robotemi/sdk/wiki/Speech_chn#wakeup) 方法来触发唤醒。
4. 用 [getWakeWord()](https://github.com/robotemi/sdk/wiki/Speech_chn#getWakeWord) 方法来获取temi的唤醒词。
5. 用 [addTtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#addSpeechListener)([TtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener) ttsListener) 方法来添加一个可以监听TTS状态变化的 [TtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener) 监听器。
6. 用 [removeTtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#removeSpeechListener)([TtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener) ttsListener) 方法来移除监听TTS状态变化的监听器。
7. 用 [addWakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech_chn#添加唤醒监听器)([WakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech_chn#唤醒监听器) wakeupWordListener) 方法来添加一个可监听唤醒的 [WakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech_chn#唤醒监听器) 监听器。
8. 用 [removeWakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech_chn#移除唤醒监听器)([WakeupWordListener](https://github.com/robotemi/sdk/wiki/Speech_chn#唤醒监听器) wakeupWordListener)  方法来移除监听唤醒的监听器。
9. 用 [AsRListener](https://github.com/robotemi/sdk/wiki/Speech_chn#asrListener) to the [addAsrListener(AsrListener asrListener)](https://github.com/robotemi/sdk/wiki/Speech_chn#addAsrListener) 方法来添加一个可监听ASR结果的监听器。
10. 用 [removeAsrListener(AsrListener asrListener)](https://github.com/robotemi/sdk/wiki/Speech_chn#removeAsrListener) 方法来移除对ASR结果的监听。
11. 用 [askQuestion(String question)](https://github.com/robotemi/sdk/wiki/Speech_chn#askQuestion) 方法来让temi主动说话，并会等待用户回答。
12. 用 [finishConversation()](https://github.com/robotemi/sdk/wiki/Speech_chn#finishConversation) 方法来结束一个对话。
***

## 语音方法
以下是你可以在SDK中使用到的语音相关的方法接口的详细信息。
<dl>
<table><tr><td width=10%>
<h3 id="speak">◆&nbsp;</span>语音播报</h3>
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
<p>用这个方法实际上是要temi将一个新的TTS请求添加到TTS请求队列。</p>
<dt>参数</dt><dd>
  <table>
    <tbody><tr><td>ttsRequest</td><td>一个 <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest">TtsRequest</a> 类型的对象，在这个对象中你可添加一个准备让temi播报的文本内容字符串值。</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd>无返回值。 </dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>调用TTS播报失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="cancelSpeak">◆&nbsp;</span>取消语音播报</h3>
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
<p>用这个方法来停止当前的TTS播报并清空TTS请求队列。</p>
<dt>返回值</dt><dd>无返回值。 </dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">Exception</td><td>调用取消TTS播报失败</td></tr>
  </tbody></table>
  </dd>
</td></tr></table>
</dd></td></tr></table>
<hr>

<table><tr><td width=10%>
<h3 id="wakeup">◆&nbsp;</span>唤醒</h3>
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
<p>使用此方法以编程方式触发temi的唤醒。</p>
<dt>返回值</dt><dd>无返回值。</dd>
<dt>异常</dt><dd>
  <table>
    <tbody><tr><td>Exception</td><td>wakeup() 失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table>
  <tr>
    <td width=10%>
      <h3 id="getWakeWord">◆&nbsp;</span>获取唤醒词</h3>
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
      <p>使用此方法获取temi的唤醒词。</p>
      <dt>返回值</dt>
      <p> 字符串对象，包含以下的其中一个唤醒词：
        <li>Alexa</li>
        <li>Ding Dang</li>
        <li>Hey, temi</li>
      </p>
      <dt>异常</dt>
      <dd>
        <table>
          <tbody>
            <tr>
              <td>Exception</td>
              <td>getWakeupWord() 错误</td>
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
      <h3 id="askQuestion">◆&nbsp;</span>temi主动说话，并等待用户回答</h3>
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
      <p>使用此方法让temi主动向用户说话，并等待用户回答。</p>
      <dt>返回值</dt><dd>无返回值。</dd>
      <dt>异常</dt>
      <dd>
        <table>
          <tbody>
            <tr>
              <td>Exception</td>
              <td>askQuestion() 错误</td>
            </tr>
          </tbody>
        </table>
      </dd>
      <dt>提示</dt>
      <p>可通过配合 <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#asrListener">AsrListener</a> 来实现一个自定义的对话流，具体可参考 <a href="https://github.com/robotemi/sdk/blob/master/sample/src/main/java/com/robotemi/sdk/sample/MainActivity.java">Sample</a> 的代码。</p>
    </td>
  </tr>
</table>

***

<table><tr><td width=10%>
<h3 id="finishConversation">◆&nbsp;</span>结束会话</h3>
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
<p>使用此方法以结束会话（关闭ASR收音等）。</p>
<dt>返回值</dt><dd>无返回值。</dd>
<dt>异常</dt><dd>
  <table>
    <tbody><tr><td>Exception</td><td>finishConversation() 错误</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>
</dl>

***

## 语音监听器
以下是有关如何监听语音播报状态变化的详细信息。
<dl>
<table><tr><td>
<h3 id="addSpeechListener">◆&nbsp;</span>添加TTS播报监听器</h3>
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
<p>用这个方法来添加一个可以监听TTS播报状态变化的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>ttsListener</td><td>一个有空返回值方法 onTtsStatusChanged(TtsRequest ttsRequest) 的 <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener">TtsListener</a>  对象，它的方法中包含具体的TTS请求信息。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
</td></tr></table>
</dd></dl>

<dl>
<table><tr><td>
<h3 id="removeSpeechListener">◆&nbsp;移除TTS播报监听器</h3>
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
<p>用这个方法来移除一个指定的TTS播报监听器，从而停止监听TTS播报。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tr><td>ttsListener</td><td>你要移除的 (<a href="https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener">TtsListener</a> 类型) 的监听器</td></tr></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></td></tr></table></dl>

以下是有关如何监听唤醒被触发的详细信息。

<dl>
<table><tr><td>
<h3 id="addWakeupWordListener">◆&nbsp;</span>添加唤醒监听器</h3>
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
<p>用这个方法来添加一个可以监听唤醒的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>wakeupWordListener</td><td>一个有空返回值 onWakeupWord(String wakeWord) 方法的 <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#wakeupWordListener">WakeupWordListener</a>  监听器，它的方法中包含唤醒用的唤醒词字符串。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
</td></tr></table>
</dd></dl>

<dl>
<table><tr><td>
<h3 id="removeWakeupWordListener">◆&nbsp;移除唤醒监听器</h3>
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
<p>用这个方法来移除一个指定的唤醒监听器，从而停止监听唤醒。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tr><td>wakeupWordListener</td><td>你想要移除的 (<a href="https://github.com/robotemi/sdk/wiki/Speech_chn#wakeupWordListener">WakeWordListener</a> 类型) 监听器</td></tr></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></td></tr></table>

<table>
    <tr>
      <td>
        <h3 id="addAsrListener">◆&nbsp;</span>添加ASR监听器</h3>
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
        <p>使用此方法添加可以监听在ASR返回结果的监听器。
        </p>
        <dl>
          <dt>参数</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>asrListener</td>
                  <td>一个有空返回值方法 onAsrResult(String asrResult) 的 <a href="https://github.com/robotemi/sdk/wiki/Speech_chn#asrListener">AsrListener</a> 类型的监听器，它的回调方法中包含ASR的结果。<td>
                </tr>
              </tbody>
            </table>
          </dd>
          <dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
          <dt>提示</dt>
          <p>在0.10.63版本以后，可以在AndroidManifest.xml的 &lt;application&gt; 标签下添加如下 &lt;meta-data&gt; 来覆盖temi原有的语音流，因此开发者可以在此接入自己的NLP服务，并以asrResult作为其输入内容：<br>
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
        <h3 id="removeAsrListener">◆&nbsp;移除ASR结果监听器</h3>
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
        <p>用这个方法可以移除对ASR结果的监听。</p>
        <dt>参数</dt>
          <table>
            <tr>
              <td>asrListener</td>
              <td>你想要移除的这个 (<a href="https://github.com/robotemi/sdk/wiki/Speech#asrListener">AsrListener</a> 类型) 的监听器对象以停止对ASR结果的监听。</td>
            </tr>
          </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
      </td>
    </tr>
  </table>
</dl>

***

## 语音模型
以下是语音相关方法中用到的模型详细信息。
<dl>
<table><tr><td>
<h3 id="ttsRequest">◆&nbsp;文字转语音</h3>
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
<p>传递给temi的TTS请求对象，其中包含要temi播报的内容信息以及播报的状态信息。</p>
<dt>属性</dt><dd>
  <table>
    <tr><td>id</td><td><a href="https://developer.android.com/reference/java/util/UUID">UUID</a></td><td>标识每一个TTS请求的唯一编号</td></tr>
<tr><td>speech</td><td>String</td><td>要播报的文字</td></tr>
<tr><td>packageName</td><td>String</td><td>技能的包名，以便temi知道是哪个应用发出的请求</td></tr>
<tr><td>status</td><td>Status</td><td>TTS请求的状态<br>public enum Status{<br>PENDING,
        PROCESSING,
        STARTED,
        COMPLETED,
        ERROR,
        NOT_ALLOWED<br>}</td></tr>
<tr><td>isShowOnConversationLayer</td><td>boolean</td><td>temi播报时是否显示对话的交互界面</td></tr>
</table>
  </dd>
<dt>例子</dt><dd>TtsRequest.create("你好, 我是temi", true);</dd></td></tr></table></dl>


***

<dl>
<table><tr><td>
<h3 id="ttsListener">◆&nbsp;文字转语音（TTS）监听器</h3>
<dt>接口</dt>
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
<p>让你的上下文实现这个监听器接口，并重写相关方法以获取TTS状态变化信息。</p>
</td></tr></table></dl>

***

<dl>
  <table>
    <tr>  
      <td>
        <h3 id="wakeupWordListener">◆&nbsp;唤醒监听器</h3>
        <dt>接口</dt>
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
          <dt>参数</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>wakeupWord</td>
                  <td>包含用于触发的唤醒词的字符串对象</td>
                </tr>
                <tr>
                  <td>direction</td>
                  <td>唤醒来自哪个方向，或者换句话说，当触发唤醒时，用户相对于temi站在哪个方向。方向返回为整数，表示0-360的角度。
                  <li>0 - temi被正前方唤醒</li>
                  <li>90 - temi被左边唤醒</li>
                  <li>180 - temi被后方唤醒</li>
                  <li>270 - temi被右边唤醒</li>
                  </td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>让你的上下文实现这个监听器接口，并重写相关方法以在用户触发唤醒词可获取到唤醒词的内容以及方向角度。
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
        <h3 id="asrListener">◆&nbsp;ASR监听器</h3>
        <dt>接口</dt>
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
          <dt>参数</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>asrResult</td>
                  <td>temi被唤醒后收听到的语音转成文字内容之后的字符串对象。</td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>让你的上下文实现这个监听器接口，并重写相关方法以获取ASR结果。
        </p>
      </td>
    </tr>
  </table>
</dl>
