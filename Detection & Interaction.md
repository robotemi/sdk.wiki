## Overview
User detection and interaction are two state machines which allow us to monitor when temi has detected a person and when a user is interacting with temi.

To make use of these state machines temi has to have the Welcoming Mode turned on, see integration instructions below.
In welcoming mode temi will:
- Constantly look for users
- Distance 0.8 meter in frame of RGB camera
- If there is more than 1 user - pick the closest one and the most center one

temi will start the welcoming mode session if Launcher in a state without user interaction and movement, and your skill can listen for the events from that via this feature and according it to do what you want temi to do.

For more information on the detection and interaction state machines see below the Listeners section.

**Note: There's a [Welcoming Mode app](https://github.com/ROBOTEAM-HOME/temi-welcomingmode-b2b) already developed that would satisfy most B2B needs, and can provide a good reference for anyone who like to develop an app using the welcoming abilities.**

## Integration
To configure the skill can use Welcoming mode you must take the following steps:
1. The skill should be a [Kiosk Mode](https://github.com/robotemi/sdk/wiki/Kiosk-Mode) skill first. Please learn how to configure skill into a [Kiosk Mode](https://github.com/robotemi/sdk/wiki/Kiosk-Mode) from [here](https://github.com/robotemi/sdk/wiki/Kiosk-Mode).

2. Return temi and go to Settings -> General Settings -> Turn on the Welcoming Mode.

3. Return to home page.

4. Compile and run your skill.

## Applications
1. To listen for user detection events add [OnDetectionStateChangedListener](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#onDetectionStateChangedListener) to the [addOnDetectionStateChangedListener(OnDetectionStateChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#addOnDetectionStateChangedListener) method.
2. To stop listening for user detection events remove the listener using the [removeDetectionStateChangedListener(OnDetectionStateChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#removeDetectionStateChangedListener) method.
3. To listen for user interaction events add [OnUserInteractionChangedListener](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#onUserInteractionChangedListener) to the [addOnUserInteractionChangedListener(OnUserInteractionChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#addOnUserInteractionChangedListener) method.
4. To stop listening for user interaction events remove the listener using the [removeOnUserInteractionChangedListener(OnUserInteractionChangedListener listener)](https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#removeOnUserInteractionChangedListener) method.

## Listeners
<dl>
  <table>
    <tr>
      <td>
        <h3 id="addOnDetectionStateChangedListener">◆&nbsp;</span>Add User Detection Listener</h3>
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
        <p>Use this method to add a listener for temi user detection.</p>
        <dt>Parameters</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#onDetectionStateChangedListener">OnDetectionStateChangedListener</a> that contains a void method onDetectionStateChanged(@DetectionStatus state: Int) which returns an int value representing the detection state. For more information click on the method link above<td>
          </tr>
        </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
        <br>
        <dt>Min SDK Version</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="removeOnBeWithMeStatusChangedListener">◆&nbsp;</span>Remove User Detection Listener</h3>
        <table>
          <tr>
            <td>
              <table>
                <tr>
                  <td>com.robotemi.sdk.Robot.removeOnBeWithMeStatusChangedListener</td>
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
        <p>Use this method to remove a specific listener for temi user detection events.</p>
        <dt>Parameters</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>The <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#onDetectionStateChangedListener">OnDetectionStateChangedListener</a> that you wish to remove from the list of user detection listeners registered</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
        <br>
        <dt>Min SDK Version</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="addOnUserInteractionChangedListener">◆&nbsp;</span>Add User Interaction Listener</h3>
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
        <p>Use this method to add a listener for temi user interaction status change.</p>
        <dt>Parameters</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#onUserInteractionChangedListener">OnUserInteractionChangedListener</a> that contains a void method onUserInteraction(boolean isInteracting) which returns a boolean value indicating whether temi a user is interacting with temi or note. For more information regarding the listener and what interaction exactly means click on the method link above</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <dd>void object</dd>
        <br>
        <dt>Min SDK Version</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="removeOnUserInteractionChangedListener">◆&nbsp;</span>Remove User Interaction Listener</h3>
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
        <p>Use this method to remove a specific listener for temi user interaction state changes.</p>
        <dt>Parameters</dt>
        <table>
          <tr>
            <td>listener</td>
            <td>The <a href="https://github.com/robotemi/sdk/wiki/Detection-&-Interaction#onUserInteractionChangedListener">OnUserInteractionChangedListener</a> that you wish to remove from the list of user interaction listeners registered</td>
          </tr>
        </table>
        <dt>Returns</dt>
        <dd>void object. </dd>
        <br>
        <dt>Min SDK Version</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>
</dl>

## Models

Below are the details regarding models used in the listeners above.
<dl>
  <table>
    <tr>
      <td>
        <h3 id="onUserInteractionChangedListener">◆&nbsp;User Detection Change Listener</h3>
        <dt>Interface</dt>
        <table>
          <tr>
            <td>com.robotemi.sdk.listeners.OnUserInteractionChangedListener</td>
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
        <p>Set your context to implement this listener and add the override method to get the latest state regarding the user detection. Possible states for user detection are (value in parenthesis is the actual int value that will be returned) :
          <li>DETECTED (2) - When a human body is detected</li>
          <li>LOST (1) - Target detected lost</li>
          <li>IDLE (0) - No active detection occurring  and/or 10 seconds have passed since last detection was lost</li>
        </p>
        <br>
        <dt>Min SDK Version</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>

  <table>
    <tr>
      <td>
        <h3 id="onUserInteractionChangedListener">◆ User Interaction Change Listener</h3>
        <dt>Interface</dt>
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
        <p>Set your context to implement this listener and add the override method to get the latest state regarding the user interaction. isInteracting will be returned true if the user is interacting otherwise it will be false. The interaction state machine will become active if one of the following condition is met:
          <li>User is detected</li>
          <li>User is interacting with temi by touch or voice, or is in telepresence</li>
          <li>temi is in motion</li>
        </p>
        <br>
        <dt>Min SDK Version</dt>
        <dd>0.10.53</dd>
      </td>
    </tr>
  </table>
</dl>
