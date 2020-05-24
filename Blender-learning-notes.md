Blender is the favorite open source 3D modeling software.
The only limitation I found is in its integration with Unity. Even though the meshes are well imported, complex texture made from Blender shaders are not able to be imported into Unity. I tried with Blender 2.8 and Unity 2019.2, using an FBX export, the Blender file itself, a GLTF export and UniGLTF plugin.  

The notes given in this document come from [this](https://www.youtube.com/watch?v=J5ypgPHKU1c&list=PLDHwkMpIGgVykmJ3wkFAMgce6AgbmD7kU) YouTube tutorial.

## 3D Viewport shortcuts reminder
LMC stands for Left Mouse Click in opposition to RMC.

### Navigation
| Keys | Action |
|:---:|---|
| Alt-Shift-LMC | Move |
| Alt-LMC | Rotate |
| Alt-Ctrl-LMC | Slow Zoom |
| Ctrl-I | _in edge or face mode_, Invert selection |
| Shift-C | Move the cursor at the origin |
| Numpad 6 / 4 | Rotate view |
| Numpad 5 | Switch between orthographic and user perspective views |

### Views
| Keys | Action |
|:---:|---|
| Tab | Switch from Object to Edit Mode |
| Numpad '/' | Switch to local view, isolate the selected object |
| Alt-Z | Toggle X-Ray |
| H | Hide selected vertices |
| Alt-H | Unhide |

Enable the wireframe view from the Viewport Overlay menu at the top right of the editor.

### Cursor
- Set object's origin in object mode with the Object menu
- Move the cursor or an object using Shift-S

### Modeling
| Keys | Action |
|:---:|---|
| G | Grab (move) selected vertices |
| G+G / G+Y | Grab along Y axis |
| S | Scale selected vertices |
| Alt-S | Scale along the normal |
| R | Rotate selected vertices |
| F | Create a face from selected vertices |
| E | Extrude verteices, edges or faces |
| X | Toggle the deletion menu |
| Ctrl-R | Create an edge loop |
| O | Enable proportional editing to affect neighbor (control the affected area using mouse's scroll)|
| Ctrl-Shift-N | Edit normals |
| Ctrl- B | Bevel (break corner) an edge or vertex |
| I | Create a face inset (Press B to clip to mirror) |
| K+Enter | Create vertices or edges using the knife |
| K+C | Use the knife with constraints |
| Shift-D | Duplicate |
| Alt-D | Duplicate by instance |
| Ctrl-F Grid Fill | Fill a hole automatically |
| Shift-R | Repeat the previous operation |
| Ctrl-RMC | Create a free vertex |

### Texturing
| Keys | Action |
|:---:|---|
| u | Access UV menu|
| Ctrl-E | Access UV edge's menu, to mark or clear seams |

Two kind of rendering engine: rasterizing (object projection) used for real time / video games, and, raytracing / photorealist, (respecting photon's trajectory) which is time consuming used for video making.

Blender features the two king of engine. Eevee for rasterizing and Cycles for raytracing.

Nodes:
- Principle BSDF
- Color Ramp
- Texture Coordinate
- Texture Nodes: Wave, Noise, Voronoi etc...

BSD node properties:
- specular: play with the highlights area to make reflective or diffuse objects.
- roughness
- metallic

### F2 addon
| Keys | Action |
|:---:|---|
| F | _if one vertex is selected_, Create a floating pointing under the pointer and a face |
| F | _if one edge is selected_, Create a similar floating edge under the pointer and a face |

### LoopTools addon
Create standard shapes (bridge, circle, flatten etc...) from a selection.

### Useful modifiers
- Mirror (enable clipping to merge central points)
- Subdivision: soften edges by subdividing each face by 4
- Solidify: apply thickness to faces
- Lattice: apply global scalling using a box. Vertices can be excluded through vertex group

NB: using Ctrl-L to make links can copy the modifiers of the active object to all the other selected

### Useful options
- Shade smooth / flat: to enable normal blending. _This effect can be locally reduced by adding a edge loop / cut_.
- Apply: Using Ctrl-A in Object-Mode. Useful to normalize a scaling or rotation operation.

### Troubleshooting
- Merge vertices to remove duplicated ones.
- Recalculate normals inside : Ctrl-Shift-N.
- Check scaling.