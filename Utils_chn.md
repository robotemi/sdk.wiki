## 概要
在这一页，我们将会概述SDK中所有的Util方法。

***

## 方法
在SDK中提供了以下这些实用的方法。
1. 用 [getSerialNumber()](https://github.com/robotemi/sdk/wiki/Utils_chn#getSerialNumber) 方法来获取temi的 **序列号** 。
2. 用 [getBatteryData()](https://github.com/robotemi/sdk/wiki/Utils_chn#getBatteryData) 方法来获取temi的 **电池** 信息
3. 用 [showTopBar()](https://github.com/robotemi/sdk/wiki/Utils_chn#showTopBar) 和 [hideTopBar()](https://github.com/robotemi/sdk/wiki/Utils_chn#hideTopBar) 方法来显示和隐藏temi的顶部栏 **Tob Bar** 。
4. 用 [privacyMode](https://github.com/robotemi/sdk/wiki/Utils_chn#privacyMode) 属性的 `getter` 和 `setter` 方法获取或开（关）temi的 **隐私模式** 。
5. 用 [addOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils_chn#addOnBatteryStatusChangedListener) 方法来注册添加可以监听 **电池状态变化** 的 [OnBatteryStatusChangedListener](https://github.com/robotemi/sdk/wiki/Utils_chn#onBatteryStatusChangedListener) 类型的监听器。
6. 用 [removeOnBatteryStatusChangedListener(OnBatteryStatusChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils_chn#removeOnBatteryStatusChangedListener) 方法来移除监听器以停止对电池状态变化的监听。
7. 用 [addOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils_chn#addOnPrivacyModeStateChangedListener) 方法来注册添加可以监听 **隐私模式状态变化** 的 [OnPrivacyModeChangedListener](https://github.com/robotemi/sdk/wiki/Utils_chn#onPrivacyModeChangedListener) 类型的监听器。
8. 用 [removeOnPrivacyModeStateChangedListener(OnPrivacyModeChangedListener listener)](https://github.com/robotemi/sdk/wiki/Utils_chn#removeOnPrivacyModeStateChangedListener) 方法来移除监听器以停止对隐私模式状态变化的监听。
9. 用 [isHardButtonsDiabled](https://github.com/robotemi/sdk/wiki/Utils_chn#hardButtonsDisabled) 属性的 `getter` 和 `setter` 方法获取或禁用（开启）temi的 **硬件按钮** 。
10. 用 [getLauncherVersion()](https://github.com/robotemi/sdk/wiki/Utils_chn#getLauncherVersion) 方法来获取 **Launcher** 的版本名。
11. 用 [getRoboxVersion()](https://github.com/robotemi/sdk/wiki/Utils_chn#getRoboxVersion) 方法来获取 **Robox** 的版本名。
<dl>

<hr>

<table><tr><td width=10%>
<h3 id="getSerialNumber">◆&nbsp;</span>获取序列号</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.getSerialNumber</td>
<td>(</td>
<td>)</td>
</td>
<td><span>String</span>  </td>
</tr>
</tbody></table>
<p>用这个方法来获取temi的序列号。如果需要用一个唯一编号来标识你的temi，那么可以使用这个方法。</p>
<dt>返回值</dt><dd><li>String</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>获取序列号失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

***

<table><tr><td width=10%>
<h3 id="getBatteryData">◆&nbsp;</span>获取电池数据</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.getBatteryData</td>
<td>(</td>
<td>)</td>
</td>
<td><span><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#battery-data">BatteryData</a></span>  </td>
</tr>
</tbody></table>
<p>用这个方法可以请求获取temi的电池相关信息，信息包括剩余电量的百分比以及充电状态。</p>
<dt>返回值</dt><dd><li><a href="https://github.com/robotemi/sdk/wiki/Utils_chn#battery-data">BatteryData</a></li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>获取电池数据失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

***

<table><tr><td width=10%>
<h3 id="showTopBar">◆&nbsp;</span>显示顶部栏</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.showTopBar</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>用这个方法来显示Launcher中的顶部栏 Top Bar。</p>
<dt>返回值</dt><dd><li>无返回值</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>显示顶部栏失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

***

<table><tr><td width=10%>
<h3 id="hideTopBar">◆&nbsp;</span>隐藏顶部栏</h3>
<table>
<tr>
<td>com.robotemi.sdk.Robot.hideTopBar</td>
<td>(</td>
<td>)</td>
</td>
<td><span>void</span></td>
</tr>
</tbody></table>
<p>用这个方法可以隐藏Launcher的顶部栏 Top Bar。</p><dt>返回值</dt><dd><li>无返回值</li></dd>
<dt>异常</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>隐藏顶部栏失败</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

***

  <table>
    <tr>
      <td width=10%>
        <h3 id="privacyMode">◆&nbsp;</span>隐私模式</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.privacyMode</td>
                  <td>:</td>
                  <td>Boolean</td>
                  </td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>get()</td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>set(on)</td>
                </tr>
              </table>
            </td>
            <td>var</td>
          </tr>
        </table>
        <p>通过这个属性来获取隐私模式当前是否开启。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>Boolean</td>
            <td>设置为 <em>true</em> 来打开隐私模式，设置为<em>false</em> 来关闭隐私模式</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <table>
          <tr>
            <td><b>Getter</td>
            <td>Boolean</td>
            <td><em>true</em> 表示隐私模式已开启， <em>false</em> 表示已关闭</td>
          </tr>
        </table>
        <dt>异常</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>RemoteException</td>
            <td>togglePrivacyMode() 错误</td>
          </tr>
          <tr>
            <td><b>Getter</td>
            <td>RemoteException</td>
            <td>getPrivacyModeState() 错误</td>
          </tr>
        </table>
      </td>
    </tr>
  </table>

  ***

  <table>
    <tr>
      <td width=10%>
        <h3 id="hardButtonsDisabled">◆&nbsp;</span>硬件按钮</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.isHardButtonsDiabled</td>
                  <td>:</td>
                  <td>Boolean</td>
                  </td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>get()</td>
                </tr>
                <tr>
                  <td/>
                  <td colspan = 2>set(disable)</td>
                </tr>
              </table>
            </td>
            <td>var</td>
          </tr>
        </table>
        <p>通过这个属性来获取硬件按钮当前是否被禁用。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>Boolean</td>
            <td>设置为 <em>true</em> 来禁用硬件按钮，设置为<em>false</em> 来开启硬件按钮</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <table>
          <tr>
            <td><b>Getter</td>
            <td>Boolean</td>
            <td><em>true</em> 表示硬件按钮被禁用， <em>false</em> 表示被开启使用</td>
          </tr>
        </table>
        <dt>异常</dt>
        <table>
          <tr>
            <td><b>Setter</td>
            <td>RemoteException</td>
            <td>isHardButtonsEnabled()  错误</td>
          </tr>
          <tr>
            <td><b>Getter</td>
            <td>RemoteException</td>
            <td>isHardButtonsEnabled()  错误</td>
          </tr>
        </table>
      </td>
    </tr>
  </table>

  ***

  <table><tr><td width=10%>
  <h3 id="getLauncherVersion">◆&nbsp;</span>获取 Launcher 版本</h3>
  <table>
  <tr>
  <td>com.robotemi.sdk.Robot.getLauncherVersion</td>
  <td>(</td>
  <td>)</td>
  </td>
  <td><span>String</span></td>
  </tr>
  </tbody></table>
  <p>用这个方法来获取 Launcher 的版本。</p>
  <dt>返回值</dt><dd><li>String</li></dd>
  <dt>异常</dt><dd>
    <table class="exception">
      <tbody><tr><td class="paramname">RemoteException</td><td>getLauncherVersion() 错误</td></tr>
    </tbody></table>
    </dd>
  </dd></td></tr></table>

  ***

  <table><tr><td width=10%>
  <h3 id="getRoboxVersion">◆&nbsp;</span>获取 Robox 版本</h3>
  <table>
  <tr>
  <td>com.robotemi.sdk.Robot.getRoboxVersion</td>
  <td>(</td>
  <td>)</td>
  </td>
  <td><span>String</span></td>
  </tr>
  </tbody></table>
  <p>用这个方法来获取 Robox 的版本。</p>
  <dt>返回值</dt><dd><li>String</li></dd>
  <dt>异常</dt><dd>
    <table class="exception">
      <tbody><tr><td class="paramname">RemoteException</td><td>getRoboxVersion() 错误</td></tr>
    </tbody></table>
    </dd>
  </dd></td></tr></table>
</dl>

***
## 监听器
以下是工具相关的监听器详细信息。

<dl>

  <table>
    <tr>
      <td>
        <h3 id="addOnBatteryStatusChangedListener">◆&nbsp;</span>添加电池状态监听器</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addOnBatteryStatusChangedListener</td>
                      <td>(</td>
                      <td>OnBatteryStatusChangedListener&nbsp;</td>
                      <td><em>listener</em></td>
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
        <p>使用这个方法添加可以监听电池状态变化的监听器。</p>
        <dl>
          <dt>参数</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>listener</td>
                  <td>一个有会回传电池信息方法 onBatteryStatusChanged(BatteryData batteryData) 的 <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#onBatteryStatusChangedListener">OnBatteryStatusChangedListener</a> 类型的监听器对象<td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
        <h3 id="removeOnBatteryStatusChangedListener">◆&nbsp;移除电池状态监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnBatteryStatusChangedListener</td>
                  <td>(</td>
                    <td>OnBatteryStatusChangedListener&nbsp;</td>
                    <td><em>listener</em></td>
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
        <p>用这个方法来移除一个指定的电池状态监听器。</dt>
          <table>
            <tr>
              <td>listener</td>
              <td>你要从已注册监听器列表中移除的这个 (<a href="https://github.com/robotemi/sdk/wiki/Utils_chn#onBatteryStatusChangedListener">OnBatteryStatusChangedListener</a> 类型) 的监听器对象</td>
            </tr>
          </table>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
        <h3 id="addOnPrivacyModeStateChangedListener">◆&nbsp;</span>添加隐私模式状态变化监听器</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addOnPrivacyModeStateChangedListener</td>
                      <td>(</td>
                      <td>OnPrivacyModeChangedListener&nbsp;</td>
                      <td><em>listener</em></td>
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
        <p>使用这个方法添加可以监听隐私模式状态变化的监听器。
        </p>
        <dl>
          <dt>参数</dt>
          <dd>
            <table>
              <tbody>
                <tr>
                  <td>listener</td>
                  <td>一个有会回传temi隐私模式状态方法的  <a href="https://github.com/robotemi/sdk/wiki/Utils_chn#onBatteryStatusChangedListener">OnPrivacyModeChangedListener</a> 类型的监听器对象<td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
        <h3 id="removeOnPrivacyModeStateChangedListener">◆&nbsp;移除隐私模式状态变化监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnPrivacyModeStateChangedListener</td>
                  <td>(</td>
                    <td>OnPrivacyModeChangedListener&nbsp;</td>
                    <td><em>listener</em></td>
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
        <p>用这个方法来移除一个指定的隐私模式状态变化监听器。</p>
        <dt>参数</dt>
          <table>
            <tr>
              <td>listener</td>
              <td>你要从已注册监听器列表中移除的这个 (<a href="https://github.com/robotemi/sdk/wiki/Utils_chn#onPrivacyModeChangedListener">OnPrivacyModeChangedListener</a> 类型) 的监听器对象</td>
            </tr>
          </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
      </td>
    </tr>
  </table>
</dl>

<hr>

## 模型
以下是上述方法中用到的数据模型。
<dl>
  <table>
    <tr>
      <td>
        <h3 id="batteryData">◆&nbsp;电池数据</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.BatteryData</td>
            <td>create</td>
            <td>(</td>
            <td>int&nbsp;</td>
            <td><em>level</em></td>
          </tr>
          <tr>
            <td colspan=3>
            <td>boolean&nbsp;</td>
            <td><em>isCharging</em></td>
          </tr>
          <tr>
            <td colspan=2></td>
            <td>)</td>
            <td colspan=2></td>
          </tr>
        </table>
        <p>用于保存temi电池相关信息的对象。</p>
        <dt>属性</dt><dd>
        <table>
          <tr>
            <td>level</td>
            <td>int</td>
            <td>电池电量的百分比（1 ~ 100）%</td>
          </tr>
          <tr>
            <td>isCharging</td>
            <td>boolean</td>
            <td>如果temi正在充电其值为true否则为false</td>
          </tr>
       </table>
    </dd>
</td></tr></table>

<br>

  <table>
    <tr>  
      <td>
        <h3 id="batteryStatusListener">◆&nbsp;电池状态变化监听器</h3>
        <dt>接口</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnBatteryStatusChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td/>
            <td>onBatteryStatusChanged</td>
            <td>(</td>
            <td>BatteryData&nbsp;</td>
            <td><em>batteryData</em></td>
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
                  <td>batteryData</td>
                  <td>BatteryData 对象包含temi的电池信息</td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取电池状态变化信息。
        </p>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>  
      <td>
        <h3 id="onPrivacyModeChangedListener">◆&nbsp;隐私模式变化监听器</h3>
        <dt>接口</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnPrivacyModeChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td/>
            <td>onPrivacyModeChanged</td>
            <td>(</td>
            <td>boolean</td>
            <td><em>state</em></td>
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
                  <td>state</td>
                  <td>state 为 <em>true</em> 时表示隐私模式已开启，<em>flase</em> 表示已关闭</td>
                </tr>
              </tbody>
            </table>
          </dd>
        </dl>
        <p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取隐私模式状态变化。
        </p>
      </td>
    </tr>
  </table>

</dl>
