# World (.w)
World files are the main 3D files for levels. They contain multiple meshes and much more data compared to PRM meshes.  
For optimal performance, the level should be made up of many small meshes (in original Re-Volt tracks ~5-10 faces each, however, modern machines can easily take up to multiple thousands of faces).

## Export
When exporting, all files of the WORLD type (as well as the ones marked to additionally export as .W) will be included in the file. One object in your Blender scene will be exported as one mesh in the .w file.