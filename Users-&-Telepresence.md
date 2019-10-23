## Overview
In this page we will outline all the SDK methods that are related to temi users and telepresence. temi users are people who have a temi account, this means they have downloaded the mobile app, registered and that now you can call them from temi.

***

## Applications
1. To <b>fetch</b> all the temi contacts use the method [getAllContact()](https://github.com/robotemi/sdk/wiki/Locations#getAllContact).
2. To <b>get</b> information on the temi's admin use the method [getAdminInfo()](https://github.com/robotemi/sdk/wiki/Locations#getAdminInfo).
3. To listen for <b>user info changes</b> add [OnUsersUpdatedListener](https://github.com/robotemi/sdk/wiki/Locations#onUsersUpdatedListener) using the [addOnUsersUpdatedListener](https://github.com/robotemi/sdk/wiki/Locations#addOnUsersUpdatedListener)
4. To stop listening for user info changes remove the listener using the [removeOnUsersUpdatedListener()](https://github.com/robotemi/sdk/wiki/Locations#removeOnUsersUpdatedListener)
5. To <b>start a call</b> use the method [startTelepresence()](https://github.com/robotemi/sdk/wiki/Locations#startTelepresence).
6. To listen for <b>telepresence statuses</b> add [OnTelepresenceStatusChangedListener](https://github.com/robotemi/sdk/wiki/Locations#onTelepresenceStatusChangedListener) using the [addOnTelepresenceStatusChangedListener](https://github.com/robotemi/sdk/wiki/Locations#addOnTelepresenceStatusChangedListener)
7. To stop listening for telepresence statuses remove the listener using the [removeOnTelepresenceStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Locations#removeOnTelepresenceStatusChangedListener)


***

## Methods
Below are the details regarding the users and telepresence methods you can use from SDK.

<dl>
<table><tr><td width=10%>
<h3 id="getAllContact">◆&nbsp;</span>Get All Contacts</h3>
<table>
  
<tr>
          <td>com.robotemi.sdk.Robot.getAllContact</td>
          <td>(</td>
<td>)</td>
      
  </td>
  <td>
<span>List<<a href="xxx">UserInfo</a>></span>  </td>
  </tr>
</tbody></table>
<p>Use this method fetch all the temi contacts that are synced with the launcher. These contacts are saved on the admin's mobile device and are registered to the temi service.</p>
<dt>Returns</dt><dd><li>A list of contacts with their relevant user information in a List<<a href="xxx">UserInfo</a>></li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>getAllContacts() error</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>
<table><tr><td width=10%>
<h3 id="startTelepresence">◆&nbsp;</span>Start a Call</h3>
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
<p>Use this method to initiate a telepresence session using the temi telepresence service to one of the admin's temi contacts.</p>
<dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>displayName</td><td>String value of the name of the person you want to call.</td></tr>
<tr><td>peerId</td><td>String value of the id of the person you want to call.</td></tr>
<tr><td colspan=2><b>*Note: </b> You can get the list on contacts by using the method <a href=xxx">getAllContact()</a>. The list is composed of <a href="xxx">UserInfo</a> objects which hold the name and peerId</tbody></table>
  </dd>
<dt>Returns</dt><dd><li>A String which is the <b>session Id</d> of the call</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>startCall() error</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>
</dl>
