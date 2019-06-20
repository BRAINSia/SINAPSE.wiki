# Minipig Brain Project

## Goal
* using atlas images, and images from MINIPIG_BIDS, generate labelmaps using BRAINSLandmarkInitializer and antsJointFusion

### Steps

1. Inspect subject minipig scans, and mark off which ones that have extremely blurry or orientation problems (only 1-2 subjects)
2. Individually mark the following brain locations on every minipig scan. These markups were saved to .fcsv files that were labelled the same name as the minipig scan file, with _markup.fcsv added to the file ending in place of the .nii.gz
    * BPons
    * MPJ
    * VN4
    * mid_prim_sup
    * mid_prim_inf
    * r/l_lat_ext
    * r/l_front_pole
    * r/l_sup_ext
    * Rostrum
    * Genu
    * l/r_ventricle (in most cases)
    * l/r_caud_head
    * AC
    * PC
    * 4x distance (AC-PC) in front of the PC (same plane, adjusted if the brain was not centered)
    * 3x ditance (AC_PC) to both the left and the right of the PC (same plane, adjusted if the brain was not centered)


