# PRM
The PRM import/export part of HabitatB provides ways to import, edit and export meshes used for cars, instances and game models.

## User Interface
The user interface for editing meshes is located in the properties panel, usually to be found on the right. Click on the **Object Data** tab and navigate to the **Re-Volt Properties** panel. It might be necessary to scroll down all the way.

## Setting the Object Type
Before editing any properties, the object type has to be set. Choose either Car, Game Object or Mesh Instance. The World type has a different file type and thus different properties.

## Face Properties (Flags)
Imported meshes have a vertex color layer called `flags`. Do not edit this by hand using Blender's vertex paint tools.  
If no such layer is present, press the button in the Re-Volt panel to create one.

The add-on then provides a panel for setting flags onto faces.

### Double Sided
Set this property to make this polygon visible from both sides.

### Transparent
Set this property to enable transparency for this polygon.  
Re-Volt will render this polygon transparent based on vertex color and the alpha channel of the texture.  
If the alpha channel is completely black, the polygon will be invisible.

### Alpha or Additive
Toggle between alpha (Not set) or Additive (Set) blending for transparency.  
**Alpha** uses the transparency from the alpha channel of the texture. If none is present, pure black (RBG 0, 0, 0) will be rendered transparent. This is the default setting.  
**Additive** blending renders the polygon in additive mode. Brighter colors will lighten, black will become transparent. This effect can be used for glowing lights or snow.

### No EnvMap (PRM: Cars, Objects, Instances)
Set this to **disable** the environment map on polygons of PRM meshes. Setting this property to false will **enable** the environment map.  
Environment maps are rendered ontop of objects to make them shiny.  
Since most PRM meshes are supposed to be shiny, the default setting (Not set) makes objects shiny. 

