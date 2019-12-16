
## Overview
Be With Me AKA Follow Mode tells temi to search for a person that is standing next to it, lock on and then follow it's movement. Generally, a user would click on temi's top hard button or verbally ask temi to follow them, however, with the SDK you can trigger this feature programatically. temi also has the option to constraint follow, in this case temi tracks only on its axis using turn and tilt but with no movement.

## Applications
1. To <b>initiate follow mode</b> use the method [beWithMe()](https://github.com/robotemi/sdk/wiki/Follow#beWithMe).
2. To <b>initiate constraint follow mode</b> use the method [constraintBeWith()](https://github.com/robotemi/sdk/wiki/Follow#constraintBeWith).
3. To listen for follow status changes add [OnBeWithMeStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow#OnBeWithMeStatusChangedListener) to the [addOnBeWithMeStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow#addOnBeWithMeStatusChangedListener) method.
4. To stop listening for follow status changes remove the listener using the [removeOnBeWithMeStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Follow#removeOnBeWithMeStatusChangedListener)
5. To listen for constraint follow status changes add [OnConstraintBeWithStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow#onConstraintBeWithStatusChangedListener) to the [addOnConstraintBeWithStatusChangedListener](https://github.com/robotemi/sdk/wiki/Follow#addOnConstraintBeWithStatusChangedListener) method.
6. To stop listening for constraint follow status changes remove the listener using the [removeOnConstraintBeWithStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Follow#removeOnConstraintBeWithStatusChangedListener)


## Methods
Below are the details regarding the follow methods you can use from SDK.
<dl>
  <table>
    <tr>
      <td width=10%>
        <h3 id="beWithMe">◆&nbsp;</span>Follow Mode</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.beWithMe</td>
            <td>(</td>
            <td>)</td>
            </td>
            <td><span>void</span></td>
          </tr>
        </table>
        <p>Use this method to manually invoke the follow mode. Follow mode is the state where temi searches for a person standing in front of it and once found it locks on and follows their movement until told otherwise.</p>
        <dt>Returns</dt>
        <dd><li>void object</li></dd>
        <dt>Exceptions</dt>
        <dd>
          <table>
            <tbody>
              <tr>
                <td>RemoteException</td>
                <td>Failed to start beWithMe()</td>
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
        <h3 id="constraintBeWith">◆&nbsp;</span>Constraint Follow</h3>
        <table>
          <tr>
            <td>com.robotemi.sdk.Robot.constraintBeWith</td>
            <td>(</td>
            <td>)</td>
            </td>
            <td><span>void</span>  </td>
          </tr>
        </table>
        <p>Use this method to manually invoke the constraint follow mode. Constraint Follow mode is the state where temi searches for a person standing in front of it and once found it locks on to their movement until told otherwise. Unlike the regular follow in constraint mode temi only tilts and turns on its' axis it does not leave its' position.</p>
        <dt>Returns</dt>
        <dd><li>void object</li></dd>
        <br>
        <dt>Exceptions</dt>
        <dd>
          <table>
            <tbody>
              <tr>
                <td>RemoteException</td>
                <td>constraintBeWith() error</td>
              </tr>
            </tbody>
          </table>
        </dd>
      </td>
    </tr>
  </table>
</dl>

***

## Listeners
Below are the details regarding how to listen for follow changes.
<dl>
  <table>
    <tr>
      <td>
        <h3 id="addOnBeWithMeStatusChangedListener">◆&nbsp;</span>Add Follow Mode Listener</h3>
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
        <p>Use this method to add a listener for temi follow mode status changes</p>
        <dt>Parameters</dt>
        <table>
          <tbody>
            <tr>
              <td>listener</td>
              <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Follow#onBeWithMeStatusChangedListener">OnBeWithMeStatusChangedListener</a> that contains a void method onBeWithMeStatusChanged(String status) which returns a string message regarding the follow status. For more information click on the method link above.</td>
            </tr>
          </tbody>
        </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="removeOnBeWithMeStatusChangedListener">◆&nbsp;</span>Remove Follow Mode Listener</h3>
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
        <p>Use this method to remove a specific listener for temi follow mode changes</p>
        <dt>Parameters</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>The <a href="https://github.com/robotemi/sdk/wiki/Follow#onBeWithMeStatusChangedListener">OnBeWithMeStatusChangedListener</a> that you wish to remove from the list of be with status change listeners registered</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <dd>void object.</dd>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="addOnConstraintBeWithStatusChangedListener">◆&nbsp;</span>Add Constraint Follow Listener</h3>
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
        <p>Use this method to add a listener for temi constraint follow mode status changes</p>
        <dt>Parameters</dt>
        <table>
          <tbody>
            <tr>
              <td>listener</td>
              <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Follow#onConstraintBeWithStatusChangedListener">OnConstraintBeWithStatusChangedListener</a> that contains a void method onConstraintBeWithStatusChanged(boolean isConstraint) which returns a boolean value regarding the constraint status. For more information click on the method link above.</td>
            </tr>
          </tbody>
        </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
      </td>
    </tr>
  </table>

  <hr>

  <table>
    <tr>
      <td>
        <h3 id="removeOnConstraintBeWithStatusChangedListener">◆&nbsp;</span>Remove Constraint Follow Listener</h3>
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
        <p>Use this method to remove a specific listener for temi follow mode changes</p>
        <dt>Parameters</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>The <a href="https://github.com/robotemi/sdk/wiki/Follow#onConstraintBeWithStatusChangedListener">OnConstraintBeWithStatusChangedListener</a> that you wish to remove from the list of constraint follow status change listeners registered</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <dd>void object.</dd>
      </td>
    </tr>
  </table>
</dl>

***

## Models
Below are the details regarding models used in Follow methods
<dl>
  <table>
    <tr>
      <td>
      <h3 id="onBeWithMeStatusChangedListener">◆&nbsp;Be With Me Status Change Listener</h3>
      <dt>Interface</dt>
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
        <p>Set your context to implement this listener and add the override method to get the latest status regarding the follow mode. Possible statuses for follow mode are (value in parenthesis is the actual string value that will be returned):
          <li>ABORT("abort") - When the user or temi aborts the follow action</li>
          <li>CALCULATING("calculating") - When temi gets stuck following due to an obstacle and is trying to figure its' way around it</li>
          <li>SEARCH("search") - Follow mode is triggered and temi is looking for a person to follow</li>
          <li>START("start") - temi has found a person and following has began</li>
          <li>TRACK("track") - temi is following</li>
          <li>OBSTACLE_DETECTED ("obstacle detected") - temi detected obstacles</li>
        </p>
      </td>
    </tr>
  </table>

  <br>

  <table>
    <tr>
      <td>
      <h3 id="onConstraintBeWithStatusChangedListener">◆&nbsp; Constraint Be With Me Status Change Listener</h3>
      <dt>Interface</dt>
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
        <p>Set your context to implement this listener and add the override method to get the latest status regarding the constraint follow mode. There are two possible statuses for the constraint follow mode:
          <li>true - temi is in constraint mode and is tracking</li>
          <li>false - temi is not or is no longer in constraint mode</li>
        </p>
      </td>
    </tr>
  </table>
</dl>
