## Prepping mesh for rig

1. Remove doubles
2. Put on floor
3. Put cursor in center (SHIFT + S, or, SHIFT + C)
4. Put origin to 3d cursor (essentially putting the cursor on the ground)
5. CTRL + A and reset Location
6. CTRL + A and reset Rotation and Scale
7. 

## Quick start TL;DR by [@patflannery](https://github.com/patflannery)

1. Start with your model. Make sure they're standing on the origin, with their feet at `Z=0`, and facing `Z` forward.

2. Start adding your bones - in **Object Mode** hit <kbd>SHIFT</kbd> + <kbd>A</kbd> then add a bone to begin.

    ![](https://cloud.githubusercontent.com/assets/218624/18679300/e494e99a-7f13-11e6-822e-c6e92e2f796f.png)

3. Once you get them all in you name them all. Then you go to your model and in **Edit Mode** select verts, add them to **Vertex Groups** (in right options panel). with the same group names as the bones they correlate to.

4. Then you **Parent** the model to the armature by selecting the model in **Object Mode**, then <kbd>SHIFT</kbd> Selecting the armature. Next press <kbd>CTRL</kbd> + <kbd>P</kbd> to open the "Set Parent To" menu. Of the available options click "With Empty Groups" to parent.

5. Now select the armature, then switch to <kbd>Pose Mode</kbd>, and rotate some of the bones to test the rig. It should move the verts that were selected in your vertex groups.

## Links

* [Armatures & Mesh Rigging A Character In Blender](https://www.katsbits.com/tutorials/blender/character-6-armature-rigging.php)