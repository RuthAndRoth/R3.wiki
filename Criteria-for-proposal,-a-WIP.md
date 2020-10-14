### Software
Blender: 
open source, free,   
free or inexpensive plugins
will need a dae exporter     
         
### Armature
For now we're going to use the existing armature, warts and all. 

Later on:

 Consider an armature compatible with Unity games

* Consistent bone naming: left and right tag after the bone name, e.g. Clavicle_L, Clavicle_R
*          so mirroring works consistently in the 3D software and plugins
*          may need a Blender plug-in to change names back and forth to LL naming system 
* Anatomically correct to human averages
* A-pose or Star-pose vs current T-pose?
* Bones positioned and sized to make automatic weighting possible
*         will need a few more bones at shoulder and pelvis, maybe hands
*         won't need collision volume bones
* Symmetrical, with connected bones matching head to tail
*      (current armature has symmetry and head to tail position errors, expressed in bone length)
* In viewer software, match bone import limit to number of bones in armature
*        (currently there's a mismatch - 110 import limit vs 159 bones in current armature)
* [need thoughts on wings, tail, hind limbs, but maybe they're OK as is]

### Topology
* Quad loops and well designed loop control - 
*     for easier vertex weighting 
*     for appropriate UV mapping and texturing 
* Capable of triangulating consistently to import to the game
* Capable of at least up to five LOD, reducing verts without interfering with the UV map islands
* Similar in shape and height to current system avatar - 
*      easier for designers to convert mesh attachments and animations*  
* Capable of making morphs similar to what is in the xml files now. 
* Vertex count for head, upper, lower, eyes, eyelashes, hair, skirt is going to be about 30K

### UV maps
As few islands/seams as possible
Symmetrical on the x axis   
Even texel density
Use a single 2048x2048 texture rather than the current four 512x512 textures plus one 256x256 texture?

