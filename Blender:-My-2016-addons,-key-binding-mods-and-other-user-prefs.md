**See also:**

* I’ve posted some [companion vids on Youtube](https://www.youtube.com/channel/UCFoE0SgDe0t82Ra2UAit57Q)
* [[Blender tips and notes]]
* [[Blender and Unity tips and notes]]

## Add-ons

### Free

* [Screencast Key Status Tool](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/3D_interaction/Screencast_Key_Status_Tool)
* [@IIK3D / Sculpt_Brushes](https://github.com/IIK3D/Sculpt_Brushes) ([YouTube demo](https://www.youtube.com/watch?v=sZlD1rK-biI))
* [Loop Tools](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Modeling/LoopTools) (built-in)
* [Bool Tool](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Object/BoolTool)
* [Mira Tools](http://blenderartists.org/forum/showthread.php?366107-MiraTools) (Installation: [Download zip archive](https://github.com/mifth/mifthtools/archive/master.zip). Unzip. Copy “mira_tools” folder into your addons).
* [@ucupumar / Bevel Curve Tools](https://github.com/ucupumar/bevel-curve-tools)
* [3D View: Dynamic Spacebar Menu](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/3D_interaction/Dynamic_Spacebar_Menu) (built-in)
* [Mesh Lint](https://github.com/rking/meshlint)
* [F2: Extending the 'Make Edge/Face' functionality.](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Modeling/F2)
* [wahooney_make_planar.py](http://wahooney.net/new-addon-make-faces-planar/)

### Paid

* [Zero Brush](https://blendersensei.com/zero-brush-1-5-cycles-bake-painting-is-here/)
* [Blender 3D AddOn: Hard Ops v007.9 by masterXeon1001](https://gumroad.com/l/hardops)

## Backup prefs

First, quit Blender and copy your existing prefs to your Dropbox folder:

```bash
$ cp -R ~/Library/Application\ Support/Blender ~/Dropbox/blender
```

Next, replace your prefs with the copy:

```bash
$ rm -rf ~/Library/Application\ Support/Blender
$ ln -s ~/Dropbox/blender ~/Library/Application\ Support/Blender
```

Next time you open Blender it’ll use the prefs located in your Dropbox.

When a new version of blender comes around, just duplicate the previous version’s pref folder and re-name the copy to match the new version of blender:

![screenshot 2016-04-13 21 20 20](https://cloud.githubusercontent.com/assets/218624/14517031/05e93a34-01be-11e6-8b7a-57091b2231c9.png)

**Tip:** Lock the `startup.blend` file to avoid accidentally overwriting it.

## Pie menu

In Blender 2.72, and above, enable the pie menus in the user preferences. CTRL + ALT + U or File >> User Preferences then the Addons tab. Search for "pie", enable the add-on called "User Interface: Pie Menus Official" (more info: https://wiki.blender.org/index.php/Dev:Ref/Release_Notes/2.72/UI/Pie_Menus).

## MacOS keyboard mods

**Avoid RSI!!!!!**

In MacOS, map <kbd>CONTROL</kbd> key to <kbd>CAPS LOCK</kbd>; this will save your thumb from reaching under your palm for that damn Blender-useful key!

## Blender keyboard mods

![](https://cloud.githubusercontent.com/assets/218624/17710136/d04ff044-63a0-11e6-83a2-12b4ddefd013.png)

First, make a new “Keyconfig Preset”:

![](https://cloud.githubusercontent.com/assets/218624/14808500/72cef3c0-0b3a-11e6-9492-b1838897c9bc.png)

### 3D View / 3D View Global

![](https://cloud.githubusercontent.com/assets/218624/14839682/e2f99c70-0be1-11e6-98d1-92082abfedf0.png)

![](https://cloud.githubusercontent.com/assets/218624/14839683/e30c1ca6-0be1-11e6-844a-8cc4a00d3c41.png)

Don’t forget to “Save User Settings”!

## Preferences

![](https://cloud.githubusercontent.com/assets/218624/14808007/8a950160-0b36-11e6-98b9-108ac7852312.png)

![](https://cloud.githubusercontent.com/assets/218624/14808005/8a940fb2-0b36-11e6-8fee-a1013fc2d6dc.png)

![](https://cloud.githubusercontent.com/assets/218624/14808003/8a745212-0b36-11e6-8efd-45ecf7b34413.png)

![](https://cloud.githubusercontent.com/assets/218624/14808006/8a94c9fc-0b36-11e6-936f-838a683652d9.png)

![](https://cloud.githubusercontent.com/assets/218624/14808004/8a8656f6-0b36-11e6-9615-eef450b6587c.png)

Finally, enable “GPU Compute” for “Device”:

![](https://cloud.githubusercontent.com/assets/218624/14808545/f3a1563c-0b3a-11e6-9b2a-07578ae43f62.png)

## Links

* Some good tips here: [Blender Default Settings – 2014](http://blairwillems.com/2014/02/blender-defaults-2014/)
* [Thread: Official Repository's for Scripts & Plugins](http://blenderartists.org/forum/showthread.php?154488-Official-Repository-s-for-Scripts-amp-Plugins)
* [Wiki Scripts Toolkits Blender 2.49](https://wiki.blender.org/index.php/Extensions:2.4/Py/Scripts/Toolkits)