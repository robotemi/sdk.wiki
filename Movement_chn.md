## 概要
关于移动主要有两个案例，第一个是跟随模式，第二个是手动控制temi移动。SDK提供了允许开发者同时处理两个部分的一些方法接口。跟随（又叫跟我一起）模式会让temi搜索站在它前方的人并锁定他，然后跟着他移动。通常用户会触摸temi头部的硬件长条按钮或者通过语音指令让temi跟随他，当然你也可以通过我们的SDK用代码去触发跟随功能。手动控制移动实际上是temi远程控制中使用的一个方法集合，这个方法可以让用户手动控制temi的移动，下面会对这些移动做进一步详细说明。

## 应用
1. 用 [beWithMe()](https://github.com/robotemi/sdk/wiki/Movement_chn#beWithMe) 方法来启动跟随模式。
2. 用 [skidJoy()](https://github.com/robotemi/sdk/wiki/Movement_chn#skidJoy) 方法来手动操纵temi移动。
3. 用 [turnBy()](https://github.com/robotemi/sdk/wiki/Movement_chn#turnBy) 方法来让temi按指定的角度转身。
4. 用 [tiltAngle()](https://github.com/robotemi/sdk/wiki/Movement_chn#tiltAngle) 方法来让temi的头部倾斜到指定的角度。
5. 用 [tiltBy()](https://github.com/robotemi/sdk/wiki/Movement_chn#tiltBy) 方法来让temi的头部在现在的基础上再倾斜指定的角度。
6. 用 [stopMovement()](https://github.com/robotemi/sdk/wiki/Movement_chn#stopMovement)方法来让temi停止所有的移动。
7. 用 [addOnBeWithMeStatusChangedListener](https://github.com/robotemi/sdk/wiki/Movement_chn#addOnBeWithMeStatusChangedListener) 方法来添加 [OnBeWithMeStatusChangedListener](https://github.com/robotemi/sdk/wiki/Movement_chn#OnBeWithMeStatusChangedListener) 监听器以监听跟随模式下的状态变化。
8. 用 [removeOnBeWithMeStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Movement_chn#removeOnBeWithMeStatusChangedListener) 方法来移除对跟随模式下状态变化的监听。

***

## 方法
以下是你可以通过SDK使用的有关移动以及跟随的方法接口详情。
<dl>
<table><tr><td width=10%>
<h3 id="beWithMe">◆&nbsp;</span>跟随模式</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.beWithMe</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>用这个方法可以手动调用跟随模式。跟随模式是一种状态，在这种状态下temi会搜索站在其前方的人，一旦搜索到便锁定并开始跟随，直到temi收到终止跟随的指令。</p>
<dt>返回值</dt><dd><li>无返回值。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>启动跟随失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="skidJoy">◆&nbsp;</span>Joystick</h3>
<table><tr>
  <td>
      <table>
<tr>
          <td>com.robotemi.sdk.Robot.skidJoy</td>
          <td>(</td>
          <td>float&nbsp;</td>
          <td><em>x</em></td>
        </tr>
<tr>
<td colspan=2></td>
          <td>float&nbsp;</td>
          <td><em>y</em></td>
        </tr>
        <tr>
          <td></td>
          <td colspan=3>)</td>
        </tr>
</table>
  </td>
  <td>
<span>void</span>  </td>
  </tr>
</table>

<p>用这个方法以与视频通话中类似的方式手动让temi在其轴线移动。</p>
<dt>参数</dt><dd>
  <table>
    <tbody><tr><td>x</td><td>线速度，取值范围是 -1 ~ 1</td></tr>
<tr><td>y</td><td>角速度，取值范围是 -1 ~ 1</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>无返回值。</li></dd>
<dt>异常</dt><dd>
  <table>
    <tbody><tr><td class="paramname">RemoteException</td><td>skidJoy()失败</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>注意</dt><dd><li>使用下图可以更好的理解temi的坐标系。</li>
<li>最好使用1和-1。</li>
<li>为了获得最佳效果，建议在每个命令之间至少留出500ms的缓冲时间</li>
<li>因为后部传感器较少，为了降低机器损坏的风险，后退时会比前进时的速度小。</li>
</dd>

<dt>例子</dt><dd><li>前进 - robot.skidJoy(1,0) 持续调用直到前进至你想要它直线到达的位置。</li>
<li>向左转 - robot.skidJoy(0,1) 持续调用直到转到你想要的方位。
</dd>
<p><img src="https://github.com/robotemi/sdk/blob/master/images/Unknown.png"></p>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="turnBy">◆&nbsp;</span>转身</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.turnBy</td>
<td>(</td>
<td>int&nbsp;</td>
          <td><em>degrees</em></td>
<td>)</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>用这个方法让temi转身指定的角度。</p>
<dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>degrees</td><td>你要temi转身的角度</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>无返回值。</li></dd>
<dt>异常</dt><dd>
  <table>
    <tbody><tr><td class="paramname">RemoteException</td><td>转身失败</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>注意</dt><dd><li>向 <b>左</b> 转用正（+）角度值, 向 <b>右</b> 转用负（-）角度值。</li>
</dd>
</td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="tiltAngle">◆&nbsp;</span>让头部倾斜到指定角度</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.tiltAngle</td>
<td>(</td>
<td>int&nbsp;</td>
          <td><em>degrees</em></td>
<td>)</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>用这个方法可以将temi的头部倾斜到一个指定的角度（绝对角度）。</p>
<dt>参数</dt><dd>
  <table>
    <tbody><tr><td>degrees</td><td>你要temi的头部倾斜的角度，取值范围为 -25 ~ 55</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>无返回值</li></dd>
<dt>异常</dt><dd>
  <table>
    <tbody><tr><td class="paramname">RemoteException</td><td>倾斜头部失败</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>注意</dt><dd><li>temi头部的倾斜角度取值范围为 -25 ~ 55，-25度意味着temi会一直向下看，+55度则意味着temi会一直向上看。</li>
<li>0度则意味着temi会直视前方。</li>
</dd>
</td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="tiltBy">◆&nbsp;</span>让头部倾斜一定的角度</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.tiltBy</td>
<td>(</td>
<td>int&nbsp;</td>
          <td><em>degrees</em></td>
<td>)</td>
<td><span>void</span>  </td>
</tr>
</tbody></table>
<p>用这个方法可以让temi的头部在当前的角度基础上再倾斜指定的角度（相对角度）。</p>
<dt>参数</dt><dd>
  <table>
    <tbody><tr><td>degrees</td><td>你要temi继续倾斜的角度值</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>无返回值。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>倾斜失败</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>注意</dt><dd><li>temi头部的倾斜角度取值范围为 -25 ~ 55，-25度意味着temi会一直向下看，+55度则意味着temi会一直向上看。</li>
<li>0度则意味着temi会直视前方。</li>
<li>建议用这个方法进行较小角度的调整，而不要进行较大的角度调整。如果一定要进行大角度调整请使用 <a href="https://github.com/robotemi/sdk/wiki/Movement_chn#tiltAngle">tiltAngle()</a> 方法代替。</li>
</dd>
</td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="stopMovement">◆&nbsp;</span>停止移动</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.stopMovement</td>
<td>(</td>
<td>)</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>用这个方法让temi停止移动。</p>
<dt>返回值</dt><dd><li>无返回值。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>停止移动失败</td></tr>
  </tbody></table>
  </dd>
</dd>
<dt>注意</dt><dd><li>可以通过这个方法终止上述的任何移动动作。</li>
<li>也可以通过这个方法来终止 <a href="https://github.com/robotemi/sdk/wiki/Locations_chn#go-to-location">goTo</a> 命令。</li>
</dd>
</td></tr></table>
</dl>

***

## 监听接口
以下是有关监听移动状态变化的详细信息。
<dl>
<table><tr><td>
<h3 id="addOnBeWithMeStatusChangedListener">◆&nbsp;</span>添加跟随模式监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnBeWithMeStatusChangedListener</td>
          <td>(</td>
          <td>OnBeWithMeStatusChangedListener&nbsp;</td>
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
<p>用这个方法添加可以监听跟随模式中状态变化的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onBeWithMeStatusChanged(String status) 的 <a href="https://github.com/robotemi/sdk/wiki/Movement_chn#onBeWithMeStatusChangedListener">OnBeWithMeStatusChangedListener</a>  类型的监听器对象，当跟随模式过程中状态发生变化时会回调这个方法，并回传状态信息。更多状态相关信息请点击上述链接查看。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="removeOnGoToLocationStatusChangedListener">◆&nbsp;</span>移除跟随模式监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnGoToLocationStatusChangedListener</td>
          <td>(</td>
          <td>OnBeWithMeStatusChangedListener&nbsp;</td>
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
<p>用这个方法来移除一个指定的跟随模式状态变化监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已添加注册监听器列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Movement#onBeWithMeStatusChangedListener">OnBeWithMeStatusChangedListener</a> 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="addOnGoToLocationStatusChangedListener">◆&nbsp;</span>添加goTo地点监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnGoToLocationStatusChangedListener</td>
          <td>(</td>
          <td>OnGoToLocationStatusChangedListener&nbsp;</td>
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
<p>使用这个方法添加可以监听goTo导航前往特定地点过程中状态变化的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onGoToLocationStatusChanged(String location, String status, int descriptionId, String description) 的<a href="https://github.com/robotemi/sdk/wiki/Locations_chn#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> 类型的监听器对象，当goTo过程中状态发生变化时会回调它的这个方法。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>

<dt>注意</dt><dd><li>查看 <a href="https://github.com/robotemi/sdk/wiki/Locations_chn#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> 了解更多关于goTo过程中不同的状态。</li>
</td></tr></table></dd>

<hr>

<table><tr><td>
<h3 id="removeOnGoToLocationStatusChangedListener">◆&nbsp;</span>移除goTo地点的监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnGoToLocationStatusChangedListener</td>
          <td>(</td>
          <td>OnGoToLocationStatusChangedListener&nbsp;</td>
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
<p>使用这个方法来移除一个指定的goTo地点状态变化的监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已注册监听器列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Locations_chn#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。</dd></dl>
</td></tr></table>
</dd>

</dl>


## 模型
以下是移动相关方法中用到的模型。
<dl>
<table><tr><td>
<h3 id="onBeWithMeStatusChangedListener">◆&nbsp;跟随模式下的状态变化监听器</h3>
<dt>接口</dt>
<table>
 <tr>
          <td>com.robotemi.sdk.listeners.OnBeWithMeStatusChangedListener</td><td colspan=5>{</td>
<tr>
<td>void</td><td>onBeWithMeStatusChanged</td>
          <td>(</td>
          <td>String</td>
          <td><em>status</em></td>
<td>)</td><tr><td></td><td colspan=5>}</td>
  </tr>
</table>
<p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取跟随过程中的最新状态信息。跟随模式中可能的状态为（括号中的值为返回的实际字符串值）：
<li>ABORT("abort") - 用户或temi终止跟随指令</li>
<li>CALCULATING("calculating") - temi被障碍物挡住并试图计算出绕过障碍物的路线</li>
<li>SEARCH("search") - 跟随模式开启并正在搜索要跟随的人体</li>
<li>START("start") - temi找到要跟随的人并开始跟随</li>
<li>TRACK("track") - temi正在跟随</li>
<li>OBSTACLE_DETECTED ("obstacle detected") - temi检测到障碍物</li>
</p>
</td></tr></table></dd>
</dl>
