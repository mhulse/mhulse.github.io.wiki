## Shade smooth, bevel and split

… makes for a nice looking mesh:

![](https://user-images.githubusercontent.com/218624/33346553-fe8b4132-d444-11e7-93d7-bd98992700e3.png)

## Blender 2.77: Create new vertex, edge or planar face

Here’s an example in ortho side view:

![](https://cloud.githubusercontent.com/assets/218624/17879614/27919cc0-68a8-11e6-91e7-83987f10107c.gif)

In edit mode, and ortho side view, select top face, and <kbd>CTRL</kbd> plus <kbd>LMB</kbd> and trace around (in this case) the skull.

* Video: https://youtu.be/hz82peXQXJA

## Duplicate and Mirror mesh

[In edit mode, select all of your objects. Press PERIOD to bring up the Pivot pie menu and LEFT-select 3D cursor. Next, press SHIFT + S and choose "Cursor to Center". Press SHIFT + D to duplicate selection; RIGHT-click to snap duplicate back to initial origin. Press CTRL + M for mirror and press X to mirror on the X axis and press ENTER to commit the change. Finally, reset your Pivot point by pressing PERIOD and choosing "Median Point".](https://youtu.be/sOD87DmdFCY)

## Repeat last command

In 3d mode, use <kbd>SHIFT</kbd> + <kbd>R</kbd>.

## Isolate object/selection

**In object mode:**

<kbd>NUMPAD</kbd> + <kbd>/</kbd>

Use <kbd>SHIFT</kbd> to select multiple.

**In edit mode:**

<kbd>CTRL</kbd> + <kbd>I</kbd> to inverse selection, and <kbd>H</kbd> to hide.

![](https://cloud.githubusercontent.com/assets/218624/17646992/73b8730a-6194-11e6-8872-127e636ecbc4.gif)

Use <kbd>ALT</kbd> + <kbd>H</kbd> to unhide.

## Horizontally-scrollable tool menus

They can be scrolled using mouse wheel when in focus:

![](https://cloud.githubusercontent.com/assets/218624/17640741/9a94fa72-60bb-11e6-9f39-f591b4a96d6d.gif)

## Mirror modifier settings:

![](https://cloud.githubusercontent.com/assets/218624/17611083/ef05a8a4-5ff8-11e6-96ae-938bb04f822a.png)

## Vertex Groups

Select your verts, and do this:

![](https://cloud.githubusercontent.com/assets/218624/17388383/a3556f78-59b0-11e6-90cc-eb97e37e2660.gif)

## Backface Culling

<kbd>N</kbd> key, under `Shading`. Enable this if you want to see faces that have their normals reversed; this will make those faces invisible and will make it more obvious as to problems you need to fix (i.e. reverse your normal(s)):

![](https://cloud.githubusercontent.com/assets/218624/17352161/3578ff46-58e9-11e6-91dc-bc8364f2bd39.png)

Fix normals by clicking <kbd>W</kbd> and choosing “Flip Normals”.

There‘s also some good normals tools in the Mesh menu (not sure what the hotkey is):

![](https://cloud.githubusercontent.com/assets/218624/17352311/7e3bdd1a-58ea-11e6-9a8e-5ab407f3f2cc.png)

## Blender grid size

You can set Blender’s grid size to be `.5`, which will match Unity’s default unit size:

![](https://cloud.githubusercontent.com/assets/218624/17273457/edd90ffe-5669-11e6-9730-f29d1d2aef8e.png)

This is set via the properties panel (<kbd>N</kbd> key).

**Tip:** Use <kbd>SHIFT</kbd> when dragging to snap at smaller increments.

## Quad view

<kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>Q</kbd>

## Walkthrough/flythrough

![](https://cloud.githubusercontent.com/assets/218624/16253526/138e193e-37ec-11e6-80b7-f52179ace4be.png)

Activate using <kbd>SHIFT</kbd> + <kbd>F</kbd>

> It is kinda convenient. You can view your model/scene while controlling your camera with a flight scheme or a fps type scheme. If you were doing a whole scene in blender, you could use this to walk around it
it isn’t meant to be bullet proof (you go through walls) but it can give you an idea of what a human might see in the scene.

Use <kbd>WSADQE</kbd> (or arrow keys) to navigate. Use <kbd>SHIFT</kbd> to speed up your movement.

## Spin, sweep or lathe

Spin tool to create the sort of objects that you would produce on a lathe:

Use <kbd>OPTION</kbd> + <kbd>R</kbd>:

![screenshot 2016-04-09 14 05 08](https://cloud.githubusercontent.com/assets/218624/14406430/1f02bec4-fe5c-11e5-83c8-96719a602015.png)

Use <kbd>F6</kbd> to control numeric values:

![](https://cloud.githubusercontent.com/assets/218624/14975729/889cd67a-10b9-11e6-928b-6c373cee0da2.gif)

* [doc](https://www.blender.org/manual/modeling/meshes/editing/duplicating/spin.html), [doc](https://en.wikibooks.org/wiki/Blender_3D:_Noob_to_Pro/Spin_Tool_Introduction)

## Separating

Documentation: [Docs » Modeling » Meshes » Editing » Vertex Tools](https://www.blender.org/manual/modeling/meshes/editing/vertices.html#separating)

Rip verts using <kbd>ALT</kbd> + <kbd>D</kbd>:

![](https://cloud.githubusercontent.com/assets/218624/14907348/80193a6a-0d7c-11e6-9ff8-b83e48aaff62.gif)

* Rip = <kbd>V</kbd>
* Rip Fill = <kbd>ALT</kbd> + <kbd>V</kbd>
* Split = <kbd>Y</kbd> (use <kbd>G</kbd> to make new vert visible)

Another split:

![](https://cloud.githubusercontent.com/assets/218624/17879994/07f26928-68ab-11e6-870a-1f17224346c7.gif)

<kbd>V</kbd> key.

## Start Blender app from command line

```bash
$ /Applications/blender.app/Contents/MacOS/blender
```

This is a good way to debug issues with duplicate addons; the command line will give you info on what exactly the problem is and what files are involved.

## Apply transformation

<kbd>CTRL</kbd> + <kbd>A</kbd> and choose what you want to apply.

## Flatten edges

![](https://cloud.githubusercontent.com/assets/218624/14765298/46edab20-0991-11e6-836a-ff10649c0bea.gif)

Scale (<kbd>S</kbd>) along the Z axis (<kbd>Z</kbd> in scale mode) and then type <kbd>0</kbd>.

## Weighted edge creases

Documentation: [Docs » Modeling » Modifiers » Subdivision Surface Modifier](https://www.blender.org/manual/modeling/modifiers/generate/subsurf.html#weighted-edge-creases)

![](https://cloud.githubusercontent.com/assets/218624/14765034/087ea914-0984-11e6-9e37-435ec356ca28.gif)

On a subdiv surface, select an edge loop and use <kbd>SHIFT</kbd> + <kbd>E</kbd> to apply a weighted edge crease. Use <kbd>F6</kbd>, after application, for numeric control.

## Duplicate

In object mode, select an object and press <kbd>SHIFT</kbd> + <kbd>D</kbd>.

In edit mode, use the same keys; here’s an example of face duplication:

![](https://cloud.githubusercontent.com/assets/218624/17282434/a2f35fb6-575a-11e6-9e9c-f202fa89718d.gif)

## Poke faces

![](https://cloud.githubusercontent.com/assets/218624/14764311/2c81ef7c-0968-11e6-8d14-70ca1efd3b30.gif)

<kbd>ALT</kbd> + <kbd>P</kbd>; or, use the “Dynamic Spacebar Menu”, by pressing the <kbd>SPACE</kbd> key, and search for “Poke Faces”. Once your face(s) has been poked, you can optionally open the “Operator Panel” by pressing <kbd>F6</kbd> and adjust the poked settings.

## Auto merge verts

> <kbd>ALT</kbd> + <kbd>M</kbd> merges selected vertices. <kbd>W</kbd> + <kbd>/</kbd> remove doubles merges selected vertices within the set merge distance.

> In edit mode under Mesh menu you can enable 'Auto Merge' that merges vertices whenever they are in the same position. Useful in combination with the vertex snapping option.

![](https://cloud.githubusercontent.com/assets/218624/14664365/1923768a-067f-11e6-9568-32c04cb6efc4.png)

## Grease pencil

* Hold down <kbd>D</kbd> and click/drag with <kbd>LMB</kbd>. Use <kbd>RMB</kbd> to erase. Use the <kbd>MMB</kbd> to control the size of the brush.

## Sculpting

* <kbd>S</kbd> for smooth
* <kbd>F</kbd> for brush size
* <kbd>CTRL</kbd> to switch between modes (add/subtract)

A full list of sculpt [keyboard shortcuts can be found here](https://www.blender.org/manual/sculpt_paint/sculpting/introduction.html#keyboard-shortcuts).

## Camera clip

Answer: [Where can the viewport clipping parameters be changed?](http://blender.stackexchange.com/a/4947/15846)

![](https://cloud.githubusercontent.com/assets/218624/14449703/31d09f96-002b-11e6-9aa6-90233ced7387.gif)

It's in the 3D View area’s Properties <kbd>N</kbd> menu > View group; set it to `0.010`.

## Edge slide

<kbd>SHIFT</kbd> + <kbd>CTRL</kbd> + <kbd>R</kbd>:

![](https://cloud.githubusercontent.com/assets/218624/14415944/63f8919a-ff59-11e5-95e0-a1e3dda85d2f.gif)

## Toggle sidebars

<kbd>T</kbd> for left, <kbd>N</kbd> and <kbd>SHIFT</kbd> + <kbd>SPACE</kbd> for right.

## Fill a hole

<kbd>ALT</kbd> click to select an edge loop around the hole and click <kbd>F</kbd> to fill it with a face.

Also, check out [how to use LoopTools](https://www.youtube.com/watch?v=Jnuj7BfTnVc).

## Make face circular

An user add-ons, via user preferences, search for and enable looptools; from the <kbd>W</kbd> menu, in the looptools submenu, use circle to turn any amount of vertices into a circle:

![](https://cloud.githubusercontent.com/assets/218624/14408225/4f004026-fea0-11e5-8f12-cb06884430ba.gif)

## Layers

Documentation: [Docs » Editors » 3D View » Layers](https://www.blender.org/manual/editors/3dview/layers.html)

Select object and press <kbd>M</kbd> to move it to a layer; click layer you want to move it to:

![screenshot 2016-04-09 13 40 35](https://cloud.githubusercontent.com/assets/218624/14406293/c84d18a2-fe58-11e5-9050-ffc286ed5b26.png)

Use <kbd>SHIFT</kbd> + <kbd>numpad1-9</kbd> to select/view multiple layers at once.

Hold <kbd>OPTION</kbd> + <kbd>numpad1-9</kbd> to position on second-level layers.

## Using Karabiner to make FN and number keys work

If on Mac laptop, install [Karabiner](https://pqrs.org/osx/karabiner/) and enable this setting:

![screenshot 2016-04-03 16 06 57](https://cloud.githubusercontent.com/assets/218624/14235540/3ae5f41c-f9b6-11e5-89f4-d5af32a95795.png)

Next, in Blender prefs, turn off “Emulate Numpad”.

Now you can use <kbd>FN</kbd> + <kbd>pad1</kbd> - <kbd>pad9</kbd>, or <kbd>CTRL</kbd> </kbd>numpad2</kbd> (subdiv); this is a workaround for not having a full keyboard.

## Proportional Editing

Tutorial: [Secrets to Creating Low Poly Illustrations in Blender](http://cgi.tutsplus.com/tutorials/secrets-to-creating-low-poly-illustrations-in-blender--cg-31770)

In edit mode, click <kbd>O</kbd> key to enable Proportional Editing mode.

Select a “falloff” mode from the toolbar above the animation window:

![](https://cloud.githubusercontent.com/assets/218624/14406375/b7ef3038-fe5a-11e5-85a2-2ce64e66623b.png)

Click <kbd>G</kbd> to begin editing; use the <kbd>MMB</kbd> scroll to scale the brush size.

![](https://cloud.githubusercontent.com/assets/218624/14412150/c6b2fada-ff10-11e5-81ed-73159d4e6b5c.gif)

**When in editing mode, most of the tools will be affected by the Proportional Editing brush size.**

> The default proportional editing setting (<kbd>Connected</kbd>) is for it to constrain by area, but also by connected vertices first (i.e. so a nearby vert that isn’t connected easily will not be pulled until you widen the radius).
>
> ![](https://cloud.githubusercontent.com/assets/218624/17081488/b7c2aec0-510f-11e6-8c5f-d64e7382b13f.png)
>
> For example:
>
> ![](https://cloud.githubusercontent.com/assets/218624/17081466/56233258-510e-11e6-9fe4-369b9d2d8184.png)
>
> H/T [@caseydedore](https://github.com/caseydedore)
>
> Note that using “Enable” has the opposite effect of “Connected”.

Click <kbd>O</kbd> again to exit Proportional Editing mode.

Use <kbd>ALT</kbd> + <kbd>O</kbd> to use proportional editing in “connected” mode. You can use <kbd>SHIFT</kbd> + <kbd>O</kbd> to cycle through the different mode types.

## Subdivide

Click the <kbd>W</kbd> and choose “Subdivide” (keypad <kbd>1</kbd> or <kbd>2</kbd> for “Subdivide” or “Subdivide Smooth”, respectively). A “Subdivide” button can also be found in the `Mesh Tools` panel.

## Triangulate

<kbd>CTRL</kbd> + <kbd>T</kbd> and <kbd>ALT</kbd> + <kbd>J</kbd> to un-triangulate.

## Vert slide along edge

Documentation: [Docs » Modeling » Meshes » Editing » Vertex Tools](https://www.blender.org/manual/modeling/meshes/editing/vertices.html?highlight=vertex%20slide)

> Select the point and press <kbd>Shift</kbd> + <kbd>V</kbd> or <kbd>GG</kbd>. Alternatively you can go through the menus by selecting Mesh -> Vertices -> Slide. Then move it to the desired point on the line with the mouse and click to set it. Hold <kbd>Alt</kbd> to slide it past the end of the edge.

## Shear edge(s)

![](https://user-images.githubusercontent.com/218624/30526591-d17592c0-9bd1-11e7-960c-42fd451c41c5.gif)

<kbd>SHIFT</kbd> + <kbd>CTRL</kbd> + <kbd>OPTION</kbd> + <kbd>S</kbd>

Companion video: [Blender 2.78: Shear edges and slide along edge(s)](https://www.youtube.com/watch?v=B1P2KrFInvU)

## Cut or Join

<kbd>k</kbd> for cut tool; <kbd>SHIFT</kbd> + <kbd>K</kbd> to apply to selection; <kbd>ENTER</kbd> to apply:

![](https://cloud.githubusercontent.com/assets/218624/14129929/864e7fcc-f5e3-11e5-8e40-91ef01fb86c3.gif)

After selecting two vertices you want to connect with an edge and press <kbd>J</kbd>:

![](https://cloud.githubusercontent.com/assets/218624/14129943/b6f02ed2-f5e3-11e5-9e17-6225476c268a.gif)

## Individual origins as center

Use <kbd>CTRL</kbd> + <kbd>.</kbd> and <kbd>OPTION</kbd> + <kbd>.</kbd> to toggle.

## Bevel

<kbd>CTRL</kbd> + <kbd>B</kbd>

**To add more vertices to bevel, use mouse wheel!**

<kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>B</kbd> to bevel individual points.

To avoid geometry overlap, you can toggle the “clamp” setting using the C key.

## Screen capture

Install “[Screencast Key Status Tool](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/3D_interaction/Screencast_Key_Status_Tool)”.

Restart Blender and enable the above addon.

Configure addon via the 3D view properties panel (<kbd>N</kbd> key) (see below).

Also, click the render button and modify the output options:

![](https://cloud.githubusercontent.com/assets/218624/14068203/f7bc0a9e-f430-11e5-8824-e219fc92452f.png)

Click <kbd>ALT</kbd> + <kbd>F3</kbd> to start recording.

Click the red `X` to stop recording.

## Properties

Click <kbd>N</kbd> key.

## 3D cursor

Reset cursor to center use <kbd>SHIFT</kbd> + <kbd>C</kbd>.

## Snap to grid

Enable:

![](https://cloud.githubusercontent.com/assets/218624/16326676/96b256bc-397d-11e6-8da7-0f1f5162242e.png)

<kbd>SHIFT</kbd> + <kbd>TAB</kbd> to turn on snapping. Change the “type of element to snap to” to <kbd>Increment</kbd> (<kbd>SHIFT</kbd> + <kbd>CTRL</kbd> + <kbd>TAB</kbd>).

Video: [How to enable and snap to grid in Blender 3D](https://www.youtube.com/watch?v=AyfwXfnZnKk)

New in Blender 2.7.6 is “Absolute Grid Alignment” option:

![](https://cloud.githubusercontent.com/assets/218624/17275560/1b16042a-56c1-11e6-9de6-f4abe8d96a8f.png)

This option makes it super easy to align mesh geometry to the grid:

![](https://cloud.githubusercontent.com/assets/218624/17275545/d582f92c-56c0-11e6-9dd8-7f03e4a7ea05.gif)

Video: [Blender 2.76 Absolute grid snapping](https://www.youtube.com/watch?v=TbjQY9-Iy1k)

Note that you have to use the X/Y/Z handles to achieve absolute grid snapping:

![](https://user-images.githubusercontent.com/218624/30788472-8ea712c2-a151-11e7-8d97-f318f121d312.gif)

… As of Blender 2.78, “Edge Slide” does not currently snap the absolute grid!

## Snap

<kbd>SHIFT</kbd> + <kbd>S</kbd>

![screenshot 2016-03-06 20 11 59](https://cloud.githubusercontent.com/assets/218624/13560736/c3c0e96c-e3d7-11e5-8f54-63b2e13e0359.png)

Or, when dragging an object (with object selected, click <kbd>G</kbd>) and then hold down <kbd>CTRL</kbd>.

With this option on:

![](https://cloud.githubusercontent.com/assets/218624/14807040/358b2e64-0b2d-11e6-9a41-73464c51e8cd.png)

> Now every time you load Blender, you can hold down <kbd>CTRL</kbd> when performing a transformation to snap your selection to the nearest vertex. –[Blender Default Settings – 2014](http://blairwillems.com/2014/02/blender-defaults-2014/)

## Move object(s) origin to cursor

<kbd>SHIFT</kbd> + <kbd>S</kbd> and choose `Selection to cursor`.

## Delete/dissolve

Hit the <kbd>X</kbd> key.

![](https://cloud.githubusercontent.com/assets/218624/13558427/6fbc8c36-e3b9-11e5-874c-a88899ac511a.png)

The options are displayed above. Note that dissolve can combine/merge faces into one face.

### Dissolve unused verts

1. Select one of the vertices that you want to remove.
1. Hit <kbd>SHIFT</kbd> + <kbd>G</kbd> and choose `Amount of Connecting Edges`.
1. Deselect any vertices that have been selected but that you don’t want to delete (in this case, the corners) and click the <kbd>X</kbd> key and choose `Dissolve Vertices`

**See companion video:** [Blender 2.78: Low poly ngon modeling/cleanup ... Terrain example](https://www.youtube.com/watch?v=RZzvLDHuTr8) 

## Bending

Documentation: [Docs » Modeling » Meshes » Editing » Deforming » Bend](https://www.blender.org/manual/modeling/meshes/editing/deforming/bend.html)

In Edit mode, press <kbd>SHIFT</kbd> + <kbd>W</kbd>:

![](https://cloud.githubusercontent.com/assets/218624/13418982/82f5470e-df2f-11e5-87fd-ce9a38d8aec4.gif)

This tool rotates a line of selected elements forming an arc between the mouse-cursor and the 3D-cursor.

Remember, it can be pretty tricky and will be dependent on the initial position of your mouse pointer and your 3D cursor:

![](https://user-images.githubusercontent.com/218624/29754061-ef17175e-8b32-11e7-9e35-581894aad34b.gif)

## Array modifier

Apply `Array` modifier to object. In Object mode, `Apply` the modifier. Back in Edit mode, hit <kbd>W</kbd> and <kbd>R</kbd> to remove doubles:

![](https://cloud.githubusercontent.com/assets/218624/13418656/557a610e-df2c-11e5-8da1-30acdbd22e38.gif)

## Create new objects, quickly

Use <kbd>SHIFT</kbd> + <kbd>A</kbd> and choose an object from the “Mesh” contextual menu.

## Contextual menus

* In any mode, press <kbd>W</kbd> to access the “Specials” menu; depending on the context, you’ll get some useful options.
* In Edit mode:
	* … <kbd>CTRL</kbd> + <kbd>E</kbd> to access the “Edges” contextual menu.
	* … <kbd>CTRL</kbd> + <kbd>E</kbd> to access the “Faces” contextual menu.
	* … <kbd>CTRL</kbd> + <kbd>V</kbd> to access the “Vertices” contextual menu.

## View modes

* Click the <kbd>Z</kbd> key to toggle “wireframe” mode.
* Limit selection to visible:

 ![](https://cloud.githubusercontent.com/assets/218624/13377942/033139e0-dda6-11e5-9801-650a279cee76.gif)

## Views

Use <kbd>fn</kbd> + <kbd>1</kbd> through <kbd>0</kbd> on a laptop and number pad on a desktop.

## Moving around

Click and hold <kbd>MMB</kbd>, and move mouse. Use <kbd>SHIFT</kbd> to pan around.

Ctrl+Alt+MMB, or Shift+Ctrl+MMB or Shift+Alt+MMB to rotate around the various axes.

## Selecting things

Select co-planer using <kbd>CTRL</kbd> + <kbd>OPTION</kbd> + <kbd>SHIFT</kbd> + <kbd>F</kbd>:

![recording-102-encoded](https://user-images.githubusercontent.com/218624/29957678-9a8a199c-8ea3-11e7-8ecb-a81d9607d041.gif)

**In Object mode:**

Use <kbd>RMB</kbd> for selection. Hold down <kbd>SHIFT</kbd> to select multiple.

Use the <kbd>A</kbd> key to select all!

Use <kbd>CTRL</kbd> + <kbd>LMB</kbd> (in object mode) to select multiple objects with **lasso**.

Use <kbd>B</kbd> to select using a **rectangular marquee**.

Press [<kbd>CTRL</kbd> + <kbd>TAB</kbd>](https://www.blender.org/manual/modeling/meshes/selecting/introduction.html#select-mode-pop-up) and select Face in the Mesh Select mode menu.

**In Edit mode:**

Limit to visible:

![](https://cloud.githubusercontent.com/assets/218624/17647415/7ccc6ad2-61a3-11e6-8def-6c0ce8ea6ae5.gif)

Hover over vertex, face or edge and click <kbd>L</kbd> key; this will select all connected meshes:

![](https://cloud.githubusercontent.com/assets/218624/17274394/db5bcb58-5693-11e6-9956-5fdcc56eaab9.gif)

Pressing <kbd>CTRL</kbd> + <kbd>L</kbd> will select all geometry connected to any selected element(s).

Use <kbd>SHIFT</kbd> + <kbd>L</kbd> to deselect all connected meshes.

Click <kbd>C</kbd> and paint your selection; use the <kbd>MMB</kbd> to size the brush. Click <kbd>RMB</kbd> to exit.

Use <kbd>B</kbd> to select using a **rectangular marquee**.

Use <kbd>CTRL</kbd> + <kbd>RMB</kbd> to select “Shortest Path”:

![](https://cloud.githubusercontent.com/assets/218624/17279991/1ba4a70c-5739-11e6-9c99-8e714b797206.gif)

Select all co-planar using <kbd>SHIFT</kbd> + <kbd>G</kbd>.

## De-selecting things

Use the <kbd>A</kbd> key!

## Deleting or hiding things

* In Object mode Select the object you want to delete and press <kbd>X</kbd> or <kbd>FN</kbd> + <kbd>DELETE</kbd>, then press <kbd>RETURN</kbd> to confirm.
* Press <kbd>H</kbd> to hide an object and <kbd>ALT</kbd> + <kbd>H</kbd> to unhide.
* Press <kbd>SHIFT</kbd> + <kbd>H</kbd> to hide all but selected.

## Focus selection

Hold down the <kbd>FN</kbd> key and:

1. Click <kbd>/</kbd> to focus on selected object (does not matter what part is selected). Repeat this step to switch between “local” and “scene” views (in edit mode, the object will be the only thing visible when toggling between <kbd>/</kbd>)
1. Click <kbd>.</kbd> to focus on selected part of object.

Note that the above may or may not work depending on if you are using a laptop and/or have a system keyboard application helping out (i.e. [Karabiner](https://pqrs.org/osx/karabiner/)). An alternative to keyboard shortcuts is to use the <kbd>Q</kbd> key:

![](https://user-images.githubusercontent.com/218624/29761660-1e6e2ece-8b7f-11e7-9269-186691e165f2.gif)


## Mesh Select Mode

<kbd>CTRL</kbd> + <kbd>TAB</kbd>

![screenshot 2016-03-06 18 53 23](https://cloud.githubusercontent.com/assets/218624/13559787/be0c3ec8-e3cc-11e5-92bc-c16361d2f323.png)

Same as clicking these buttons:

![screenshot 2016-03-06 18 54 35](https://cloud.githubusercontent.com/assets/218624/13559819/061a1e38-e3cd-11e5-8c61-ee9748b0a6ff.png)

Use <kbd>SHIFT</kbd> and click on all 3 buttons to select multiple modes at same time:

![](https://cloud.githubusercontent.com/assets/218624/17273860/acce8190-567a-11e6-9a21-937ce7d3fc5d.png)

## Grow selection

<kbd>CTRL</kbd> + <kbd>+</kbd> to grow and <kbd>CTRL</kbd> + <kbd>-</kbd> to shrink.

**Note:** If on a laptop, it’s best to turn on “emulate numpad” via the user prefs.

## Edge and face loop select

Documentation: [Docs » Modeling » Meshes » Selecting](https://www.blender.org/manual/modeling/meshes/selecting/index.html)

**For edge and face loops**, <kbd>ALT</kbd> + <kbd>RMB</kbd> or <kbd>SHIFT</kbd> + <kbd>ALT</kbd> + <kbd>RMB</kbd> for modifying an existing selection.

**For edge rings**, <kbd>ALT</kbd> + <kbd>CTRL</kbd> + <kbd>RMB</kbd> or <kbd>SHIFT</kbd> + <kbd>ALT</kbd> + <kbd>CTRL</kbd> + <kbd>RMB</kbd> for modifying existing selection.

## Separate the selection into a new object

Press <kbd>P</kbd> + <kbd>Selection</kbd> to [separate the selection into a new object](http://blender.stackexchange.com/a/6185/15846). Fill the leftover hole using [fill a hole](#fill-a-hole).

## Selection mode

In edit mode, use <kbd>CTRL</kbd> + <kbd>TAB</kbd>, then select a mode using mouse or <kbd>numpad1</kbd> - <kbd>numpad3</kbd>.

## Select similar

![](https://cloud.githubusercontent.com/assets/218624/14764741/89b9df5a-0978-11e6-8696-35a35902d5be.gif)

<kbd>SHIFT</kbd> + <kbd>G</kbd>

## Select Faces By Sides

This function will select mesh faces by number of sides. Use the Dynamic Spacebar menu and search for “Select Faces By Sides”:

![](https://cloud.githubusercontent.com/assets/218624/17045712/d457f698-4f80-11e6-94a0-1da281c13fc2.png)

* See also: [MeshLint: Like Spell-checking for your Meshes](https://github.com/rking/meshlint)

## Object or edit modes

Press <kbd>Tab</kbd> to switch between `object` and `edit` mode.

You can also switch modes via the dropdown at bottom-left of window:

![screenshot 2015-10-24 15 17 47](https://cloud.githubusercontent.com/assets/218624/10713038/6b790caa-7a62-11e5-99a4-4ebe94e4656c.png)

## Extrude, inset, rotate, scale and move

In edit mode:

Push <kbd>E</kbd>, <kbd>I</kbd>, <kbd>R</kbd>, <kbd>S</kbd> and <kbd>G</kbd> respectively.

**Hit keys twice to apply to each selection!** For extrude, use <kbd>ALT</kbd> + <kbd>E</kbd> to apply to each face.

**Use <kbd>ALT</kbd> key to apply transformation along normal.**

To constrain to an axis, push one of the above keys and then push <kbd>X</kbd>, <kbd>Y</kbd> or <kbd>Z</kbd>.

For more precise numeric changes, after pressing <kbd>R</kbd>, <kbd>S</kbd> or <kbd>G</kbd>, type a number to indicate the magnitude of the transformation.

To constrain numeric input on an axis:

* Press <kbd>G</kbd>, <kbd>X</kbd>, <kbd>Y</kbd> or <kbd>Z</kbd>, then <kbd>0-9</kbd>, and then <kbd>↵ Enter</kbd>.
* Pressing <kbd>X</kbd>, <kbd>Y</kbd> or <kbd>Z</kbd> again will constrain movement to the [*Transform* Orientation](http://wiki.blender.org/index.php/Doc:2.4/Manual/3D_interaction/Transform_Control/Transform_Orientations).

To scale on only two axii, click  <kbd>S</kbd> for scale, and <kbd>SHIFT</kbd> + <kbd>Z</kbd> (where <kbd>Z</kbd> is the axis you don’t want to include in the transformation).

## Merge faces

Use <kbd>ALT</kbd> + <kbd>M</kbd> to merge all selected vertices into an unique one, deleting all others:

![](https://cloud.githubusercontent.com/assets/218624/13417637/aae78478-df22-11e5-881e-095425f9c321.gif)

## Loop cut

![](https://cloud.githubusercontent.com/assets/218624/10713160/39867624-7a67-11e5-8df8-d63d72984d70.gif)

Click <kbd>CTRL</kbd> + <kbd>R</kbd> and use <kbd>MMB</kbd> to add/remove additional loop cuts.

Double click to apply the cut(s).

## Center pivot to newly joined object

* <kbd>SHIFT</kbd> + <kbd>S</kbd> → `Cursor to Selected`.
* Go back to Object mode and use <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>C</kbd> → `Origin to 3D Cursor`

## Point of origin

In object mode, with an object selected, put cursor where you want the point of origin and click the `.` or `,` buttons to toggle:

![](https://cloud.githubusercontent.com/assets/218624/13377437/50c6449a-dd90-11e5-9994-b00af57f98c2.gif)

## Groups, parents and joins

**Groups:**

* Use <kbd>CTRL</kbd> + <kbd>G</kbd> to create new group of objects.
* Remove from group using <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>G</kbd>.
* Removing from all groups is with <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>G</kbd>.
* Additionally, you can add or remove a specific object from a group using the object properties panel.
* In object mode, with one object selected, use <kbd>SHIFT</kbd> + <kbd>G</kbd> to select all objects in group.

**Parenting:**

* <kbd>CTRL</kbd> + <kbd>P</kbd> creates a parent-child relationship.
* <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>P</kbd> removes parent.

**Joining:**

* To join all objects, <kbd>CTRL</kbd> + <kbd>J</kbd>.

## Boolean

* Create two overlapping objects.
* Apply a “Boolean” modifier to one of them.
* Use the eye dropper to choose the other object.
* Change the operation to “Union”.
* Click apply.
* Hide the newly-created object using <kbd>CTRL</kbd> + <kbd>H</kbd>.
* Delete the old object.
* Unhide the new object using <kbd>ALT</kbd> + <kbd>H</kbd>.

![](https://cloud.githubusercontent.com/assets/218624/13378167/15fda3c4-ddb0-11e5-8ab0-3964c3872021.gif)

## Copy/paste

In Object mode, <kbd>RMB</kbd> click on the object and use <kbd>CMD</kbd> + <kbd>C</kbd> then <kbd>CMD</kbd> + <kbd>V</kbd>. It will paste in place, so move the object into desired position.

## Plugin installation

As an example, install this code:

* [object_drop_to_ground.py](https://gist.github.com/mhulse/571947fbe5ca16b7f2b7)

Put it here:

```text
/Volumes/storage/Users/mhulse/Library/Application Support/Blender/2.76/scripts/addons/
```

Or, go to user preferences, Add-ons, and click “install from file”.

Enable the plugin in the prefs by clicking the checkbox next to its name.

Usage:

![](https://cloud.githubusercontent.com/assets/218624/13377794/89475368-dd9f-11e5-8021-d159ee723a9a.gif)

Do <kbd>CTRL</kbd> + <kbd>A</kbd> > “Apply Rotation” before using the script.

## Export SVG from Illy to Blender

![](https://cloud.githubusercontent.com/assets/218624/11139038/15235d84-897f-11e5-980c-531622a25a90.png)

If there are multiple paths in your SVG, then select the all, and press <kbd>CTRL</kbd> + <kbd>J</kbd>.

Next, click <kbd>ALT</kbd> + <kbd>C</kbd> and choose “Mesh from Curve/Meta/Surf/Text”.

Alternatively, you may want to import SVG, select curve, convert it to `3D` in the properties panel. From there, convert curve to mesh using `Curve into mesh` technique.

## Curve into mesh

<kbd>ALT</kbd> + <kbd>C</kbd> and choose `Mesh from Curve`.

### Solidify a mesh from curve

When creating a mesh from a curve, it becomes a 2-dimensional surface which is not desirable. To make this surface 3-dimensional, add a “solidify” modifier and choose a thickness.

## Maths in Blender fields

![](https://user-images.githubusercontent.com/218624/27930901-1aaa3464-624d-11e7-859d-c302b791f8a0.png)

