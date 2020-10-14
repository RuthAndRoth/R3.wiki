### Software
Blender: 
* open source, free,   
* free or inexpensive plugins
* will need a dae exporter     
         
### Armature
For now we're going to use the existing armature, warts and all. 

Later on:
* Consider an armature compatible with Unity games
* Consistent bone naming: left and right tag after the bone name, e.g. Clavicle_L, Clavicle_R
* Anatomically correct to human averages
* A-pose or Star-pose vs current T-pose?
* Bones positioned and sized to make automatic weighting possible
* Symmetrical, with connected bones matching head to tail (current armature has these flaws)
* match bone import limit to number of bones in armature - 159 bones currently vs 110 import throttle

### Topology
* Quad loops and well designed loop control - 
* Capable of triangulating consistently to import to the game
* Capable of at least up to five LOD, reducing verts without interfering with the UV map islands
* Similar in shape and height to current system avatar
* Capable of making morphs similar to what is in the xml files now. 
* Vertex count for head, upper, lower, eyes, eyelashes, hair, skirt is going to be about 30K

### UV maps
* As few islands/seams as possible
* Symmetrical on the x axis   
* Even texel density
* Use a single 2048x2048 texture rather than the current four 512x512 textures plus one 256x256 texture?

