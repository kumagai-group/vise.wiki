### dielectric dependent hybrid functional

vise vs -t band -x pbe0 -d ../band --file_transfer_type WAVECAR c -uis ALGO Subrot NELM 1 LWAVE False AEXX **$((1/dielectric_constant))**

### dos with several volumetric files

vise vs -t dos -d ../structure_opt -uis LVTOT True LAECHG True LELF True