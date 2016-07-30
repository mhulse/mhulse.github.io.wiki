* I’ve posted some [companion vids on Youtube](https://www.youtube.com/channel/UCFoE0SgDe0t82Ra2UAit57Q)
* [[Blender tips and notes]]
* [[Blender: My 2016 addons, key binding mods and other user prefs]]

## Blender vs Unity scale

Blender’s default cube is 2x larger than Unity:

![](https://cloud.githubusercontent.com/assets/218624/17272543/119f55cc-564e-11e6-9136-36cda7f1b9d0.png)

**Possible solutions:** Scale down the blender cube by `.5`. Or, change dimensions of the Blender cube to `1x1x1`.

## Blender and Unity 3D axis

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

* **Door length:** `2.5` units
* **Door height:** `3` units
* **Window length:** `5` units
* **Window height:** `3` units
* **Height from floor to roof:** `5` units
* **Wall width:** `1` unit (should be as wide as character)

