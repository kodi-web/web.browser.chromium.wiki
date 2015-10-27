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

### Web window C++ program code guide:

To support GUI info parts (from ```CGUIInfoManager```) must be on related Window/Dialog class (parent is ```CGUIWindow```) the following function be added with return of ```true```:
```cpp
virtual bool HasWebControl() const { return true; };
```

