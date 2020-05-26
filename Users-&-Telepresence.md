## Overview
In this page we will outline all the SDK methods that are related to temi users and telepresence. temi users are people who have a temi account, this means they have downloaded the mobile app, registered and that now you can call them from temi.

***

## Applications
1. To fetch all the **temi contacts** use the method [getAllContact()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#getAllContact).
2. To get information on the **temi's admin** use the method [getAdminInfo()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#getAdminInfo).
3. To listen for <b>user info changes</b> add an OnUsersUpdatedListener using the [addOnUsersUpdatedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#addOnUsersUpdatedListener).
4. To stop listening for user info changes remove the listener using the [removeOnUsersUpdatedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#removeOnUsersUpdatedListener).
5. To <b>start a call</b> use the method [startTelepresence()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#startTelepresence).
6. To listen for <b>telepresence statuses</b> add an OnTelepresenceStatusChangedListener using the [addOnTelepresenceStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#addOnTelepresenceStatusChangedListener).
7. To stop listening for telepresence statuses remove the listener using the [removeOnTelepresenceStatusChangedListener()](https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#removeOnTelepresenceStatusChangedListener).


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
<span>List<<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a>></span>  </td>
  </tr>
</tbody></table>
<p>Use this method to fetch all the temi contacts that are synced with the launcher. These contacts are saved on the admin's mobile device and are registered to the temi service.</p>
<dt>Returns</dt><dd><li>A list of contacts with their relevant user information in a List<<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a>></li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>getAllContacts() error</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>

<hr>

<table><tr><td width=10%>
<h3 id="getAdminInfo">◆&nbsp;</span>Get Admin Info</h3>
<table>

<tr>
          <td>com.robotemi.sdk.Robot.getAdminInfo</td>
          <td>(</td>
<td>)</td>

  </td>
  <td>
<span><a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a></span>  </td>
  </tr>
</tbody></table>
<p>Use this method to fetech temi's admin user information, this information can be used for many things but mainly it's useful to make calls from temi to the admin's mobile device.</p>
<dt>Returns</dt><dd><li>An object of type <a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a> that contains the admin's user information</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>getAdminInfo() error</td></tr>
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
<tr><td colspan=2><b>Note: </b> You can get the list on contacts by using the method <a href=https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#getAllContact">getAllContact()</a>. The list is composed of <a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#userInfo">UserInfo</a> objects which hold the name and peerId</tbody></table>
  </dd>
<dt>Returns</dt><dd><li>A String which is the <b>session Id</d> of the call</li></dd>
<dt>Exceptions</dt><dd>
  <table class="exception">
    <tbody><tr><td>RemoteException</td><td>startCall() error</td></tr>
  </tbody></table>
  </dd>
</dd></td></tr></table>
</dl>

***

## Listeners
Below are the details regarding how to listen for user and telepresence status changes.
<dl>
<table><tr><td>
<h3 id="addOnLocationsUpdatedListener">◆&nbsp;</span>User Info Listener</h3>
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
<p>Use this method to add a listener for temi's admin contact changes. Every time one of the admin's contacts makes a change to his info, or is added or deleted from the contact's list the listener will be triggered.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type OnUsersUpdatedListener that contains a void method onUserUpdated(final UserInfo user) which is triggered every time one of the admin's contacts makes a change to his info, or is added or deleted from the contact's list with the contact info</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

<hr>


<table><tr><td>
<h3 id="removeOnUsersUpdatedListener">◆&nbsp;</span>Remove User Info Listener</h3>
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
<p>Use this method to remove a specific listener for temi user info changes</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The OnUsersUpdatedListener that you wish to remove from the list of user info changes listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="addOnTelepresenceStatusChangedListener">◆&nbsp;</span>Add Telepresence Status Listener</h3>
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
<p>Use this method to add a listener for telepresence status changes. By adding this listener you will mainly know if the call has started, ended or declined.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type OnTelepresenceStatusChangedListener that contains a void method onTelepresenceStatusChanged(<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#callState">CallState</a> callState) which is triggered whenever there's a change to the telepresence status with an object that contains information on that object.</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>

<hr>


<table><tr><td>
<h3 id="removeOnTelepresenceStatusChangedListener">◆&nbsp;</span>Remove Telepresence Status Listener</h3>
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
<p>Use this method to remove a specific listener for temi telepresence status changes</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The OnTelepresenceStatusChangedListener that you wish to remove from the list of telepresence status changes listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object. </dd></dl>
</td></tr></table>
</dd>
</dl>
<hr>

<table><tr><td>
<h3 id="addOnTelepresenceEventChangedListener">◆&nbsp;</span>Add Telepresence Event Listener</h3>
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
<p>Use this method to add a listener for telepresence status changes. Through this listener you can listen to all incoming (start and end) and outgoing (start and end) events.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>A listener object of type OnTelepresenceEventChangedListener that contains a void method onTelepresenceEventChanged(<a href="https://github.com/robotemi/sdk/wiki/Users-&-Telepresence#callEventModel">CallEventModel</a> callEventModel) which is triggered whenever there's a change to the telepresence event with an object that contains information on that object.</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object</dd></dl>
</td></tr></table>
</dd>

<hr>

<table><tr><td>
<h3 id="removeOnTelepresenceEventChangedListener">◆&nbsp;</span>Remove Telepresence Event Listener</h3>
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
<p>Use this method to remove a specific listener for temi telepresence event changes.</p>
<dl><dt>Parameters</dt><dd>
  <table>
    <tbody><tr><td>listener</td><td>The OnTelepresenceEventChangedListener that you wish to remove from the list of telepresence status changes listeners registered</td></tr></tbody></table>
  </dd>
</dl>
<dl><dt>Returns</dt><dd>void object</dd></dl>
</td></tr></table>
</dd>
</dl>

***

## Models
Below are the details regarding models used in the methods above
<dl>
<table><tr><td>
<h3 id="userInfo">◆&nbsp;User Info</h3>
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
<p>Object used to hold information regarding temi contacts</p>
<dt>Attributes</dt><dd>
  <table>
    <tr><td>userId</td><td>String</td><td>Unique id for the contact</td></tr>
<tr><td>name</td><td>String</td><td>The name the user has registered himself with on the temi service</td></tr>
<tr><td>picUrl</td><td>String</td><td>A url to contact's temi profile image</td></tr>
<tr><td>role</td><td>int</td><td>The role of the contact in relation to the temi (0=Admin, 1=Member, 2=Regular Contact)</td></tr>
</table>
  </dd></td></tr></table>

<hr>

<table><tr><td>
<h3 id="callState">◆&nbsp;Call State</h3>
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
<p>Object used to hold information regarding the state of the telepresence session.</p>
<dt>Attributes</dt><dd>
  <table>
    <tr><td>sessionId</td><td>String</td><td>Unique id for the telepresence call</td></tr>
<tr><td>state</td><td>State</td><td>State is an enum which holds three values:<br><li>ENDED - A call has ended</li><li>DECLINED - A call attempt was declined by the other callee</li><li>STARTED - Call was accepted by the callee and has started</li></td></tr>
</table>
  </dd></td></tr></table>

<hr>

<table>
  <tr>
    <td>
      <h3 id="callEventModel">◆&nbsp;Call Event Model</h3>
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
<p>Object used to hold information regarding the event of the telepresence session.</p>
<dt>Attributes</dt><dd>
  <table>
    <tr><td>sessionId</td><td>String</td><td>Unique id for the telepresence call</td></tr>
    <tr>
      <td>type</td>
      <td>int</td>
      <td>
        <li>CallEventModel.TYPE_INCOMING - Incoming Call</li>
        <li>CallEventModel.TYPE_OUTGOING - Outgoing Call</li>
      </td>
    </tr>
    <tr>
      <td>state</td>
      <td>int</td>
      <td>
        <li>CallEventModel.STATE_STARTED - Call Started</li>
        <li>CallEventModel.STATE_ENDED - Call Ended</li>
      </td>
    </tr>
</table>
</dd></td></tr></table>

</dl>
