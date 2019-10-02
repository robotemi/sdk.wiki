## Overview
There are two main use cases with regards to locations. The first is location management, and the second is location navigation. The SDK provides methods that allows developers to handle both.

## Applications
1. To <b>save</b> a location use the method [saveLocation()](xxx).
2. To <b>delete</b> a location use the method [deleteLocation()](xxx).
3. To <b>fetch locations</b> use the method [getLocations()](xxx).
4. To listen for <b>location changes</b> add [OnLocationsUpdatedListener()](xxx) using the [addOnLocationsUpdatedListener](xxx)
5. To stop listening for location changes remove the listener using the [removeOnLocationsUpdateListener()](xxx)
6. To listen for goTo navigation status changes add [OnGoToLocationStatusChangedListener](xxx) to the [addOnGoToLocationStatusChangedListener](xxx) method.
7. To stop listening for goTo navigation status changes remove the listener using the [removeOnGoToLocationStatusChangedListener()](xxx)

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