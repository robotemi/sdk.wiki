## 概要
temi的SDK提供了两种主要的语音相关工具，第一个是文本转语音（TTS），第二个是语言唤醒。temi的SDK可以将发送文本转语音（TTS）请求到语音引擎进而让temi说话。另外，你的技能还可以通过SDK监听文本转语音（TTS）播报过程中的状态变化。temi每一次被唤醒，都可以通过SDK进行监听，以便用户可以在temi被唤醒后执行一些特定的操作。

## 实现
1. 用 [speak](https://github.com/robotemi/sdk/wiki/Speech_chn#speak)([TtsRequest](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest) ttsRequest)  方法并传递一个包含要播报的语音文本字符串变量的 [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest) 对象作为参数，来让temi说话。
2. 用 [cancelAllTtsRequests()](https://github.com/robotemi/sdk/wiki/Speech_chn#cancelSpeak) 方法来取消 [TtsRequest](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsRequest) 请求对象。
3. 用 [addTtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#addSpeechListener)([TtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener) ttsListener) 方法来添加一个可以监听TTS状态变化的 [TtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener) 监听器。
4. 用 [removeTtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#removeSpeechListener)([TtsListener](https://github.com/robotemi/sdk/wiki/Speech_chn#ttsListener) ttsListener) 方法来移除监听TTS状态变化的监听器。
5. 用 [addWakeupWordListener](xxx)([WakeupWordListener](xxx) wakeupWordListener) 方法来添加一个可监听唤醒的 [WakeupWordListener](xxx) 监听器。
6. 用 [removeWakeupWordListener](xxx)([WakeupWordListener](xxx) wakeupWordListener)  方法来移除监听唤醒的监听器。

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
</dd></td></tr></table></dl>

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
    <tr><td>wakeupWordListener</td><td>你想要移除的 (<a href="https://github.com/robotemi/sdk/wiki/Speech_chn#wakeupWordListener">WakeWordListener</a> 类型的) 监听器</td></tr></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></td></tr></table></dl>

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
<table><tr><td>
<h3 id="wakeupWordListener">◆&nbsp;唤醒词监听器</h3>
<dt>接口</dt>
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
<p>让你的上下文实现这个监听器接口，并重写相关方法以在用户触发唤醒词可获取到唤醒词的内容。</p>
</td></tr></table></dl>
