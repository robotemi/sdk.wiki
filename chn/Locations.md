## 概要
关于位置地点，主要有两个部分。第一个是地点位置管理，第二个是地点位置导航。 SDK提供了允许开发者同时处理两个部分的一些方法接口。地点位置管理部分可以让你通过保存、删除、获取以及监听地点列表变化来管理控制地点；而地点位置导航则可以让temi前往到其中的某一个地点并监听导航过程中的状态信息变化。

## 应用
1. 使用 [saveLocation()](https://github.com/robotemi/sdk/wiki/chn/Locations#saveLocation) 方法来 <b>保存</b> 一个地点。
2. 使用 [deleteLocation()](https://github.com/robotemi/sdk/wiki/chn/Locations#deleteLocation) 方法来 <b>删除</b> 一个地点。
3. 使用 [getLocations()](https://github.com/robotemi/sdk/wiki/chn/Locations#getLocations) 方法来 <b>获取所有地点</b> 。
4. 使用 [goTo()](https://github.com/robotemi/sdk/wiki/chn/Locations#goTo) 方法来执行 <b>goTo</b> 指令让temi前往某一个指定的地点。
5. 使用 [addOnLocationsUpdatedListener](https://github.com/robotemi/sdk/wiki/chn/Locations#addOnLocationsUpdatedListener) 方法添加 [OnLocationsUpdatedListener()](https://github.com/robotemi/sdk/wiki/chn/Locations#onLocationsUpdatedListener) 监听接口来监听 <b>地点列表的变化</b>
6. 使用 [removeOnLocationsUpdateListener()](https://github.com/robotemi/sdk/wiki/chn/Locations#removeOnLocationsUpdateListener) 方法来移除监听接口从而停止监听位置集合的变化。
7. 使用 [addOnGoToLocationStatusChangedListener](https://github.com/robotemi/sdk/wiki/chn/Locations#addOnGoToLocationStatusChangedListener) 方法添加[OnGoToLocationStatusChangedListener](https://github.com/robotemi/sdk/wiki/chn/Locations#onGoToLocationStatusChangedListener) 监听接口来监听goTo导航时的状态变化。
8. 使用 [removeOnGoToLocationStatusChangedListener()](https://github.com/robotemi/sdk/wiki/chn/Locations#removeOnGoToLocationStatusChangedListener) 方法来移除监听接口从而停止监听goTo导航时的状态变化。

***

## 地点方法
以下是你可以从SDK中使用到的地点相关的方法细节。
<dl>
<table><tr><td width=10%>
<h3 id="saveLocation">◆&nbsp;</span>保存地点</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.saveLocation</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>name</em></td>
<td>)</td>

  </td>
  <td>
<span>boolean</span>  </td>
  </tr>
</tbody></table>
<p>用这个方法来给temi保存一个新地点。 <br>将temi带到你想要保存的地点，并给这个地点起个名字，系统将会自动提取当前的位置坐标并传入到保存地点的请求中。</p><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>name</td><td>你要保存的位置名称的字符串值</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>返回true为保存地点成功否则保存失败。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>保存地点失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="deleteLocation">◆&nbsp;</span>删除地点</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.deleteLocation</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>name</em></td>
<td>)</td>

  </td>
  <td>
<span>boolean</span>  </td>
  </tr>
</tbody></table>
<p>使用这个方法来删除地点。</p><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>name</td><td>你要删除的地点名称的字符串值</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>返回true为删除地点成功否则删除失败。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>删除地点失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="getLocations">◆&nbsp;</span>获取所有地点</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.getLocations</td>
          <td>(</td>
<td>)</td>

  </td>
  <td>
<span>List&lt;String&gt;</span>  </td>
  </tr>
</tbody></table>
<p>使用这个方法来获取以保存的地点列表。</p>
<dt>返回值</dt><dd><li>字符串格式的地点名称列表。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>获取地点失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="goTo">◆&nbsp;</span>前往某个地点</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.goTo</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>location</em></td>
<td>)</td>

  </td>
  <td>
<span>void</span>  </td>
  </tr>
</tbody></table>
<p>使用这个方法让temi前往一个已保存的地点。</p><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>location</td><td>你要temi前往的地点名称的字符串值</td></tr></tbody></table>
  </dd>
<dt>返回值</dt><dd><li>无返回值。</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>执行goTo失败</td></tr>
  </tbody></table>
  </dd>
<dt>注意</dt><dd><li>建议获取地点列表，并从列表中获取一个地点作为参数传入上述方法，以避免地点名称不准确的问题。</li>
<li>使用 <a href="https://github.com/robotemi/sdk/wiki/chn/Movement#stop-movement">stopMovement()</a> 方法来中断goTo指令。</li></dd>
</dd></td></tr></table></dl>

***

## 地点监听接口
以下是关于如何监听地点相关变化的详细信息。
<dl>
<table><tr><td>
<h3 id="addOnLocationsUpdatedListener">◆&nbsp;</span>添加地点更新监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.addOnLocationsUpdatedListener</td>
          <td>(</td>
          <td>OnLocationsUpdatedListener&nbsp;</td>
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
<p>使用这个方法添加一个监听器来监听地点的变化。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onLocationsUpdated(List<String> locations) 的 <a href="https://github.com/robotemi/sdk/wiki/chn/Locations#onLocationsUpdatedListener">OnLocationsUpdatedListener</a> 类型的监听器对象，当地点列表发生变化时会回调它的这个方法，并回传新的地点列表到这个方法中。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="removeOnLocationsUpdateListener">◆&nbsp;</span>移除地点变化监听器</h3>
<table>
  <tbody><tr>
  <td>
      <table>
        <tbody><tr>
          <td>com.robotemi.sdk.Robot.removeOnLocationsUpdateListener</td>
          <td>(</td>
          <td>OnLocationsUpdatedListener&nbsp;</td>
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
<p>使用这个方法来移除一个指定的地点变化监听器。</p>
<dl><dt>参数</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>你要从已注册监听器列表中移除这个 <a href="https://github.com/robotemi/sdk/wiki/chn/Locations#onLocationsUpdatedListener">OnLocationsUpdatedListener</a> 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值 </dd></dl>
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
    <tbody><tr><td>listener</td><td>一个有空返回值方法 onGoToLocationStatusChanged(String location, String status, int descriptionId, String description) 的<a href="https://github.com/robotemi/sdk/wiki/chn/Locations#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> 类型的监听器对象，当goTo过程中状态发生变化时会回调它的这个方法。</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值。 </dd></dl>

<dt>注意</dt><dd><li>查看 <a href="https://github.com/robotemi/sdk/wiki/chn/Locations#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> 了解更多关于goTo过程中不同的状态。</li>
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
    <tbody><tr><td>listener</td><td>你要从已注册监听器列表中移除这个 <a href="https://github.com/robotemi/sdk/wiki/chn/Locations#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> 监听器</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>返回值</dt><dd>无返回值 </dd></dl>
</td></tr></table>
</dd>

</dl>


## 地点模型
以下是地点相关的方法中使用到的模型的详细信息。
<dl>
<table><tr><td>
<h3 id="onLocationsUpdatedListener">◆&nbsp;地点更新监听器</h3>
<dt>接口</dt>
<table>
 <tr>
          <td>com.robotemi.sdk.listeners.OnLocationsUpdatedListener</td><td colspan=5>{</td>
<tr>
<td>void</td><td>onLocationsUpdated</td>
          <td>(</td>
          <td>List&lt;String&gt;&nbsp;</td>
          <td><em>locations</em></td>
<td>)</td><tr><td></td><td colspan=5>}</td>
  </tr>
</table>
<p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取每次地点更新后的地点列表。</p>
<dt>注意</dt><dd><li>地点更新监听器中的方法不仅会在使用SDK接口更新地时被调用，还会在用户直接从temi的Launcher中对地点操作后被调用。</li>
</td></tr></table></dd>

<hr>

<table><tr><td>
<h3 id="onGoToLocationStatusChangedListener">◆&nbsp;Go To 地点过程中状态变化监听器</h3>
<dt>接口</dt>
<table>
 <tr>
          <td>com.robotemi.sdk.listeners.OnGoToLocationStatusChangedListener</td><td colspan=5>{</td>
<tr>
<td>void</td><td>onGoToLocationStatusChanged</td>
          <td>(</td>
          <td>String&nbsp;</td>
          <td><em>location</em></td>
<tr>
<td colspan=3>          <td>@GoToLocationStatus String&nbsp;</td>
          <td><em>status</em></td></tr>
<tr>
<td colspan=3>          <td>Int&nbsp;</td>
          <td><em>descriptionId</em></td></tr>
<tr>
<td colspan=3>          <td>String&nbsp;</td>
          <td><em>description</em></td>
<tr><td colspan=2></td><td>)</td> <td colspan=2></td>    </tr><tr><td></td><td colspan=5>}</td></tr>
  </tr>
</table>
<p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取goTo地点过程中的状态信息</p>
<dt>参数</dt><dd>
  <table>
<tr><td>location</td><td>String</td><td>goTo的目的地点名称</td></tr>
<tr><td>status</td><td>Status</td><td>类型为 StringDef @GoToLocationStatus 的状态通过以下字符串传达常规的导航状态<br>
START("start") - temi导航开始
<br>
        CALCULATING("calculating") - temi正在计算规划前往目的地的路线
<br>        GOING("going") - temi路线规划完成并正在前往目的地点
    <br>    COMPLETE("complete") - temi到达目的地点
        <br>ABORT("abort") - 由于description参数中描述的原因temi终止了导航
        </td></tr>
<tr><td>descriptionId</td><td>int</td><td>状态描述的数字代码</td></tr>
<tr><td>description</td><td>String</td><td>详细的导航状态介绍（障碍物信息）</td></tr>
</table>
  </dd>
</dl>
