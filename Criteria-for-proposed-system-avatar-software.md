### Software
Blender: 
open source, free,   
free or inexpensive plugins
will need a dae exporter     
         
### Armature
For now we're going to use the existing armature, warts and all. 

Later on:

 Consider an armature compatible with Unity games

* Consistent bone naming
*       left and right tag after the bone name, e.g. Clavicle_L, Clavicle_R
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