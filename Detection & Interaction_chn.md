## 概要
用户检测和用户交互是两个状态机，这两个状态机允许我们监听当一个人体是否被检测到以及用户是否正在和temi进行交互。

temi要开启欢迎模式才能使用这些状态机，请参考如下的集成说明。<br/>
在欢迎模式中，temi将：
- 不断地搜寻用户
- 在RGB相机框内0.8米的距离可以被识别
- 如果前方有1位以上的用户，则选择距离最近和在最中心的用户

如果Launcher处于没有用户交互和移动的状态一段时间后Launcher会返回桌面，这时temi将启动欢迎模式，并且你的技能可以通过此功能监听欢迎模式的状态事件，并根据这些事让temi做你想要它做的的事情。

有关检测和交互状态机的更多信息，请参阅下面的监听器部分。

**提示: 我们已经开发了一个可以满足大多数B2B需求的 [欢迎模式App](https://github.com/ROBOTEAM-HOME/temi-welcomingmode-b2b)，这个App可以为任何想用欢迎模式能力开发App的开发者提供一个比较好的参考。**

## 集成
要在你的技能中集成欢迎模式能力，那么需要完成以下步骤：
1. 首先你的技能必须是 [Kiosk 模式](https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn) 技能。请从 [这里](https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn) 学习如何配置 [Kiosk 模式](https://github.com/robotemi/sdk/wiki/Kiosk-Mode_chn) 技能。

2. 回到temi并打开 设置 -> 通用设定 -> 打开欢迎模式开关。

3. 返回桌面。

4. 编译并运行你的技能

## 应用
1. 用 [addOnDetectionStateChangedListener(OnDetectionStateChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#addOnDetectionStateChangedListener) 方法来添加注册 [OnDetectionStateChangedListener](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onDetectionStateChangedListener) 监听器以监听用户检测事件的变化。
2. 用 [removeDetectionStateChangedListener(OnDetectionStateChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#removeDetectionStateChangedListener) 方法来移除监听器以停止监听用户检测事件的变化。
3. 用 [addOnUserInteractionChangedListener(OnUserInteractionChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#addOnUserInteractionChangedListener) 方法来添加注册 [OnUserInteractionChangedListener](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onUserInteractionChangedListener) 监听器以监听用户交互状态的变化。
4. 用 [removeOnUserInteractionChangedListener(OnUserInteractionChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#removeOnUserInteractionChangedListener) 方法来移除监听器以停止监听用户交互事件的变化。

## 监听器
<dl>
  <table>
    <tr>
      <td>
        <h3 id="addOnDetectionStateChangedListener">◆&nbsp;</span>添加用户检测事件监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.addOnDetectionStateChangedListener</td>
                  <td>(</td>
                  <td>OnDetectionStateChangedListener&nbsp;</td>
                  <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>void</td>
          </tr>
        </table>
        <p>用这个方法来添加监听用户检测事件的监听器。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>一个有回传可代表用户检测事件状态的整型值方法 onDetectionStateChanged(@DetectionStatus state: Int) 的 <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onDetectionStateChangedListener">OnDetectionStateChangedListener</a> 类型的监听器对象。更多状态相关信息请点击上述链接查看。<td>
          </tr>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
        <br>
        <dt>最小SDK版本</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="removeDetectionStateChangedListener">◆&nbsp;</span>移除用户检测事件监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeDetectionStateChangedListener</td>
                  <td>(</td>
                  <td>OnDetectionStateChangedListener&nbsp;</td>
                  <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>void</td>
          </tr>
        </table>
        <p>用这个方法移除监听用户检测事件的监听器。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>你要从已注册监听列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onDetectionStateChangedListener">OnDetectionStateChangedListener</a> 类型的监听器对象</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
        <br>
        <dt>最小SDK版本</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="addOnUserInteractionChangedListener">◆&nbsp;</span>添加用户交互事件监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.addOnUserInteractionChangedListener</td>
                  <td>(</td>
                  <td>OnUserInteractionChangedListener&nbsp;</td>
                  <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>void</td>
          </tr>
        </table>
        <p>用这个方法来添加监听用户交互事件的监听器</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>一个有回传可指示用户是否在和temi交互的布尔值方法 onUserInteraction(boolean isInteracting) 的 <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onUserInteractionChangedListener">OnUserInteractionChangedListener</a> 类型的监听器对象。 更多状态相关信息请点击上述链接查看。</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
        <br>
        <dt>最小SDK版本</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="removeOnUserInteractionChangedListener">◆&nbsp;</span>移除用户交互事件监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnUserInteractionChangedListener</td>
                  <td>(</td>
                  <td>OnUserInteractionChangedListener&nbsp;</td>
                  <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td>void</td>
          </tr>
        </table>
        <p>用这个方法来移除监听用户交互事件的监听器。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>你要从已注册监听列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction_chn#onUserInteractionChangedListener">OnUserInteractionChangedListener</a> 类型的监听器对象</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
        <br>
        <dt>最小SDK版本</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>
</dl>

## 模型

下面是有关上述监听器用到的模型详细信息。
<dl>
  <table>
    <tr>
      <td>
        <h3 id="onDetectionStateChangedListener">◆&nbsp;用户检测事件监听器</h3>
        <dt>接口</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnDetectionStateChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td>void</td>
            <td>onDetectionStateChanged</td>
            <td>(</td>
            <td>@DetectionStatus int</td>
            <td><em>state</em></td>
            <td>)</td>
          </tr>
          <tr>
            <td/><td colspan=5>}</td>
          </tr>
        </table>
        <p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取用户检测事件的最新状态信息。 用户检测事件可能存在的值 (括号中的值是将返回的实际整型值) :
          <li>DETECTED (2) - 人体被检测到</li>
          <li>LOST (1) - 检测到的目标丢失</li>
          <li>IDLE (0) - 自上次检测到的目标丢失后，未检测到新目标超过10秒</li>
        </p>
        <br>
        <dt>最小SDK版本</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <br/>

  <table>
    <tr>
      <td>
        <h3 id="onUserInteractionChangedListener">◆ 用户交互事件监听器</h3>
        <dt>接口</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnUserInteractionChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td>void</td>
            <td>onUserInteraction</td>
            <td>(</td>
            <td>boolean</td>
            <td><em>isInteracting</em></td>
            <td>)</td>
          </tr>
          <tr>
            <td/><td colspan=5>}</td>
          </tr>
        </table>
        <p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取用户交互事件的最新状态信息。 正在交互将会返回 true 否则为 false。如果满足以下条件之一，用户交互状态机将激活：
          <li>检测到用户</li>
          <li>用户正在通过触摸屏幕或语音与temi交互，或正在进行远程控制（视频通话）</li>
          <li>temi正在行动中</li>
        </p>
        <br>
        <dt>最小SDK版本</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>
</dl>
