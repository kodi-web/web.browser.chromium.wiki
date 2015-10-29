# *<p align="center">Web add-on related skin guide</p>*
[<img src="https://github.com/EsMaSol/mupel/blob/master/icons/back-button.png" alt="Back" width="100" height="40">](Development)

-------------

### Fixed web window GUI control id's:

* URL string (```id=110```), field to edit load url of ```webaddon``` control.: 
```xml
<control type="edit" id="110">
	<description>URL string</description>
	<width>700</width>
	<height>40</height>
	<font>font13</font>
	<textcolor>white</textcolor>
	<shadowcolor>black</shadowcolor>
	<texturefocus border="20">KeyboardEditArea.png</texturefocus>
	<texturenofocus border="20">KeyboardEditArea.png</texturenofocus>
</control>
```
-------------

<table>
    <dt><b>GUI info values (from 'CGUIInfoManager'): </b></dt>
    <thead>
        <tr>
          <th><sub>Global</sub></th>
          <th><sub>Type</sub></th>
          <th><sub>Description:</sub></th>
        </tr>
    </thead>
    <tr>
        <td>Web.HasAddons</td>
        <td>boolean</td>
        <td>Returns true if web add-on's are installed and enabled</td>
    </tr>
    <tr>
        <td>Web.HasBrowser</td>
        <td>boolean</td>
        <td>If global web browser add-on is present becomes this set to true</td>
    </tr>
    <tr>
        <td>Web.HasMail</td>
        <td>boolean</td>
        <td>If global EMail add-on is present becomes this set to true</td>
    </tr>
    <tr>
        <td>Web.HasMessenger</td>
        <td>boolean</td>
        <td>If global Messenger add-on is present becomes this set to true</td>
    </tr>
    <tr>
        <td>Web.HasAdditional</td>
        <td>boolean</td>
        <td>If various other add-ons are present becomes this set to true</td>
    </tr>
    <thead>
        <tr>
          <th></th>
        </tr>
    </thead>
    <thead>
        <tr>
          <th><sub>Window related with 'webaddon' control inside:</sub></th>
          <th><sub>Type</sub></th>
          <th><sub>Description:</sub></th>
        </tr>
    </thead>
    <tr>
        <td>WebControl.OpenedAddress</td>
        <td>string</td>
        <td>The currently opened URL address string</td>
    </tr>
    <tr>
        <td>WebControl.OpenedTitle</td>
        <td>string</td>
        <td>The title name of a web site</td>
    </tr>
    <tr>
        <td>WebControl.IconURL</td>
        <td>string</td>
        <td>To get URL of the icon of a web site</td>
    </tr>
    <tr>
        <td>WebControl.IsLoading</td>
        <td>boolean</td>
        <td>true if control is loading source</td>
    </tr>
    <tr>
        <td>WebControl.CanGoBack</td>
        <td>boolean</td>
        <td>true if control entries can be switched back</td>
    </tr>
    <tr>
        <td>WebControl.CanGoForward</td>
        <td>boolean</td>
        <td>true if control entries can be switched forward</td>
    </tr>
    <tr>
        <td>WebControl.ToolTip</td>
        <td>string</td>
        <td>To get a information text (if available) of a focused link on e.g web site</td>
    </tr>
    <tr>
        <td>WebControl.StatusMessage</td>
        <td>string</td>
        <td>To get focused url link on web site</td>
    </tr>
    <thead>
        <tr>
          <th></th>
        </tr>
    </thead>
    <thead>
        <tr>
          <th><sub>Values to ask kodi from skin, 'ID' is for the control id which contains web control</sub></th>
          <th><sub>Type</sub></th>
          <th><sub>Description:</sub></th>
        </tr>
    </thead>
    <tr>
        <td>WebControlCmd.Message('ID',Back)</td>
        <td>command</td>
        <td>Go to previous opened website back (if available)</td>
    </tr>
    <tr>
        <td>WebControlCmd.Message('ID',Fwd)</td>
        <td>command</td>
        <td>Go to previous opened website forward (if available)</td>
    </tr>
    <tr>
        <td>WebControlCmd.Message('ID',Load)</td>
        <td>command</td>
        <td>To load under <b>id="110"</b> inserted URL</td>
    </tr>
    <tr>
        <td>WebControlCmd.Message('ID',Reload)</td>
        <td>command</td>
        <td>To reload currently active URL</td>
    </tr>
    <tr>
        <td>WebControlCmd.Message('ID',Favorites)</td>
        <td>command</td>
        <td>Open dialogue with favourite URL's</td>
    </tr>
    <tr>
        <td>WebControlCmd.Message('ID',Home)</td>
        <td>command</td>
        <td>Change url to home website</td>
    </tr>
    <tr>
        <td>WebControlCmd.Message('ID',Settings)</td>
        <td>command</td>
        <td>To open settings dialogue of web control (if available)</td>
    </tr>
</table>

-------------

### Web window C++ program code guide:

To support web control GUI info parts (from ```CGUIInfoManager```) must be on related Window/Dialog class (parent is ```CGUIWindow```) the following function be added with return of ```true```:
```cpp
virtual bool HasWebControl() const { return true; };
```

