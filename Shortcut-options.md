In order to work as fast as possible, there are a few options to configure the custom shortcut options:

### QGIS environment<br>
The QGIS project has the option to work with shortcuts:<br>

`Settings menu -> Keyboard shorcuts` <br>

You can configure them as you want.<br>
<p align="center">
  <img width="700" src="https://github.com/Giswater/docs/blob/master/github/img/qgis_shortcuts.png">
</p>

### Giswater environment<br>
On Giswater you can configure your own shortcuts. There are two types of them:<br>
* For the whole system (everybody in the company will use the same ones) like ``add_point`` and ``add_line`` actions are related to the specific feature and can be defined on a table **cat_feature**.<br>
* For each user (everybody has their own shortcut environment), which are actions used in the plugin toolbar buttons.<br>

**WARNING: In case of conflict between QGIS and Giswater or in case of conflict between two Giswater actions, configurated using same shortcut, the plugin will crash and no action will be executed. Be careful at this point!!!**

#### SYSTEM (database)<br>
Here you can see the database definition of `cat_feature table`.<br> 
Fill in the `shortcut column` to configure it and it will work automatically. You don't need to restart QGIS.<br>
<p align="center">
  <img width="500" src="https://github.com/Giswater/docs/blob/master/github/img/giswater_shortcuts_system.png">
</p

#### **USER (plugin)**<br>
To work with user settings go to:

`Giswater menu -> Advanced`<br>

Fill in the shortcut column to enable it and restart QGIS.<br>
<p align="center">
  <img width="700" src="https://github.com/Giswater/docs/blob/master/github/img/giswater_shortcuts_user.png">
</p

