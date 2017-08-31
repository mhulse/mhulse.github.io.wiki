* I’ve posted some [companion vids on Youtube](https://www.youtube.com/channel/UCFoE0SgDe0t82Ra2UAit57Q)
* [[Blender tips and notes]]
* [[Blender: My 2016 addons, key binding mods and other user prefs]]

## Blender/Unity Asset Organization

### Optimal directory structure

```text
•
├── Gizmos
├── Main
│   ├── Animations
│   ├── Audio
│   ├── GUI
│   ├── Materials
│   ├── Models
│   ├── Plugins
│   ├── Prefabs
│   ├── Resources
│   ├── Scripts
│   ├── Shaders
│   ├── Terrain
│   ├── Textures
│   └── Utilities
├── Sandbox
├── Scenes
├── Standard Assets
└── StreamingAssets
```

- [Is there a way to import a package to a specific folder?](https://forum.unity3d.com/threads/is-there-a-way-to-import-a-package-to-a-specific-folder.173393/#post-3057765)

### Other ways of doing it

Save your `.blend` into `Sources/` folder so you can quickly edit it from Unity (via double clicking). These files are not used for any other reason; they’re just there for quick access as you’re developing.

Exporting (`.fbx`) is better because the file size is a lot smaller. Put these in your `Prefabs/` folder (you could also call this folder “Exports”).

Overall, your folder structure looks like:

```text
Assets/
    Buildings/
        Sources/
            House.blend
            Church.blend
        Prefabs/
            House.fbx
            Church.fbx
```

## Blender vs Unity scale

Blender’s default cube is 2x larger than Unity:

![](https://cloud.githubusercontent.com/assets/218624/17272543/119f55cc-564e-11e6-9136-36cda7f1b9d0.png)

**Possible solutions:** Scale down the blender cube by `.5`. Or, change dimensions of the Blender cube to `1x1x1`.

### Blender grid size

You can set Blender’s grid size to be `.5`, which will match Unity’s default unit size:

![](https://cloud.githubusercontent.com/assets/218624/17273457/edd90ffe-5669-11e6-9730-f29d1d2aef8e.png)

This is set via the properties panel (<kbd>N</kbd> key).

**Tip:** Use <kbd>SHIFT</kbd> when dragging to snap at smaller increments.

## Blender and Unity 3D axis

Unity is Z-forward & Y-up. This is useful to know when exporting FBX from Blender:

![](https://user-images.githubusercontent.com/218624/29757371-401bf20a-8b60-11e7-9eae-1cb642944b6c.png)

> Blender is Z up, Unity is Y up. This is the nature of the beast for ANY set of 3D programs, some choose Y,
> some Z, some offer both as "options".

> Max is Z up.
> Maya is Y up but you can switch it.
> Blender is Z up.
> Softimage is Y up.
> C4D is Y up.
> Lightwave is Y up.
> Most CAD software is Z up.

> – [Z and Y Axis](http://forum.unity3d.com/threads/z-and-y-axis.97119/)

## Unity’s character controller

Import the “Characters” package:

![](https://cloud.githubusercontent.com/assets/218624/17273330/e511e6e2-5665-11e6-8b81-15997ea22c4d.png)

The default character size is `1`w x `1.8`h x `1`d (Unity units).

Knowing about this scale will help you to understand scale in Blender for things like doorways or cieling heights.

## General rule of thumb measurements

![](https://user-images.githubusercontent.com/218624/29905812-b7325be2-8dc5-11e7-96a4-89f7bcf27076.png)

* **Door length:** `2.5` units
* **Door height:** `3` units
* **Window length:** `5` units
* **Window height:** `3` units
* **Height from floor to roof:** `5` units
* **Wall width:** `1` unit (should be as wide as character)

It’s a good idea to work with whole numbers when dealing with the Blender to Unity conversion. For example, the distance the window sill is from floor is `1` unit; this make it easy to calculate the overall height of the window as it relates to the overall height of the building (from floor to ceiling).

## Blender Mesh Colliders Prep

Create simpler mesh collider geometry in Blender. For example, flat planes for stairs:

![](https://cloud.githubusercontent.com/assets/218624/17351732/0320772a-58e6-11e6-8a5f-09ec50150aaf.png)

… Make sure to separate this mesh from the main stair model.

![](https://cloud.githubusercontent.com/assets/218624/17351731/030ad8ca-58e6-11e6-93ad-812de6bee326.png)

In Unity, enable colliders for the mesh and then turn off the “Mesh Renderer" for the ramps.

## Colors

If you name your materials the same, then Unity will use those shared names. This is optimal as that allows Unity to not have a bunch of materials. 

Alternatively, separating meshes and adding color materials in Unity is another approach to an optimized Unity workflow.

