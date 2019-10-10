## Overview
There are two main use cases with regards to movement. The first is the follow mode, and the second is manual motion control. The SDK provides methods that allows developers to handle both.
Be With Me AKA Follow Mode tells temi to search for a person that is standing next to it, lock on it and then follow it's movement. Generally, a user would click on temi's top hard button or verbally ask temi to follow them, however, with the SDK you can trigger this feature programatically. Manual movement control, is essentially the set of methods used in temi's telepresence that allow the user to manually control temi's movement. These movements are explained in further details below.

## Applications
1. To <b>initiate follow mode</b> use the method [beWithMe()](https://github.com/robotemi/sdk/wiki/Movement#beWithMe).
2. To manually move temi using the <b>joystick</b> functionalities use the method [skidJoy()](https://github.com/robotemi/sdk/wiki/Movement#skidJoy).
3. To <b>turn by</b> by a specific degree use the method [turnBy()()](https://github.com/robotemi/sdk/wiki/Movement#turnBy).
4. To perform a <b>goTo</b> command and send temi to a specific location use the method [goTo()](https://github.com/robotemi/sdk/wiki/Locations#goTo).
5. To listen for <b>location changes</b> add [OnLocationsUpdatedListener()](https://github.com/robotemi/sdk/wiki/Locations#onLocationsUpdatedListener) using the [addOnLocationsUpdatedListener](https://github.com/robotemi/sdk/wiki/Locations#addOnLocationsUpdatedListener)
6. To stop listening for location changes remove the listener using the [removeOnLocationsUpdateListener()](https://github.com/robotemi/sdk/wiki/Locations#removeOnLocationsUpdateListener)
7. To listen for goTo navigation status changes add [OnGoToLocationStatusChangedListener](https://github.com/robotemi/sdk/wiki/Locations#onGoToLocationStatusChangedListener) to the [addOnGoToLocationStatusChangedListener](https://github.com/robotemi/sdk/wiki/Locations#addOnGoToLocationStatusChangedListener) method.
8. To stop listening for goTo navigation status changes remove the listener using the [removeOnGoToLocationStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Locations#removeOnGoToLocationStatusChangedListener)

***

## Location Methods
Below are the details regarding the location methods you can use from SDK.
<dl>
<table><tr><td width=10%>
<h3 id="saveLocation">◆&nbsp;</span>Save Location</h3>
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
<p>Use this method to save a new location for temi. <br>Locate temi at the location you wish to save and give it a name, the location coordinates are extracted and passed automatically in the request.</p><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>name</td><td>String value of the location name you wish to save</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>true if save is successful else false</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to save location</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="deleteLocation">◆&nbsp;</span>Delete Location</h3>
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
<p>Use this method to delete a saved location.</p><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>name</td><td>String value of the location name you wish to delete</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>true if delete is successful else false</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td class="paramname">RemoteException</td><td>Failed to delete location</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="getLocations">◆&nbsp;</span>Get Locations</h3>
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
<p>Use this method to fetch a list of saved locations.</p>
<dt>Returns</dt><dd><li>A list of locations name in String format</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>Failed to get locations</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table></dl>

<hr>

<dl>
<table><tr><td width=10%>
<h3 id="goTo">◆&nbsp;</span>Go to Location</h3>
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
<p>Use this method to send temi to one of your saved locations.</p><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>location</td><td>String value of the location name you wish the robot to navigate to</td></tr></tbody></table>
  </dd>
<dt>Returns</dt><dd><li>void object</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>Failed to goTo location</td></tr>
  </tbody></table>
  </dd>
<dt>Notes</dt><dd><li>It is recommended to fetch the list of locations and using the method above and passing one of the results as a parameter to avoid inaccuracies in the location name.</li></dd>
</dd></td></tr></table></dl>
 
***

## Location Listeners
Below are the details regarding how to listen for location changes.
<dl>
<table><tr><td>
<h3 id="addOnLocationsUpdatedListener">◆&nbsp;</span>Location update listener</h3>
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
<p>Use this method to add a listener for temi location changes</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#onLocationsUpdatedListener">OnLocationsUpdatedListener</a> that contains a void method onLocationsUpdated(List<String> locations) which returns a new list of locations when ever there's a location change on temi</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="removeOnLocationsUpdateListener">◆&nbsp;</span>Remove Location Update Listener</h3>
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
<p>Use this method to remove a specific listener for temi location changes</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The <a href="https://github.com/robotemi/sdk/wiki/Speech#onLocationsUpdatedListener">OnLocationsUpdatedListener</a> that you wish to remove from the list of update listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="addOnGoToLocationStatusChangedListener">◆&nbsp;</span>Add Go To Location Listener</h3>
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
<p>Use this method to listen for go to navigation status changes, while temi is navigating to a specific location</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type <a href="https://github.com/robotemi/sdk/wiki/Speech#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> that contains a void method onGoToLocationStatusChanged(String location, String status, int descriptionId, String description) which contains information regarding temi's navigation to a location</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>

<dt>Notes</dt><dd><li>See <a href="https://github.com/robotemi/sdk/wiki/Speech#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> for more information on the different navigation statuses</li>
</td></tr></table></dd>

<hr>

<table><tr><td>
<h3 id="removeOnGoToLocationStatusChangedListener">◆&nbsp;</span>Remove Go To Location Listener</h3>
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
<p>Use this method to remove a specific listener for go to navigation changes</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The <a href="https://github.com/robotemi/sdk/wiki/Speech#onGoToLocationStatusChangedListener">OnGoToLocationStatusChangedListener</a> that you wish to remove from the list of go to listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

</dl>


## Location models
Below are the details regarding models used in location methods
<dl>
<table><tr><td>
<h3 id="onLocationsUpdatedListener">◆&nbsp;Location Update Listener</h3>
<dt>Interface</dt>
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
<p>Set your context to implement this listener and add the override method to get the list of saved locations every time it changes</p>
<dt>Notes</dt><dd><li>The location listener will trigger not only when the locations change via an SDK command but also if a user makes location changes directly from temi's launcher or from the mobile app.</li>
</td></tr></table></dd>

<hr>

<table><tr><td>
<h3 id="onGoToLocationStatusChangedListener">◆&nbsp;Go To Location Status Listener</h3>
<dt>Interface</dt>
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
<p>Set your context to implement this listener and add the override method to get navigation information regarding temi's go to location action</p>
<dt>Parameters</dt><dd>
  <table>
<tr><td>location</td><td>String</td><td>The name of the location temi is navigating to</td></tr>
<tr><td>status</td><td>Status</td><td>Status of type StringDef @GoToLocationStatus conveys the general navigation status with the following strings<br>
START("start") - Navigation to the location has started
<br>
        CALCULATING("calculating") - temi is calculating the route to the location
<br>        GOING("going") - temi has calculated the route and is on its' way
    <br>    COMPLETE("complete") - temi has arrived at the desired location
        <br>ABORT("abort") - temi has aborted the navigation due to what is described in the description parameter
        </td></tr>
<tr><td>descriptionId</td><td>Int</td><td>Numerical code that reflects the description of the status</td></tr>
<tr><td>description</td><td>boolean</td><td>Verbose more informative description if the navigation status</td></tr>
</table>
  </dd>
</dl>