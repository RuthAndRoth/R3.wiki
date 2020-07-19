SOFTWARE open source Blender rather than Maya

# TOPOLOGY up to current standards
     ## quad loops and well designed loop control
         for easy vertex weighting
         for easy UV mapping and texturing 
     ## will triangulate consistently to import to the game
     ## capable of at least three Levels of Detail (LOD) without distortion
     ## similar in shape and height to current system avatar
          easier for designers to convert mesh attachments and animations 
     ## morphs and morph targets similar to current system avatar
     ## eliminate hair mesh
           move brow morph to Appearance slider > face
     ## eliminate skirt mesh
           easy to add back if anyone really wants it
             
# ARMATURE up to current standards
     ## consistent bone naming
          left and right tag after the bone name, e.g. Clavicle_L, Clavicle_R
              so mirroring works consistently in the 3D software and plugins
              may need a Blender plug-in to change names back and forth to LL naming system 
     ## anatomically correct to human averages
     ## bones correctly positioned and sized to make automatic weighting possible
            will need a few more bones at shoulder and pelvis
            won't need collision volume bone morphs
     ## symmetrical, with connected bones matching head to tail
         (current armature has symmetry and head to tail position errors, expressed in bone length)
     ## in viewer software, match bone import limit to number of bones in armature
           (currently there's a mismatch - too few in the import limit)

# UV mapping up to current standards
     ## symmetrical 
     ## possibly use 1 1024x1024 texture
            rather than the current 3 512x512 textures plus 256x256 (eyes)
     ## consider increasing viewer texture limit to 2048x2048 as other game engines do
     ## integrate with BoM

# TEXTURING
     ## skin sliders: replace current textures and bump maps with better ones
           reduce the need for external skin textures
     ## integrate with BoM


