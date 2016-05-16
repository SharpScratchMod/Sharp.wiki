# Creating a setting
## Setting the default value
In Scratch.as find initSettings() function and in the if add
```actionscript
sharpSettings.data.(setting var name) = (default value);
```
## Upgrade old settings version
Add 1 to sharpSettingsVersion in Scratch.as

In upgradeSettings() in Scratch.as add this to the if
```actionscript
if(sharpSettings.data._settingsVersion == (version to update from)){
	trace("Updating settings from " + sharpSettings.data._settingsVersion + " to (version to update to)");
	sharpSettings.data.(setting var name) = (default value);
}
```

#Reading the setting
```actionscript
Scratch.app.sharpSettings.data.(setting var name);
```

#Adding to the GUI
In uiwidgets/DialogBox.as in settingsDialog() add below the last .addField or .addBoolean
```actionscript
//Text
d.addField("(setting var name)", 120, Scratch.app.sharpSettings.data.(setting var name), true, "(label)");

//Checkbox
d.addBoolean("(setting var name)", Scratch.app.sharpSettings.data.(setting var name), false, "(label)");
```

In the done() function in settingsDialog() before Scratch.app.saveSettings();
```actionscript
//Text
Scratch.app.sharpSettings.data.(setting var name) = d.fields['(setting var name)'].text;

//Checkbox
Scratch.app.sharpSettings.data.(setting var name) = d.booleanFields['(setting var name)'].isOn();
```