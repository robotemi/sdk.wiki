
## 概要
Be With Me 又名跟随模式，是让temi去搜索站在他前面的人，并锁定然后开始跟随人体的移动。通常，用户会轻拍temi的顶部硬件按钮或语音指令让temi跟随自己，当然你也可以通过使用SDK，用编程的方式触发此功能。temi也可以有限制性跟随，在这种情况下temi的跟随只局限于转身（不在充电桩上时）和头部倾斜而没有其他移动。

## 应用
1. 用 [beWithMe()](https://github.com/robotemi/sdk/wiki/Follow_chn#beWithMe) 方法来 <b>开始跟随模式</b> 。
2. 用 [constraintBeWith()](https://github.com/robotemi/sdk/wiki/Follow_chn#constraintBeWith) 方法来 <b>开始限制性跟随模式</b> 。
3. 用 [addOnBeWithMeStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow_chn#addOnBeWithMeStatusChangedListener) 方法来添加 [OnBeWithMeStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow_chn#OnBeWithMeStatusChangedListener) 监听器以监听跟随模式的状态变化。
4. 用 [removeOnBeWithMeStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Follow_chn#removeOnBeWithMeStatusChangedListener) 方法来移除这个监听器以停止监听跟随模式的状态变化。
5. 用 [addOnConstraintBeWithStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow_chn#addOnConstraintBeWithStatusChangedListener) 方法来添加 [OnConstraintBeWithStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow_chn#onConstraintBeWithStatusChangedListener) 监听器以监听限制性跟随模式的状态变化。
6. 用 [removeOnConstraintBeWithStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Follow_chn#removeOnConstraintBeWithStatusChangedListener) 方法来移除监听器以停止监听限制性跟随模式的状态变化。

## 方法
以下是你可以通过SDK使用的有关跟随模式的方法接口详情。
<dl>
  <table>
    <tr>
      <td width=10%>
        <h3 id="beWithMe">◆&nbsp;</span>跟随模式</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.beWithMe</td>
            <td>(</td>
            <td>)</td>
            </td>
            <td><span>void</span></td>
          </tr>
        </table>
        <p>用这个方法可以手动调用跟随模式。跟随模式是一种状态，在这种状态下temi会搜索站在其前方的人，一旦搜索到便锁定并开始跟随，直到temi收到终止跟随的指令。</p>
        <dt>返回值</dt>
        <dd><li>无返回值。</li></dd>
        <dt>异常</dt>
        <dd>
          <table>
            <tbody>
              <tr>
                <td>RemoteException</td>
                <td>启动跟随模式失败</td>
              </tr>
            </tbody>
          </table>
        </dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td width=10%>
        <h3 id="constraintBeWith">◆&nbsp;</span>限制性跟随</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.constraintBeWith</td>
            <td>(</td>
            <td>)</td>
            </td>
            <td><span>void</span>  </td>
          </tr>
        </table>
        <p>用这个方法可以手动调用限制性跟随模式。 约束跟随模式是一种状态，在这种状态下，temi搜索站在它前面的人，一旦发现，它就会锁定他们的移动，直到收到其他指令。与常规跟随模式不同，在限制性跟随模式下，temi只在当前的位置上倾斜头部和转身而不离开当前位置。</p>
        <dt>返回值</dt>
        <dd><li>无返回值。</li></dd>
        <br>
        <dt>异常</dt>
        <dd>
          <table>
            <tbody>
              <tr>
                <td>RemoteException</td>
                <td>限制性跟随错误</td>
              </tr>
            </tbody>
          </table>
        </dd>
      </td>
    </tr>
  </table>
</dl>

***

## 监听器
以下是有关监听跟随模式状态变化的详细信息。
<dl>
  <table>
    <tr>
      <td>
        <h3 id="addOnBeWithMeStatusChangedListener">◆&nbsp;</span>添加跟随模式监听器</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addOnBeWithMeStatusChangedListener</td>
                      <td>(</td>
                      <td>OnBeWithMeStatusChangedListener&nbsp;</td>
                      <td><em>listener</em></td>
                    </tr>
                    <tr>
                      <td></td>
                      <td>)</td>
                    </tr>
                  </tbody>
                </table>
              </td>
              <td><span>void</span></td>
            </tr>
          </tbody>
        </table>
        <p>用这个方法添加可以监听跟随模式中状态变化的监听器。</p>
        <dt>参数</dt>
        <table>
          <tbody>
            <tr>
              <td>listener</td>
              <td>一个有空返回值方法 onBeWithMeStatusChanged(String status) 的 <a href="https://github.com/robotemi/sdk/wiki/Follow_chn#onBeWithMeStatusChangedListener">OnBeWithMeStatusChangedListener</a>  类型的监听器对象，当跟随模式过程中状态发生变化时会回调这个方法，并回传状态信息。更多状态相关信息请点击上述链接查看。</td>
            </tr>
          </tbody>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="removeOnBeWithMeStatusChangedListener">◆&nbsp;</span>移除跟随模式监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnBeWithMeStatusChangedListener</td>
                  <td>(</td>
                  <td>OnBeWithMeStatusChangedListener&nbsp;</td>
                  <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td><span>void</span></td>
          </tr>
        </table>
        <p>用这个方法来移除一个指定的跟随模式状态变化监听器。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>你要从已添加注册监听器列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Follow_chn#onBeWithMeStatusChangedListener">OnBeWithMeStatusChangedListener</a> 监听器</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="addOnConstraintBeWithStatusChangedListener">◆&nbsp;</span>添加限制性跟随监听器</h3>
        <table>
          <tbody>
            <tr>
              <td>
                <table>
                  <tbody>
                    <tr>
                      <td>com.robotemi.sdk.Robot.addOnConstraintBeWithStatusChangedListener</td>
                      <td>(</td>
                      <td>OnConstraintBeWithStatusChangedListener&nbsp;</td>
                      <td><em>listener</em></td>
                    </tr>
                    <tr>
                      <td></td>
                      <td>)</td>
                    </tr>
                  </tbody>
                </table>
              </td>
              <td><span>void</span></td>
            </tr>
          </tbody>
        </table>
        <p>用这个方法添加可以监听temi限制性跟随模式下状态变化的监听器。</p>
        <dt>参数</dt>
        <table>
          <tbody>
            <tr>
              <td>listener</td>
              <td>一个有空返回值方法 onConstraintBeWithStatusChanged(boolean isConstraint) 的 <a href="https://github.com/robotemi/sdk/wiki/Follow_chn#onConstraintBeWithStatusChangedListener">OnConstraintBeWithStatusChangedListener</a> 类型的监听器对象，当限制性跟随过程中状态发生变化时会回调这个返回，并回传限制性跟随的状态信息。更多状态相关信息请点击上述链接查看。</td>
            </tr>
          </tbody>
        </table>
        <dt>返回值</dt>
        <dd>无返回值</dd>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="removeOnConstraintBeWithStatusChangedListener">◆&nbsp;</span>移除限制性跟随监听器</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnConstraintBeWithStatusChangedListener</td>
                  <td>(</td>
                  <td>OnConstraintBeWithStatusChangedListener&nbsp;</td>
                  <td><em>listener</em></td>
                </tr>
                <tr>
                  <td></td>
                  <td>)</td>
                </tr>
              </table>
            </td>
            <td><span>void</span></td>
          </tr>
        </table>
        <p>使用这个方法来移除一个指定的限制性跟随状态变化的监听器。</p>
        <dt>参数</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>你要从已添加注册监听器列表中移除的这个 <a href="https://github.com/robotemi/sdk/wiki/Follow_chn#onConstraintBeWithStatusChangedListener">OnConstraintBeWithStatusChangedListener</a> 监听器</td>
          </tr>
        </table>
        <dt>返回值</dt>
        <dd>无返回值。</dd>
      </td>
    </tr>
  </table>
</dl>

***

## 模型
以下是跟随模式相关方法中用到的模型。
<dl>
  <table>
    <tr>
      <td>
      <h3 id="onBeWithMeStatusChangedListener">◆&nbsp;跟随模式下的状态变化监听器</h3>
      <dt>接口</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnBeWithMeStatusChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td>void</td><td>onBeWithMeStatusChanged</td>
            <td>(</td>
            <td>String</td>
            <td><em>status</em></td>
            <td>)</td>
          </tr>
          <tr>
            <td></td>
            <td colspan=5>}</td>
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
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
      <h3 id="onConstraintBeWithStatusChangedListener">◆&nbsp; 限制性跟随模式下的状态变化监听器</h3>
      <dt>接口</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.onConstraintBeWithStatusChangedListener</td>
            <td colspan=5>{</td>
          </tr>
          <tr>
            <td>void</td><td>onConstraintBeWithStatusChanged</td>
            <td>(</td>
            <td>boolean</td>
            <td><em>isConstraint</em></td>
            <td>)</td>
          </tr>
          <tr>
            <td></td>
            <td colspan=5>}</td>
          </tr>
        </table>
        <p>在你的上下文中实现这个监听器接口，并重写接口中的方法以获取限制性跟随过程中的最新状态信息。限制性跟随模式中可能的状态为（括号中的值为返回的实际字符串值）
          <li>true - temi 在限制性跟随模式下并且正在跟随</li>
          <li>false - temi 不在限制性跟随模式下</li>
        </p>
      </td>
    </tr>
  </table>
</dl>
