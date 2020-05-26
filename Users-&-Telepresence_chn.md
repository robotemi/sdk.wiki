## 概要
在本页中，我们将概述所有与temi用户和视频电话相关的SDK方法。temi用户是拥有temi帐户的人，这意味着他们已经下载了移动应用程序，并且已经完成注册，这时你可以从temi给他们打视频电话。

***

## 应用
1. 用 [getAllContact()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#getAllContact) 方法来获取所有的 **temi联系人** 。
2. 用 [getAdminInfo()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#getAdminInfo) 方法来获取 **temi管理员** 的信息。
3. 用 [addOnUsersUpdatedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#addOnUsersUpdatedListener) 方法来添加一个 OnUsersUpdatedListener 监听器来监听 **用户信息变化** 。
4. 用 [removeOnUsersUpdatedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#removeOnUsersUpdatedListener) 方法来移除对用户信息变化的监听。
5. 用 [startTelepresence()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#startTelepresence) 方法来开启一个 **视频电话** 。
6. 用 [addOnTelepresenceStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#addOnTelepresenceStatusChangedListener) 方法来添加一个 OnTelepresenceStatusChangedListener 监听器来监听 **视频电话状态** 变化。
7. 用 [removeOnTelepresenceStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#removeOnTelepresenceStatusChangedListener) 方法来移除对视频电话状态变化的监听。
8. 用 [addOnTelepresenceEventChangedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#addOnTelepresenceEventChangedListener) 方法来添加一个 OnTelepresenceEventChangedListener 监听器来监听 **视频电话事件的变化** 。
9. 用 [removeOnTelepresenceEventChangedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#removeOnTelepresenceEventChangedListener) 方法来移除对视频电话事件的变化的监听 。

***

## 方法
以下是你可以通过SDK使用的有关用户和视频电话的方法接口详情。

<dl>
<table><tr><td width=10%>
<h3 id="getAllContact">◆&nbsp;</span>获取所有联系人</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.getAllContact</td>
          <td>(</td>
<td>)</td>

  </td>
  <td>
<span>List<<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a>></span>  </td>
  </tr>
</tbody></table>
<p>用这个方法获取与Launcher同步的所有temi联系人。这些联系人已经保存在管理员的移动设备上，并已注册到temi服务器。</p>
<dt>返回值</dt><dd><li>一个带有相关用户信息的联系人列表 List<<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a>>。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>获取所有联系人失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="getAdminInfo">◆&nbsp;</span>获取管理员信息</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.getAdminInfo</td>
          <td>(</td>
<td>)</td>

  </td>
  <td>
<span><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a></span>  </td>
  </tr>
</tbody></table>
<p>用这个方法来获取temi的管理员用户信息，该信息可用于许多用途，但主要是用于从temi向管理员的移动设备拨打视频电话。</p>
<dt>返回值</dt><dd><li>一个包含管理员用户信息的 <a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a> 对象。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>获取管理员用户信息失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="startTelepresence">◆&nbsp;</span>开启视频通话</h3>
<table><tr>
  <td>
      <table>
<tr>
          <td>com.robotemi.sdk.Robot.startTelepresence</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>displayName</em></td>
        </tr>
<tr>
<td colspan=2></td>
          <td>String&nbsp;</td>
          <td><em>peerId</em></td>
        </tr>
        <tr>
          <td></td>
          <td colspan=3>)</td>
        </tr>
</table>
  </td>
  <td>
<span>String</span>  </td>
  </tr>
</table>
<p>用这个方法向管理员的temi联系人之一发起一个视频电话。</p>
<dt>参数</dt><dd>
  <table>
    <tbody><tr><td>displayName</td><td>你要拨打视频电话的人名字的字符串值</td></tr>
<tr><td>peerId</td><td>你要拨打视频电话的人ID的字符串值</td></tr>
<tr><td colspan=2><b>注意: </b> 你可以用 <a href=https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#getAllContact">getAllContact()</a> 方法来获取所有联系人列表，这个列表由包含 name 和 peerId 的 <a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#userInfo">UserInfo</a> 对象组成。</tbody></table>
  </dd>
<dt>返回值</dt><dd><li>这个视频电话的会话ID的字符串值。</d></li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>开启视频电话失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>
</dl>

***

## 监听器
以下是有关如何监听用户信息以及视频电话状态变化的详细信息。
<dl>
<table><tr><td>
<h3 id="addOnLocationsUpdatedListener">◆&nbsp;</span>添加用户信息监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnUsersUpdatedListener</td>
          <td>(</td>
          <td>OnUsersUpdatedListener&nbsp;</td>
          <td><em>listener</em></td>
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
<p>用这个方法添加一个监听temi管理员联系人信息变化的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onUserUpdated(final UserInfo user) 的OnUsersUpdatedListener 监听器对象，每当有联系人的信息发生变化或者从联系人列表增加或删除时，这个监听器对象的回调方法都会被触发。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
</td></tr></table>
</dd>

<hr>


<table><tr><td>
<h3 id="removeOnUsersUpdatedListener">◆&nbsp;</span>移除用户信息变化监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnUsersUpdatedListener</td>
          <td>(</td>
          <td>OnUsersUpdatedListener&nbsp;</td>
          <td><em>listener</em></td>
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
<p>用这个方法来移除一个指定的用户信息变化监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已注册监听器列表中移除的这个 OnUsersUpdatedListener 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="addOnTelepresenceStatusChangedListener">◆&nbsp;</span>添加视频电话状态变化监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnTelepresenceStatusChangedListener</td>
          <td>(</td>
          <td>OnTelepresenceStatusChangedListener&nbsp;</td>
          <td><em>listener</em></td>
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
<p>用这个方法添加一个监听视频电话的状态变化的监听器。通过这个监听器你主要可以知道视频通话是否开始、结束或者被拒绝。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onTelepresenceStatusChanged(<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#callState">CallState</a> callState) 的 OnTelepresenceStatusChangedListener 对象，当视频通话的状态发生变化时会触发回调这个方法，并回传一个包含状态信息的<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#callState">CallState</a>对象。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="removeOnTelepresenceStatusChangedListener">◆&nbsp;</span>移除视频电话状态变化监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnTelepresenceStatusChangedListener</td>
          <td>(</td>
          <td>OnTelepresenceStatusChangedListener&nbsp;</td>
          <td><em>listener</em></td>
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
<p>用这个方法来移除一个指定的视频电话状态变化监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已添加注册监听器列表中移除的这个 OnTelepresenceStatusChangedListener 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>
</dl>

<hr>

<table><tr><td>
<h3 id="addOnTelepresenceEventChangedListener">◆&nbsp;</span>添加视频电话事件变化监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnTelepresenceEventChangedListener</td>
          <td>(</td>
          <td>OnTelepresenceEventChangedListener&nbsp;</td>
          <td><em>listener</em></td>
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
<p>用这个方法添加一个监听视频电话的事件变化的监听器。通过这个监听器你可以监听所有的来电（开始和结束）、去电（开始和结束）事件。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onTelepresenceEventChanged(<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#callEventModel">CallEventModel</a> callEventModel) 的 OnTelepresenceEventChangedListener 对象，当视频通话的事件发生变化时会触发回调这个方法，并回传一个包含状态信息的<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence_chn#callEventModel">CallEventModel</a>对象。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="removeOnTelepresenceEventChangedListener">◆&nbsp;</span>移除视频电话事件变化监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnTelepresenceEventChangedListener</td>
          <td>(</td>
          <td>OnTelepresenceEventChangedListener&nbsp;</td>
          <td><em>listener</em></td>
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
<p>用这个方法来移除一个指定的视频电话事件变化监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已添加注册监听器列表中移除的这个 OnTelepresenceEventChangedListener 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>
</dl>

***

## 模型
以下是上述方法中用到的模型详细信息。
<dl>
<table><tr><td>
<h3 id="userInfo">◆&nbsp;用户信息</h3>
<table>
 <tr>
          <td>com.robotemi.sdk.UserInfo</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>userId</em></td>
<tr>
<td colspan=2>          <td>String&nbsp;</td>
          <td><em>name</em></td>
<tr>
<td colspan=2>          <td>String&nbsp;</td>
          <td><em>picUrl</em></td>
<tr>
<td colspan=2>          <td>int&nbsp;</td>
          <td><em>role</em></td>
<tr><td colspan=2></td><td>)</td> <td colspan=2></td>    </tr>
  </tr>
</table>
<p>用于保存temi联系人信息的对象。</p>
<dt>属性</dt><dd>
  <table>
    <tr><td>userId</td><td>String</td><td>联系人的唯一ID</td></tr>
<tr><td>name</td><td>String</td><td>用户在temi服务上注册的名字</td></tr>
<tr><td>picUrl</td><td>String</td><td>用户的头像链接地址</td></tr>
<tr><td>role</td><td>int</td><td>联系人与temi的关系 (0=管理员, 1=成员, 2=联系人)</td></tr>
</table>
  </dd></td></tr></table>

<hr>

<table><tr><td>
<h3 id="callState">◆&nbsp;电话状态</h3>
<table>
 <tr>
          <td>com.robotemi.sdk.telepresence.CallState</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>sessionId</em></td>
<tr>
<td colspan=2>          <td>State&nbsp;</td>
          <td><em>state</em></td>
<tr><td colspan=2></td><td>)</td> <td colspan=2></td>    </tr>
  </tr>
</table>
<p>用于保存视频电话中关于会话状态的信息。</p>
<dt>属性</dt><dd>
  <table>
    <tr><td>sessionId</td><td>String</td><td>视频电话的唯一ID</td></tr>
<tr><td>state</td><td>State</td><td>State具有以下三个值的枚举类型：<br><li>ENDED - 通话结束</li><li>DECLINED - 呼叫被被叫方拒绝</li><li>STARTED - 被叫方已接受呼叫并开始通话</li></td></tr>
</table>
  </dd></td></tr></table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="callEventModel">◆&nbsp;电话事件模型</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.model.CallEventModel</td>
            <td>(</td>
            <td>String&nbsp;</td>
            <td><em>sessionId</em></td>
          <tr>
      <td colspan=2>
      <td>int</td>
      <td><em>type</em></td>
      <tr>
        <td colspan=2></td><td>int</td>
        <td colspan=2><em>state</em></td>
      </tr>
      <tr>
        <td colspan=2></td><td>)</td>
        <td colspan=2></td>
      </tr>
    </tr>
  </table>
  <p>用于保存视频电话事件的信息。</p>
  <dt>属性</dt><dd>
    <table>
      <tr><td>sessionId</td><td>String</td><td>视频电话的唯一ID</td></tr>
      <tr>
        <td>type</td><td>int</td><td><li>CallEventModel.TYPE_INCOMING - 来电</li><li>CallEventModel.TYPE_OUTGOING - 去电</li></td>
      </tr>
      <tr>
        <td>state</td><td>int</td><td><li>CallEventModel.STATE_STARTED - 视频电话开始</li><li>CallEventModel.STATE_ENDED - 视频电话结束</li></td>
      </tr>
  </table>
    </dd></td></tr></table>
</dl>
