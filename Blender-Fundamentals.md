## Blender Quick Start

* Toggle sidebars using <kbd>T</kbd>, <kbd>N</kbd> and <kbd>SHIFT</kbd> + <kbd>SPACE</kbd>
* <kbd>LMB</kbd> + <kbd>CMD</kbd> to “Rotate View”
* <kbd>RMB</kbd> + <kbd>CMD</kbd> to “Move View”
* Scroll the <kbd>MMB</kbd> to “Zoom”
* <kbd>F6</kbd> for options and numeric control
* <kbd>CTRL</kbd> + <kbd>F</kbd> for “Faces” menu
* On my laptop, <kbd>FN</kbd> + <kbd>1-0</kbd> for view changes. Keypad <kbd>5</kbd> is ortho view. <kbd>7</kbd> is top-down. Use <kbd>CTRL</kbd> and <kbd>FN</kbd> to flip to the opposite side.
* …

## General 3d mesh concepts

### Ngons vs. Tris vs. Quads

![](https://cloud.githubusercontent.com/assets/218624/17080898/8aa4007e-50f6-11e6-8079-20d9970706d3.png)

* **Ngon:** Is a face or polygon that is made up of five or more sides or edges connected by five or more vertices. Anything over a quad (4 sides) is considered an ngon.
* **Tri:** Is a triangle face that consists of just 3 sides or edges connected by 3 vertices.
* **Quad:** Is a face or polygon made up of four sides or edges connected by four vertices.

Quads are most optimal and you should aways strive to output quad-based meshes for your final model.

Tris and ngons can be acceptable if they appear on a totally flat surface (for example) or are used sparingly to end complex geometry (see [Example Mesh](#example-mesh) below).

One area where you might see a lot of ngons and tris is hard-surface modeling:

> Hard surface modeling is anything with hard surfaces, i.e. tables, houses, cars, computers, robots and alike. This type of modeling doesn’t typically involve deformations which means you can hide ngons and tris on the flat surfaces. This might be obvious, but the opposite of hard surface modeling would be organic modeling (like humans, animals, fruits, etc.)

Though, for the final mesh, it is advised that you clean it up using quad (where possible) or tri faces.

#### Example mesh

![](https://cloud.githubusercontent.com/assets/218624/17081157/16f7ce24-5102-11e6-9387-45edef779db6.png)

The above is an example of a mesh, **by [@caseydedore](https://github.com/caseydedore)**, that uses both tris and quads to acheive a perfect final mesh with a good balance of detail and simplicity.

The red lines represent areas that could have been turned into quads, but in this case, doing so would have been overkill. Casey states:

> I only use them when I need to end a certain level of detail and they aren’t used in a place where deformation is extremely important (i.e., the eyes, mouth, etc.)

### Planar, non-planar, coplanar faces/polygons

* **Planar:** A polygon face is planar when all of its vertices lie in a certain plane.
* **Non-planar:** A polygon face is non-planar when it has more than three vertices, and one or more of those vertices do not lie in the same plane.
* **Coplanar:** In a 3D model, coincident or coplanar faces are two or more faces or polygons that occupy the same space and represent the same surface.

### Concave and convex faces/polygons

![](https://cloud.githubusercontent.com/assets/218624/17081052/c154d82c-50fc-11e6-8469-9c93779f2c46.gif)

![](https://cloud.githubusercontent.com/assets/218624/17081130/27736e80-5101-11e6-9e24-42e62dcad728.gif)

* **Concave:** Curved in; the opposite being convex. Means face in which one vert is inside a triangle formed by other vertices of the face.
* **Convex:** Means not concave face. Opposite of concave face.

**Note:** Every polygon is either convex or concave. The difference between convex and concave polygons lies in the measures of their angles. For a polygon to be convex, all of its interior angles must be less than 180 degrees. Otherwise, the polygon is concave.

* [Interactive Polygon Tool](http://www.mathopenref.com/polygonconvex.html)

### Non-manifold geometry

* **Non-manifold geometry** is essentially geometry which **cannot** exist in the real world. Examples include:

 1. Disconnected vertices and edges
 1. Internal faces
 1. Areas with no thickness
 1. Overlapping edges

* [What is non-manifold geometry?](http://blender.stackexchange.com/questions/7910/what-is-non-manifold-geometry)

### Summary

At its most basic, the rule of thumb is:

1. Quads = most optimal
1. Concave = evil.
1. Convex = good, especially if quad.
1. Ngon = typically bad.
1. Tris are to be used sparingly and carefully, especially in areas that are meant to deform.
1. **Non-manifold = co-planer and concave = bad!**

## Cleaning up your mesh

Keep in mind, quad faces are the best.

* In edit mode, press <kbd>A</kbd> to select all of the vertices; next, press <kbd>CTRL</kbd> + <kbd>N</kbd>, or <kbd>SHIFT</kbd> + <kbd>CTRL</kbd> + <kbd>N</kbd>, to recalculate the normals so they all point outward.
* Remove ngons by joining (<kbd>J</kbd> key) two verts across the ngon’s face.
* Convert triangles into quads by selecting two adjoining tris and clicking <kbd>ALT</kbd> + <kbd>J</kbd>.
* With auto-weld of verts turned on, if needed, use <kbd>DD</kbd> to slide verts into each other thus reducing the number of verts to a face.
* If needed, use <kbd>ALT</kbd> + <kbd>D</kbd> to rip a new vert thus adding the number of verts to a face.

For quick conversion to quad faces, apply a subdivision modifier and choose Catmull-Clark SubD.

In Edit mode, go to the <kbd>Mesh</kbd> menu and choose any of the options under <kbd>Clean Up</kbd>.

Make Planar Faces is super useful. Notice that you can control the number of iterations via the input field in the “Current Tool” options panel (in sidebar, open using the <kbd>T</kbd> key):

![](https://cloud.githubusercontent.com/assets/218624/17081613/7c11bef2-5114-11e6-884a-af0169e7bfbe.png)

Also, <kbd>Vertices</kbd> > <kbd>Remove Doubles</kbd>

* [A Guide to Clean Geometry](https://github.com/travnick/CryBlend/wiki/A-Guide-to-Clean-Geometry)
* [MeshLint: Like Spell-checking for your Meshes](https://github.com/rking/meshlint)